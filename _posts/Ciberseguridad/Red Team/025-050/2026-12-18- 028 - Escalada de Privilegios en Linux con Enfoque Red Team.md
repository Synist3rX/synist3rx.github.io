---
title: "Escalada de Privilegios en Linux con Enfoque Red Team"
categories: [Ciberseguridad, Red Team]
tags: [Linux, Escalada, Post Explotación, OpSec]
date: 2026-12-18 21:00
published: true
page_id: 28
---

{% assign _001_shell = site.posts | where: "page_id", 1 | first %}
{% assign _022_ads = site.posts | where: "page_id", 22 | first %}
{% assign _026_enum_ofensiva = site.posts | where: "page_id", 26 | first %}
{% assign _027_estabilizacion_shell = site.posts | where: "page_id", 27 | first %}

## De una pista de enumeración a privilegios reales

Una vez que aplicaste una <a href="{{ _026_enum_ofensiva.url }}">enumeración de bajo ruido</a> y tienes una <a href="{{ _027_estabilizacion_shell.url }}">shell estable bajo control</a>, el siguiente reto es **escalar privilegios sin romper el entorno ni disparar alertas innecesarias**. Un error frecuente es intentar explotar el primer binario o script sospechoso que aparece sin validar primero si realmente se ejecuta como `root`, qué condiciones exige y qué huella deja en el sistema.

En **Red Team**, escalar privilegios de forma profesional significa **validar antes de disparar**: comprobar la causa raíz de la mala configuración, probar la ejecución de forma limpia y evitar exploits de kernel inestables cuando existe un fallo lógico mucho más seguro.

## Orden de prioridad antes de explotar

Cuando tienes varias pistas sobre la mesa, conviene evaluarlas en este orden (de menor a mayor riesgo operativo):

* **Abuso de configuraciones y permisos:** scripts escribibles ejecutados por `cron` o `systemd`, reglas `sudo` permisivas o variables de entorno mal protegidas.

* **Privilegios granulares y binarios:** *Linux Capabilities* (`cap_setuid`, `cap_dac_read_search`) o binarios SUID personalizados que invocan comandos sin ruta absoluta.

* **Credenciales y movimiento interno:** contraseñas en archivos de configuración, llaves SSH o tokens de APIs internas que te permiten cambiar de usuario antes de intentar ir directo a `root`.

* **Grupos privilegiados y servicios del sistema:** pertenencia a `docker`, `lxd`, `disk` o `adm`, además de montajes NFS mal configurados.

* **Exploits de kernel (último recurso):** suelen ser ruidosos, pueden provocar *kernel panic* o reiniciar un servidor en producción, por lo que solo se evalúan cuando no hay vectores de configuración viables.

## Caso práctico: validando vectores reales en `app-prod-01`

Retomando el escenario de nuestra <a href="{{ _026_enum_ofensiva.url }}">enumeración de bajo ruido</a>, ya sabes que eres `www-data` y encontraste dos pistas interesantes: un script escribible (`/opt/internal-api/backup.sh`) y un binario con *capabilities* o reglas `sudo`. Veamos cómo validar y aprovechar cada vector con método.

### 1. Tareas programadas (`cron`) y scripts escribibles

Que un script tenga permisos de escritura para tu grupo no garantiza una escalada por sí solo: **tienes que confirmar que un usuario privilegiado lo ejecuta, cómo lo invoca y qué restricciones afectan a esa ejecución**.

```bash
# Comando: buscar referencias a backup.sh en tareas cron del sistema
$ grep -rn "backup.sh" /etc/crontab /etc/cron.* /var/spool/cron/ 2>/dev/null
/etc/crontab:17: */5 * * * * root /opt/internal-api/backup.sh
```

**Desglose del comando:**

* `grep -rn "backup.sh"`: busca la cadena de forma recursiva (`-r`) y muestra el número de línea (`-n`) donde aparece.

* `/etc/crontab /etc/cron.* /var/spool/cron/`: acota la búsqueda únicamente a las ubicaciones estándar de `cron` en lugar de recorrer todo `/`.

**Validación segura (sin romper el script):** antes de modificar `backup.sh`, revisa qué hace para no interrumpir un respaldo real ni borrar lógica importante.

```bash
# Comando: leer el contenido del script antes de tocarlo
$ cat /opt/internal-api/backup.sh
#!/bin/bash
tar -czf /var/backups/app.tar.gz /var/www/html/
```

