---
title: "Persistencia en Linux con Enfoque Red Team"
categories: [Ciberseguridad, Red Team]
tags: [Linux, Persistencia, Post Explotación, OpSec]
date: 2026-12-19 21:00
published: true
page_id: 29
---

{% assign _001_shell = site.posts | where: "page_id", 1 | first %}
{% assign _022_ads = site.posts | where: "page_id", 22 | first %}
{% assign _026_enum_ofensiva = site.posts | where: "page_id", 26 | first %}
{% assign _027_estabilizacion_shell = site.posts | where: "page_id", 27 | first %}
{% assign _028_escalada_privilegios = site.posts | where: "page_id", 28 | first %}
{% assign _030_pivoting = site.posts | where: "page_id", 30 | first %}

## Por qué la persistencia define una operación larga

Después de completar la <a href="{{ _026_enum_ofensiva.url }}">enumeración de bajo ruido</a>, lograr una <a href="{{ _027_estabilizacion_shell.url }}">shell estable</a> y validar una ruta de <a href="{{ _028_escalada_privilegios.url }}">escalada de privilegios</a>, surge una realidad operativa: **el acceso inicial es frágil**. Un reinicio del servidor, la rotación de un contenedor, un parche de emergencia o la caída de la red pueden cerrar tu sesión y obligarte a empezar desde cero.

En **Red Team**, la persistencia no consiste en llenar el sistema de *backdoors* ruidosas ni en abrir puertos evidentes. Consiste en **establecer un mecanismo de retorno mínimo, controlado y reversible** que sobreviva a eventos previstos (como un reinicio) y que pueda documentarse y retirarse limpiamente al finalizar la evaluación.

> **Alcance autorizado:** los ejemplos de este post deben ejecutarse únicamente en laboratorios propios o sistemas para los que tengas autorización escrita. Antes de probar una técnica, define el alcance, registra toda modificación y prepara la reversión.

## Principios antes de establecer persistencia

Antes de tocar un archivo de configuración o registrar una tarea, evalúa tres criterios:

* **Mínimo impacto operativo:** no modifiques binarios críticos del sistema ni alteres flujos de autenticación que puedan bloquear a los administradores legítimos.

* **Reversibilidad garantizada:** lleva un registro exacto de cada ruta, hash original, línea agregada y cuenta involucrada para poder revertir todo sin dejar residuos.

* **Coherencia con el entorno:** en un servidor con SSH expuesto hacia la red interna, una llave pública en `authorized_keys` puede ser menos visible que abrir un puerto nuevo, pero sigue modificando autenticación y debe registrarse y retirarse.

## 1. Persistencia basada en SSH (`authorized_keys` y opciones de restricción)

Es una de las técnicas más limpias y estables en Linux porque aprovecha un servicio legítimo, cifrado y que ya ofrece una <a href="{{ _001_shell.url }}">Shell</a> interactiva nativa.

### Configuración básica de una llave pública

Si obtuviste acceso a `root` o a un usuario de servicio con shell válida (`/bin/bash` o `/bin/sh`), puedes generar un par de llaves en tu máquina local y añadir la llave pública al archivo `~/.ssh/authorized_keys` del objetivo.

```bash
# Comando (en local): generar un par de llaves ed25519 sin frase de paso para laboratorio
$ ssh-keygen -t ed25519 -f ./rt_key -C "svc-backup@internal" -N ""

# Comando (en remoto): asegurar directorio y permisos estrictos en el host objetivo
$ mkdir -p ~/.ssh && chmod 700 ~/.ssh
$ echo "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... svc-backup@internal" >> ~/.ssh/authorized_keys
$ chmod 600 ~/.ssh/authorized_keys
```

**Desglose de permisos y opciones:**

* `chmod 700 ~/.ssh` y `chmod 600 ~/.ssh/authorized_keys`: OpenSSH rechaza silenciosamente las llaves si el directorio o el archivo tienen permisos demasiado abiertos para el grupo u otros usuarios.

* `-C "svc-backup@internal"`: el comentario queda al final de la línea. Usa un identificador claro y documentado para que la llave pueda reconocerse y retirarse durante una revisión.

* **Alternativa `AuthorizedKeysFile`:** en `/etc/ssh/sshd_config` es posible definir rutas adicionales de lectura de llaves, aunque modificar `sshd_config` y recargar el demonio `sshd` genera más eventos en registros de auditoría.

## 2. Tareas programadas: `cron` y `systemd` Timers

Cuando SSH no es accesible desde tu segmento de red, los mecanismos de ejecución periódica son la siguiente opción clásica.

### `cron` a nivel de usuario o sistema

Puedes revisar o añadir una tarea programada para un usuario específico o en `/etc/cron.d/` si tienes privilegios de `root`.

```bash
# Comando: listar las tareas cron actuales del usuario antes de modificar nada
$ crontab -l 2>/dev/null

# Comando: ejemplo de entrada en /etc/cron.d/ con formato de sistema
$ echo '*/30 * * * * root /usr/local/bin/health-sync.sh' | tee /etc/cron.d/health-sync > /dev/null
$ chmod 644 /etc/cron.d/health-sync
```

**Nota operativa:** una ejecución cada 30 o 60 minutos puede generar menos tráfico y registros que una tarea cada minuto (`* * * * *`). La frecuencia debe ajustarse al propósito de la prueba y a la línea base del entorno.

### `systemd` Timers (nivel usuario y sistema)

En distribuciones modernas, **`systemd` timers** suelen pasar más desapercibidos que `cron` para analistas que solo revisan `/etc/crontab`. Además, un usuario estándar puede crear **timers a nivel de usuario** en `~/.config/systemd/user/` sin necesitar permisos de `root`, mientras que las unidades de sistema (que requieren `root`) viven en `/etc/systemd/system/`.

```bash
# Comando: crear el directorio de unidades de usuario
$ mkdir -p ~/.config/systemd/user/
```

**Ejemplo de archivo `~/.config/systemd/user/cache-check.service`:**

```ini
[Unit]
Description=Periodic cache health check

[Service]
Type=oneshot
ExecStart=/bin/bash /var/tmp/.cache-check.sh
```

**Ejemplo de archivo `~/.config/systemd/user/cache-check.timer`:**

```ini
[Unit]
Description=Run cache health check every hour

[Timer]
OnBootSec=5min
OnUnitActiveSec=1h
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
# Comando: habilitar y activar el timer de usuario
$ systemctl --user daemon-reload
$ systemctl --user enable --now cache-check.timer
```

**Nota operativa y limpieza:** para que un timer de usuario se ejecute incluso cuando el usuario no tiene una sesión activa abierta, el sistema requiere tener habilitado *lingering* (`loginctl enable-linger <usuario>`). Al concluir una prueba de laboratorio, verifica el estado con `systemctl --user list-timers --all`, detén la unidad y deshabilita *lingering* (`loginctl disable-linger <usuario>`) si no estaba activo originalmente.

## 3. Persistencia por perfiles de entorno (`.bashrc`, `.profile` y `/etc/profile.d/`)

En lugar de crear un servicio o una tarea nueva, esta técnica aprovecha **archivos que se ejecutan automáticamente cada vez que un usuario inicia sesión**:

* **`~/.bashrc` y `~/.bash_profile`:** se ejecutan al abrir una shell interactiva del usuario.

* **`/etc/profile.d/*.sh`:** cualquier script `.sh` dentro de `/etc/profile.d/` se ejecuta cuando *cualquier* usuario abre una shell de inicio de sesión (`login shell`).

* **Alias maliciosos (ejemplo de laboratorio):** en vez de lanzar un proceso pesado al iniciar sesión, algunos ejercicios prueban envolver un comando frecuente (como `ls` o `sudo`) en una función de shell que ejecute una validación rápida y luego llame al binario real (`/usr/bin/ls "$@"`).

**Precaución crítica:** si introduces un comando bloqueante (por ejemplo, una *reverse shell* en primer plano) dentro de `.bashrc`, **congelarás el inicio de sesión del administrador** y te delatarás en segundos. Cualquier prueba debe ir en segundo plano (`&`), sin salida estándar (`>/dev/null 2>&1`) y con un tiempo de espera corto.

## 4. Cuentas locales, grupos y `sudoers.d`

Cuando el alcance del ejercicio lo permite y cuentas con privilegios de `root`, gestionar el acceso a nivel de identidad evita depender de procesos en segundo plano:

```bash
# Comando: crear un archivo modular en /etc/sudoers.d/ y validar su sintaxis
$ echo 'svc-ops ALL=(ALL) NOPASSWD: ALL' > /etc/sudoers.d/90-svc-ops
$ chmod 440 /etc/sudoers.d/90-svc-ops
$ visudo -cf /etc/sudoers.d/90-svc-ops
/etc/sudoers.d/90-svc-ops: parsed OK
```

**Desglose de `visudo -cf`:**

* `-c`: modo de verificación (*check only*).

* `-f`: especifica el archivo exacto a validar. **Nunca dejes un archivo en `/etc/sudoers.d/` sin validarlo primero**, porque un error de sintaxis puede dejar inoperante `sudo` para todo el servidor.