Si el script es invocado por `root` cada 5 minutos, puedes añadir una acción mínima y reversible al final (en lugar de sobrescribir todo el archivo), por ejemplo generar una prueba de concepto inofensiva (`id > /tmp/poc.txt`) para confirmar ejecución como `root`.

### 2. Hijacking de `PATH` en scripts o binarios SUID

Cuando un script o binario ejecutado como `root` llama a un comando **sin ruta absoluta** (por ejemplo `tar` en vez de `/usr/bin/tar`), el sistema busca ese ejecutable siguiendo la variable `PATH` heredada por el proceso.

En Linux, un script con bit SUID no conserva automáticamente los privilegios del propietario; el comportamiento depende del intérprete y de las restricciones del kernel. El secuestro de `PATH` es más fiable en binarios SUID escritos en C, en scripts ejecutados por `cron` o `systemd`, y en servicios que heredan una variable `PATH` controlable.

```bash
# Comando: verificar el PATH en la configuración de cron o en el script
$ grep -E "^PATH=" /etc/crontab
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
```

Si controlas un directorio que aparece **antes** en el `PATH` (o el binario hereda tu propio `PATH`), puedes colocar un script falso con el mismo nombre del comando que invoca:

```bash
# Comando: crear un ejecutable temporal que pruebe la ejecución privilegiada (laboratorio)
$ printf '#!/bin/sh\nid > /tmp/whoami_check.txt\n' > /tmp/tar && chmod +x /tmp/tar
$ export PATH=/tmp:$PATH
```

**Desglose del comando:**

* `printf '...' > /tmp/tar`: escribe un script mínimo en `/tmp` sin abrir un editor interactivo.

* `chmod +x /tmp/tar`: le otorga permisos de ejecución.

* `export PATH=/tmp:$PATH`: antepone `/tmp` al inicio del `PATH` actual para que el sistema encuentre primero tu versión de `tar`.

### 3. Abuso de `sudo` y `LD_PRELOAD`

Cuando `sudo -n -l` devuelve una regla permitida, revisa primero si existe `env_keep+=LD_PRELOAD`. Si puedes ejecutar un binario dinámico compatible con `sudo` y la configuración conserva `LD_PRELOAD`, puede ser posible cargar una biblioteca compartida (`.so`) en C que se ejecute con privilegios elevados antes de que arranque el binario. La configuración debe validar que `sudo` no filtre la variable.

```bash
# Comando: verificar reglas de sudo sin pedir contraseña (no interactivo)
$ sudo -n -l 2>/dev/null
Matching Defaults entries for www-data on app-prod-01:
    env_keep+=LD_PRELOAD

User www-data may run the following commands on app-prod-01:
    (root) NOPASSWD: /usr/bin/env
```

**Ejemplo de biblioteca mínima en C para laboratorio:**

```c
#include <stdio.h>
#include <sys/types.h>
#include <stdlib.h>

void _init() {
    unsetenv("LD_PRELOAD");
    setgid(0);
    setuid(0);
    system("/bin/bash");
}
```

```bash
# Comando: compilar la biblioteca compartida y ejecutarla con sudo
$ gcc -fPIC -shared -o /tmp/shell.so /tmp/shell.c -nostartfiles
$ sudo LD_PRELOAD=/tmp/shell.so /usr/bin/env
```

*(Nota: este es un ejemplo ilustrativo de laboratorio. Su éxito depende de que `env_keep+=LD_PRELOAD` esté activo en `sudoers`, de que el binario permitido use el cargador dinámico de forma compatible y de que la configuración de `sudo` no filtre `LD_PRELOAD`.)*

Si no tienes un compilador (`gcc`) en el host víctima, puedes compilar la biblioteca en una máquina de pruebas con la misma arquitectura y subirla solo durante la validación, eliminándola apenas termines.

### 4. Linux Capabilities (`cap_setuid+ep`)

En la entrada anterior vimos cómo detectar *capabilities* con `getcap`. Si un intérprete como `python3` tiene `cap_setuid=ep`, no necesitas exploits ni modificar archivos del sistema:

```bash
# Comando: invocar una shell como UID 0 aprovechando cap_setuid en Python 3
$ /usr/bin/python3 -c 'import os; os.setuid(0); os.system("/bin/bash")'
root@app-prod-01:/var/www/html# id
uid=0(root) gid=33(www-data) groups=33(www-data)
```

**Desglose del comando:**