## 5. Técnicas avanzadas: `LD_PRELOAD`, `rc.local` y módulos PAM

En evaluaciones avanzadas de Red Team existen mecanismos más profundos que operan cerca del cargador dinámico o del subsistema de autenticación:

* **`/etc/ld.so.preload`:** permite forzar la carga de una biblioteca compartida (`.so`) en **todos** los procesos dinámicos del sistema. Es extremadamente potente pero también de muy alto riesgo: un error en la biblioteca puede tumbar el servidor completo y suele ser detectado rápido por herramientas EDR e integridad de archivos.

* **Hooks de gestores de paquetes (`APT`):** en sistemas Debian/Ubuntu, archivos en `/etc/apt/apt.conf.d/` permiten ejecutar un comando cada vez que se corre `apt update` o `apt upgrade` (con `APT::Update::Pre-Invoke` o `DPkg::Post-Invoke`).

* **Reglas `udev`:** archivos en `/etc/udev/rules.d/` que reaccionan a eventos de hardware o del kernel y ejecutan un script como `root`.

* **PAM (*Pluggable Authentication Modules*):** bibliotecas personalizadas en `/lib/x86_64-linux-gnu/security/` capaces de registrar o validar contraseñas en procesos de login (`sshd`, `su`, `sudo`). Por su nivel de impacto, en auditorías reales suele **documentarse como riesgo conceptual** más que desplegarse en producción.

## Resumen rápido: Mecanismo vs. Riesgo vs. Detección

| Mecanismo | Privilegios requeridos | Persiste tras reinicio | Señal principal para Blue Team |
| :--- | :--- | :--- | :--- |
| **SSH `authorized_keys`** | Usuario o `root` | Sí | Cambio en `~/.ssh/authorized_keys` o llave desconocida |
| **`cron` (`/etc/cron.d/`)** | Usuario (`crontab`) o `root` | Sí | Nuevos archivos en rutas `cron` y ejecuciones periódicas |
| **`systemd` User Timer** | Usuario o `root` | Sí (con *linger*) | Unidades nuevas en `~/.config/systemd/user/` |
| **`.bashrc` / `/etc/profile.d/`** | Usuario o `root` | Sí (al iniciar sesión) | Alteración de hash o líneas sospechosas en perfiles |
| **`/etc/sudoers.d/`** | `root` | Sí | Nuevos archivos en `sudoers.d` y alertas de `auditd` |
| **Hooks de `APT` / `udev`** | `root` | Sí | Archivos inesperados en `/etc/apt/apt.conf.d/` o `udev/rules.d/` |

## Huella y mirada defensiva

Para un equipo de **Blue Team**, cazar persistencia en Linux (*Threat Hunting*) consiste en vigilar exactamente los puntos donde un atacante intenta anclarse:

* **Monitoreo de integridad de archivos (FIM):** alertar ante cualquier creación o modificación en `~/.ssh/authorized_keys`, `/etc/crontab`, `/etc/cron.*`, `/etc/systemd/system/`, `/etc/profile.d/`, `/etc/sudoers.d/` y `/etc/ld.so.preload`.

* **Auditoría con `auditd`:** registrar escrituras en directorios de arranque y reglas de ejecución periódica, correlacionando qué proceso realizó el cambio y bajo qué UID real (`auid`).

* **Revisión periódica de líneas base:** comparar listas de llaves SSH autorizadas, *timers* de `systemd` activos (`systemctl list-timers --all`) y unidades de usuario para detectar anomalías rápido.

* **Contraste entre entornos:** al igual que en Windows conviene vigilar técnicas de ocultamiento en metadatos como <a href="{{ _022_ads.url }}">Flujos de Datos Alternativos (ADS)</a>, en Linux la clave defensiva es no limitarse a `ps` o `cron`, sino auditar también los subsistemas modernos (`systemd`, `udev`, `PAM` y perfiles de shell).

## Cierre

Una persistencia bien diseñada en **Red Team** es sobria, estable y fácil de revertir al cerrar el reporte. Con el acceso asegurado y las bases de **<a href="{{ _026_enum_ofensiva.url }}">Enumeración</a>**, **<a href="{{ _027_estabilizacion_shell.url }}">Estabilización de Shells</a>** y **<a href="{{ _028_escalada_privilegios.url }}">Escalada de Privilegios</a>** cubiertas, el siguiente paso natural es aprender a **<a href="{{ _030_pivoting.url }}">pivotar y moverse lateralmente</a>** hacia redes internas que no son visibles desde fuera.