* `os.setuid(0)`: cambia el identificador de usuario efectivo y real a `0` (`root`), permitido gracias a la *capability* `cap_setuid`.

* `os.system("/bin/bash")`: abre una nueva <a href="{{ _001_shell.url }}">Shell</a> heredando ese `UID=0`.

## Técnicas avanzadas de escalada en Linux

Cuando los vectores clásicos no están presentes, un operador de Red Team domina también los **fallos de configuración sutiles** que aparecen con mucha frecuencia en servidores modernos y contenedores.

### 1. Escapes con binarios legítimos (GTFOBins)

Si `sudo -n -l` te permite ejecutar utilidades estándar como `find`, `vim`, `less`, `awk`, `tar` o `env` sin contraseña, muchas permiten escapar hacia una shell privilegiada usando sus propias funciones integradas:

```bash
# Comando: escapar a shell como root usando find permitido en sudo
$ sudo find . -exec /bin/sh \; -quit
```

```bash
# Comando: escapar usando awk
$ sudo awk 'BEGIN {system("/bin/sh")}'
```

**Tip operativo:** revisa siempre el proyecto **GTFOBins** cuando veas un binario permitido con `sudo`, con bit SUID o con *capabilities* asignadas antes de buscar exploits complejos.

### 2. Inyección de argumentos por comodines (`Wildcard Injection`)

Si un `cron` o script de `root` ejecuta comandos con comodines (`*`) dentro de un directorio donde **tú puedes escribir**, el shell expande los nombres de archivo como si fueran parámetros del comando. El caso más famoso ocurre con `tar`:

```bash
# Ejemplo de cron vulnerable:
# * * * * * root cd /var/www/html && tar -czf /var/backups/site.tar.gz *
```

Si creas archivos con nombres que imiten banderas de `tar`, puedes forzarlo a ejecutar un script arbitrario al llegar el respaldo:

```bash
# Comando: crear archivos bandera para abusar de la expansión del comodín en tar
$ printf '#!/bin/sh\nid > /tmp/wildcard_poc.txt\n' > /var/www/html/run.sh && chmod +x /var/www/html/run.sh
$ touch "/var/www/html/--checkpoint=1"
$ touch "/var/www/html/--checkpoint-action=exec=sh run.sh"
```

**Por qué funciona:** al expandirse `*`, `tar` recibe `--checkpoint=1` y `--checkpoint-action=exec=sh run.sh` como opciones reales de línea de comandos, ejecutando `run.sh` con los privilegios de `root`.

### 3. Abuso de grupos privilegiados (`docker`, `lxd`, `disk`)

Pertenecer a ciertos grupos en Linux equivale prácticamente a ser `root`, aunque `sudo -l` esté completamente vacío:

* **Grupo `docker`:** puedes montar el sistema de archivos raíz del host (`/`) dentro de un contenedor y obtener control total de los archivos del host.

```bash
# Comando: montar la raíz del host dentro de un contenedor usando una imagen local
$ docker run -v /:/mnt --rm -it alpine chroot /mnt sh
```

* **Grupo `adm`:** puede dar acceso de lectura a logs en `/var/log/`, donde a veces aparecen tokens, rutas internas o datos sensibles. El acceso exacto depende de permisos y reglas de rotación.

* **Grupo `disk`:** permite leer bloques crudos del disco (`/dev/sda1`, etc.), lo cual hace posible extraer archivos sensibles como `/etc/shadow` o llaves privadas SSH usando utilidades como `debugfs`.

### 4. Unidades y timers de `systemd` escribibles

Cuando descubres un archivo `.service` o `.timer` con permisos de escritura (o un directorio de servicios modificable), puedes editar el campo `ExecStart=` para ejecutar tu validación como `root` la próxima vez que se reinicie el servicio o se dispare el temporizador:

```bash
# Comando: verificar el archivo de unidad y sus permisos
$ ls -la /etc/systemd/system/custom-backup.service
```

Ten en cuenta que un usuario sin privilegios rara vez puede ejecutar `systemctl daemon-reload`; el cambio surtirá efecto cuando `root` (o un proceso autorizado) recargue la configuración de `systemd`, o tras un reinicio del host.

### 5. `PYTHONPATH` y secuestro de módulos en Python

Si un script de `root` en Python importa un módulo personalizado (por ejemplo `import utils`) y **puedes escribir en el mismo directorio** donde reside el script (o manipular `PYTHONPATH`), Python buscará el módulo primero en tu ruta y ejecutará tu código al importarlo:

```bash
# Comando: verificar la prioridad de rutas de importación de Python
$ python3 -c 'import sys; print(sys.path)'
```

**Tip operativo:** busca archivos `.py` ejecutados por `cron` o `systemd` cuyo directorio padre o librería importada sea escribible por tu usuario o grupo.

### 6. NFS con `no_root_squash`

Si el servidor expone o monta recursos compartidos por **NFS**, revisa `/etc/exports`. Si ves la opción **`no_root_squash`**, significa que un usuario `root` en una máquina cliente remota mantiene sus privilegios de `root` dentro del recurso compartido:

```bash
# Comando: revisar exportaciones NFS configuradas en el host
$ cat /etc/exports 2>/dev/null
/srv/shared *(rw,sync,no_root_squash)
```

En ese escenario (desde un host atacante donde ya eres `root`), podrías montar el recurso, copiar un binario con bit SUID y luego ejecutarlo desde tu sesión sin privilegios en el objetivo. El resultado depende también de que el montaje permita ejecución (`noexec` no debe estar activo) y de que no tenga el bit `nosuid`.

## Resumen rápido: Vector vs. Impacto vs. Mitigación

| Vector | Señal en enumeración | Mitigación clave |
| :--- | :--- | :--- |
| **`cron` / scripts escribibles** | Script en `/etc/crontab` modificable por usuario/grupo | Permisos estrictos (`root:root`, `700`/`750`) |
| **`PATH` hijacking** | Comandos sin ruta absoluta en scripts SUID/`cron` | Usar siempre rutas absolutas (`/usr/bin/tar`) |
| **`sudo` + `LD_PRELOAD`** | `env_keep+=LD_PRELOAD` en `sudo -l` | Eliminar `LD_PRELOAD` de `env_keep` y restringir binarios |
| **Linux Capabilities** | `cap_setuid=ep` en intérpretes (`python3`, `perl`) | Retirar *capabilities* innecesarias (`setcap -r`) |
| **Comodines en `tar`** | `tar ... *` en directorios escribibles | Usar `--` antes de archivos o rutas explícitas |
| **Grupo `docker` / `lxd`** | `docker` o `lxd` en la salida de `id` | Tratar el acceso al socket de Docker como acceso `root` |

## Hábitos de OpSec al escalar privilegios

* **Prueba primero con un indicador inofensivo:** escribir `id` en un archivo temporal o validar un permiso evita romper un servicio en producción por un error de sintaxis.

* **No sobrescribas scripts de producción:** si necesitas modificar un script de mantenimiento, respeta su función original y revierte cualquier cambio al concluir la prueba autorizada.

* **Limpia artefactos propios:** elimina binarios temporales, copias SUID, archivos de comodín o bibliotecas `.so` que hayas creado durante la validación en `/tmp` o `/dev/shm`.

* **No abuses de técnicas de ocultamiento innecesarias:** si en otro entorno (como Windows) existen mecanismos tipo <a href="{{ _022_ads.url }}">Flujos de Datos Alternativos (ADS)</a>, recuerda que en auditorías profesionales la claridad del hallazgo y la reproducibilidad importan tanto como el acceso obtenido.

## Huella y mirada defensiva

Desde el lado de **Blue Team**, las escaladas de privilegios suelen dejar señales claras cuando el entorno cuenta con auditoría (`auditd`) y alertas de integridad:

* **Modificación de scripts ejecutados por `root`:** cualquier cambio de hash o escritura realizada por un usuario de servicio (`www-data`) sobre rutas en `/opt`, `/etc/cron*` o `/etc/systemd/system` debería disparar una alerta de integridad de archivos (FIM).

* **Uso anómalo de `sudo` o *capabilities*:** ejecuciones de `/usr/bin/python3` que realizan llamadas al sistema `setuid(0)` o procesos iniciados con `LD_PRELOAD` desde cuentas no humanas.

* **Mitigaciones clave:** aplicar principio de mínimo privilegio en archivos y scripts de tareas programadas, usar rutas absolutas en todos los scripts y `cron`, auditar periódicamente `sudoers`, evitar `no_root_squash` en NFS y revisar con cuidado qué usuarios pertenecen a grupos críticos como `docker` o `disk`.

## Cierre

Escalar privilegios con criterio no consiste en memorizar trucos sueltos, sino en **entender qué confianza rompió la configuración** y validarla con la mínima fricción posible.
