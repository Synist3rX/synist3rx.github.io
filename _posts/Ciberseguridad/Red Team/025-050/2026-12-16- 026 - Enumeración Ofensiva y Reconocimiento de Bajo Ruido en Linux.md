---
title: "Enumeración Ofensiva y Reconocimiento de Bajo Ruido en Linux"
categories: [Ciberseguridad, Red Team]
tags: Linux Enumeración OpSec Reconocimiento
date: 2026-12-16 21:00
published: true
page_id: 26
---

{% assign _001_shell = site.posts | where: "page_id", 1 | first %}
{% assign _015_api = site.posts | where: "page_id", 15 | first %}
{% assign _016_metodos_http = site.posts | where: "page_id", 16 | first %}
{% assign _022_ads = site.posts | where: "page_id", 22 | first %}
{% assign _025_jwt = site.posts | where: "page_id", 25 | first %}

## El problema de la enumeración ruidosa

En una operación de **Red Team**, la enumeración suele decidir el ritmo de toda la intrusión. Un error común al empezar es lanzar scripts automáticos masivos apenas se obtiene acceso a una <a href="{{ _001_shell.url }}">Shell</a>. Ese enfoque genera ruido innecesario en registros del sistema, satura la salida con cientos de líneas irrelevantes y puede alertar a controles defensivos antes de encontrar una ruta útil.

La enumeración de bajo ruido no consiste en "no mirar nada", sino en **mirar con criterio**: formular una hipótesis concreta, ejecutar una consulta acotada, leer la señal importante y decidir si vale la pena profundizar o pivotar hacia otro vector.

## Mapa de superficie antes de ejecutar comandos

Antes de tocar el sistema o lanzar consultas, conviene definir qué información necesitas según el estado actual del acceso:

* **Contexto de ejecución:** qué usuario eres, qué grupo o privilegios efectivos tienes y qué tipo de sesión o <a href="{{ _001_shell.url }}">Shell</a> estás usando.

* **Entorno y rutas:** variables de entorno, rutas con permisos de escritura inusuales y herramientas o intérpretes disponibles.

* **Superficie local y de red:** procesos activos, servicios en ejecución, tareas programadas y puertos en escucha interna o externa.

* **Mecanismos de autenticación y datos:** archivos de configuración, tokens o credenciales mal protegidas, así como puntos de exposición HTTP, <a href="{{ _016_metodos_http.url }}">métodos HTTP</a> y <a href="{{ _015_api.url }}">APIs</a> internas.

## Caso práctico: de una shell en `www-data` a un vector interno

Imagina que obtienes acceso inicial como el usuario `www-data` en un servidor Linux (`app-prod-01`). El objetivo es mapear qué corre en el equipo y encontrar una ruta de escalada o movimiento sin ejecutar escáneres masivos.

En los siguientes bloques, cada comando ejecutado comienza con `$` para diferenciarlo claramente de los comentarios y de la salida esperada de la terminal.

### 1. Validar identidad, sesión y variables de entorno

Primero confirmamos quiénes somos, a qué grupos pertenecemos y si existe alguna variable de entorno sensible o un `PATH` mal configurado.

```bash
# Comando: verificar usuario actual, UID/GID y grupos efectivos
$ id && whoami
uid=33(www-data) gid=33(www-data) groups=33(www-data)
www-data
```

```bash
# Comando: revisar variables de entorno relevantes
$ env | grep -E '^(PATH|SHELL|USER|HOME|SUDO_USER)='
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
SHELL=/bin/sh
HOME=/var/www
```

**Desglose del comando `env | grep -E '^(PATH|SHELL|USER|HOME|SUDO_USER)='`:**

* `env`: imprime todas las variables de entorno de la sesión actual.

* `| grep -E`: filtra esa salida usando expresiones regulares extendidas (`-E`).

* `^(PATH|SHELL|USER|HOME|SUDO_USER)=`: el símbolo `^` asegura que la coincidencia empiece al inicio de la línea, los paréntesis agrupan las variables que nos interesan separadas por `|` (*OR*), y el `=` final evita falsos positivos con otras variables de nombres parecidos.

**Análisis:** Somos un usuario estándar de servicio sin grupos privilegiados y con una shell limitada (`/bin/sh`). El `PATH` no tiene rutas anómalas en este ejemplo, así que descartamos manipulaciones obvias del entorno y pasamos a observar qué procesos están vivos.

### 2. Inspeccionar procesos y puertos internos

En vez de revisar todo el sistema de archivos a ciegas, miramos qué servicios corren bajo `root` o usuarios locales y qué puertos escuchan solo en `localhost`.

```bash
# Comando: listar procesos relevantes filtrando hilos del kernel
$ ps -eo user:15,pid,cmd --sort=user | grep -vE '^(root\s+\[|kworker|ksoftirqd|migration|rcu_)'
USER               PID CMD
root              1104 /usr/sbin/cron -f
root              1420 /usr/bin/python3 /opt/internal-api/app.py
www-data          1885 /bin/sh
```

**Desglose del comando `ps`:**

* `-e`: muestra todos los procesos del sistema, no solo los de tu sesión.

* `-o user:15,pid,cmd`: define un formato personalizado con tres columnas: usuario (con ancho fijo de 15 caracteres para que no se corte ni se desalinee), identificador de proceso (`pid`) y comando completo (`cmd`).

* `--sort=user`: ordena la salida por usuario para localizar rápido qué corre como `root`.

* `grep -vE '^(root\s+\[|kworker|ksoftirqd|migration|rcu_)'`: la bandera `-v` invierte el filtro (oculta lo que coincida). Así eliminamos hilos internos del kernel como `kworker`, `ksoftirqd` o procesos de `root` entre corchetes `[...]`, dejando únicamente procesos de usuario y servicios reales.

```bash
# Comando: revisar puertos en escucha sin resolver nombres DNS
$ ss -tulnp 2>/dev/null || netstat -tulnp 2>/dev/null
Netid  State   Recv-Q  Send-Q  Local Address:Port   Peer Address:Port
tcp    LISTEN  0       128     0.0.0.0:80           0.0.0.0:*
tcp    LISTEN  0       128     127.0.0.1:8085       0.0.0.0:*
```

**Desglose del comando `ss` / `netstat`:**

* `-t` / `-u`: muestra sockets TCP y UDP.

* `-l`: filtra únicamente los que están en estado de escucha (`LISTEN`).

* `-n`: evita resolver nombres DNS o nombres de servicio para que la respuesta sea inmediata y no genere tráfico de red innecesario.

* `-p`: intenta mostrar el proceso/PID asociado al puerto (si el usuario tiene permisos para verlo).

* `2>/dev/null || ...`: silencia mensajes de error (`stderr`) si la herramienta falla o no existe y, mediante `||`, ejecuta `netstat` como respaldo automático.

**Análisis:** Aquí aparece la primera señal fuerte. Hay un servicio en Python (`/opt/internal-api/app.py`) corriendo como **`root`** y un puerto interno **`127.0.0.1:8085`** que no está expuesto hacia el exterior.

### 3. Comprobar permisos, tareas y binarios con criterio

En lugar de lanzar un recorrido masivo sobre todo el sistema de archivos, revisamos primero la ruta del servicio detectado y hacemos consultas puntuales sobre rutas de tareas/servicios o binarios SUID fuera de rutas estándar solo cuando el contexto lo amerita.

```bash
# Comando: verificar permisos de escritura en /opt/internal-api
$ ls -la /opt/internal-api/
drwxr-xr-x 2 root     root     4096 Dec 16 19:10 .
drwxr-xr-x 3 root     root     4096 Dec 10 08:22 ..
-rw-r--r-- 1 root     root     2140 Dec 16 19:08 app.py
-rw-rw-r-- 1 root     www-data  412 Dec 16 19:10 backup.sh
```

```bash
# Comando: comprobar permisos de escritura en rutas clave de tareas y servicios
$ find /etc/cron* /etc/systemd/system /opt /srv -writable 2>/dev/null
/opt/internal-api/backup.sh
```

```bash
# Comando: buscar binarios SUID fuera de rutas estándar
$ find /usr/local/bin /opt /srv -perm -4000 -type f 2>/dev/null
/usr/local/bin/custom-helper
```

**Desglose del comando `find /usr/local/bin /opt /srv -perm -4000 -type f 2>/dev/null`:**

* `find /usr/local/bin /opt /srv`: limita la búsqueda a rutas donde suelen aparecer herramientas propias o aplicaciones, evitando recorrer todo el sistema.

* `-perm -4000`: filtra archivos que tengan activo el bit **SUID** (`4000` en octal), lo que permite que se ejecuten con los privilegios del propietario del archivo (a menudo `root`).

* `-type f`: limita el resultado a archivos regulares (excluye directorios, enlaces simbólicos o sockets).

* `2>/dev/null`: oculta los errores de *Permission denied* al recorrer directorios restringidos.

* Las rutas acotadas permiten revisar binarios SUID fuera de las ubicaciones estándar sin generar una lectura masiva de todo el sistema de archivos.

**Análisis:** No podemos editar `app.py`, pero `backup.sh` pertenece al grupo `www-data` y tiene permisos de escritura (`-rw-rw-r--`). Si un `cron` o el propio servicio ejecuta ese script como `root`, ya tenemos una hipótesis clara de escalada de privilegios sin haber generado apenas ruido en el disco.

### 4. Reconocimiento HTTP interno y de APIs antes de explotar

Antes de tocar archivos o lanzar pruebas agresivas, inspeccionamos cómo responde el servicio interno en `127.0.0.1:8085` (y cómo se comporta un endpoint de <a href="{{ _015_api.url }}">API</a>) usando <a href="{{ _016_metodos_http.url }}">métodos HTTP</a> mínimos.

```bash
# Comando: inspeccionar cabeceras HTTP y redirecciones sin descargar el cuerpo completo
$ curl -sIL -X HEAD "http://127.0.0.1:8085/api/v1/status"
HTTP/1.1 401 Unauthorized
Content-Type: application/json
WWW-Authenticate: Bearer realm="internal"
```

```bash
# Comando: consultar un endpoint con cabecera de aceptación para observar códigos y respuestas
$ curl -s -i -X GET -H "Accept: application/json" "http://127.0.0.1:8085/api/v1/status" | head -n 25
HTTP/1.1 401 Unauthorized
Content-Type: application/json
WWW-Authenticate: Bearer realm="internal"

{"error": "Missing or invalid JWT token"}
```

**Desglose del comando `curl`:**

* `-s` (*silent*): oculta la barra de progreso y mensajes de error para mantener la salida limpia.

* `-i` (*include*): incluye las cabeceras de respuesta HTTP junto con el cuerpo, permitiéndonos ver códigos de estado, servidor y esquemas de autenticación (`WWW-Authenticate`).

* `-I` / `-X HEAD`: solicita solo las cabeceras HTTP (`HEAD`) y `-L` sigue redirecciones si existieran.

* `-H "Accept: application/json"`: envía una cabecera HTTP personalizada para indicar el formato de respuesta esperado.

* `| head -n 25`: recorta la salida a las primeras 25 líneas para evitar saturar la terminal si una respuesta es extensa.

**Análisis:** El servicio requiere autenticación Bearer mediante un token <a href="{{ _025_jwt.url }}">JWT</a>. Gracias a peticiones limpias y acotadas sabemos qué tecnología hay detrás, qué formato espera y evitamos lanzar *fuzzing* innecesario contra un puerto que ni siquiera responde sin token.

## Técnicas avanzadas de enumeración de bajo ruido

Cuando el caso básico no revela una vía inmediata, un operador de Red Team necesita ir un paso más allá sin caer en herramientas ruidosas. Estas técnicas aprovechan **características nativas del kernel, utilidades estándar (*Living off the Land*) y archivos virtuales** que rara vez se vigilan con el mismo detalle que un binario externo.

### 1. Detección rápida de entorno y contención (Contenedor vs. Host)

Antes de invertir tiempo buscando vectores de kernel o servicios del sistema, conviene verificar si estás dentro de un **contenedor** (Docker, Kubernetes, LXC) o frente a un host real, y qué sistemas de archivos están montados como solo lectura (`ro`).

```bash
# Comando: comprobar indicios de contenedorización sin utilidades externas
$ ls -la /.dockerenv 2>/dev/null; grep -E 'docker|lxc|kubepods' /proc/1/cgroup 2>/dev/null
```

```bash
# Comando: revisar puntos de montaje relevantes (ej. sistemas en solo lectura o sin ejecución)
$ grep -E ' (ro|noexec|nosuid)' /proc/mounts | head -n 15
```

**Análisis:** Si encuentras `/.dockerenv` o referencias a `docker`/`kubepods` en `/proc/1/cgroup`, tus hipótesis cambian de inmediato: en lugar de buscar solo escalada local hacia `root`, priorizarás buscar credenciales de orquestación, *secrets* montados o malconfiguraciones para escape de contenedor.

### 2. Lectura directa de `/proc` (sin invocar `ps` ni `ss`)

Muchos sistemas de monitoreo (`auditd` o EDRs) crean reglas sobre la ejecución frecuente de binarios como `ps`, `netstat`, `ss` o `top`. En Linux, casi toda esa información vive en texto plano o legible dentro del sistema de archivos virtual `/proc`.

```bash
# Comando: enumerar línea de comandos de procesos activos usando solo builtins de bash
$ for p in /proc/[0-9]*; do [ -r "$p/cmdline" ] && printf "%s: %s\n" "${p##*/}" "$(tr '\0' ' ' < "$p/cmdline")"; done 2>/dev/null
1: /sbin/init
1104: /usr/sbin/cron -f
1420: /usr/bin/python3 /opt/internal-api/app.py
1885: /bin/sh
```

**Desglose del comando:**

* `for p in /proc/[0-9]*`: recorre únicamente los directorios numéricos en `/proc`, donde cada número corresponde a un PID activo.

* `[ -r "$p/cmdline" ]`: comprueba si tienes permiso de lectura sobre el archivo `cmdline` antes de intentar abrirlo.

* `${p##*/}`: expansión de parámetro de Bash que recorta la ruta para imprimir solo el número de PID.

* `tr '\0' ' ' < "$p/cmdline"`: el kernel separa los argumentos de un proceso con bytes nulos (`\0`); `tr` los convierte en espacios para que sea legible en pantalla.

**Tip operativo:** en `/proc/<PID>/environ` también puedes revisar variables de entorno de procesos que corren bajo tu mismo usuario (y en ocasiones detectar tokens o rutas heredadas) sin ejecutar `env` ni `ps eww`.

### 3. Linux Capabilities en lugar de solo SUID

En distribuciones modernas, los administradores suelen evitar el bit SUID y delegar privilegios granulares usando **Linux Capabilities**. Si solo buscas `-perm -4000`, pasarás por alto binarios muy peligrosos.

```bash
# Comando: buscar binarios con capabilities asignadas en rutas de aplicación y sistema
$ getcap -r /usr/bin /usr/local/bin /opt 2>/dev/null
/usr/bin/python3.11 cap_setuid=ep
/usr/bin/tar cap_dac_read_search=ep
```

**Desglose:**

* `getcap -r`: recorre de forma recursiva las rutas indicadas buscando atributos extendidos de *capabilities*. Acotar a `/usr/bin`, `/usr/local/bin` y `/opt` es mucho más silencioso que ejecutar `getcap -r /`.

* `cap_setuid=ep`: significa que el binario puede cambiar su UID (por ejemplo, a `0` / `root`) de forma efectiva (`e`) y permitida (`p`). Un intérprete como `python3` con `cap_setuid+ep` equivale a una escalada directa.

* `cap_dac_read_search=ep`: permite omitir comprobaciones de permisos de lectura de archivos (útil para leer configuraciones protegidas o `/etc/shadow`).

### 4. `systemd` Timers, unidades y ACLs ocultas

Además del clásico `cron`, las tareas automatizadas modernas se ejecutan mediante **timers de `systemd`**. Y más allá de los permisos clásicos `rwx`, algunos archivos tienen **Listas de Control de Acceso (ACLs)** que `ls -l` apenas insinúa con un signo `+`.

```bash
# Comando: listar timers activos de systemd sin paginador
$ systemctl list-timers --all --no-pager
```

```bash
# Comando: identificar archivos con ACLs extendidas en una ruta de scripts o tareas
$ ls -la /opt/scripts/ | grep '+'
-rw-rw----+ 1 root root 520 Dec 16 18:45 sync-reports.sh
```

```bash
# Comando: inspeccionar la ACL exacta del archivo detectado
$ getfacl /opt/scripts/sync-reports.sh 2>/dev/null
```

**Tip operativo:** cuando veas un `+` al final de la cadena de permisos (por ejemplo `-rw-rw----+`), usa `getfacl` para descubrir qué usuario o grupo tiene acceso extra aunque no sea el propietario aparente.

### 5. Privilegios `sudo`, reglas y contexto interno

Si tu usuario permite ejecutar `sudo -l`, hazlo **una sola vez** y analiza bien la salida. Presta atención especial a:

* **`LD_PRELOAD` / `LD_LIBRARY_PATH` en `env_keep`:** permiten cargar bibliotecas compartidas maliciosas si puedes ejecutar cualquier binario permitido con `sudo`.

* **Comodines (`*`) o rutas relativas:** una regla como `(root) NOPASSWD: /usr/bin/tar * /var/backups` suele ser abusable.

* **Intérpretes o editores (`vim`, `less`, `find`, `awk`, `python3`):** muchos permiten escapar hacia una shell privilegiada.

Si no tienes contraseña para `sudo -l`, usa `sudo -n -l 2>/dev/null`: la bandera `-n` (*non-interactive*) evita que el comando se quede esperando una contraseña y falle en silencio sin generar intentos de autenticación fallidos en `/var/log/auth.log`.

### 6. Descubrimiento de red interna sin `nmap` ni herramientas externas

Cuando necesitas conocer qué otros hosts existen en la red interna sin subir binarios ni lanzar escaneos agresivos:

```bash
# Comando: revisar vecinos ARP/NDP ya conocidos por el sistema
$ ip neigh show
```

```bash
# Comando: revisar tabla de rutas para identificar subredes internas
$ ip route show
```

```bash
# Comando: comprobar un puerto TCP puntual usando solo Bash (/dev/tcp)
$ timeout 1 bash -c '</dev/tcp/10.10.10.5/8080' 2>/dev/null && echo "Abierto" || echo "Cerrado"
```

**Desglose del truco `/dev/tcp`:**

* Bash soporta de forma nativa abrir sockets TCP mediante rutas virtuales `/dev/tcp/<IP>/<PUERTO>`.

* `timeout 1` asegura que la prueba no se quede colgada si el puerto está filtrado por firewall.

* Como se ejecuta sin subir `nmap` ni `netcat`, es ideal para verificar 1 o 2 puertos clave que descubriste en `/etc/hosts`, logs o archivos de configuración.

### 7. Búsqueda quirúrgica de credenciales y configuración

Evita recorrer todo `/` con `grep -rn "password" /`. En su lugar, busca **archivos de configuración concretos** en rutas donde suelen vivir aplicaciones, bases de datos y respaldos:

```bash
# Comando: localizar archivos de entorno o configuración en rutas web y de aplicación
$ find /var/www /opt /srv -maxdepth 4 -type f \( -name "*.env" -o -name "*config*.yml" -o -name "*.conf" -o -name "*.bak" \) 2>/dev/null
```

**Tip operativo:** revisa también `/var/backups`, `/etc/hosts`, `~/.ssh/known_hosts` (si es legible) y archivos de *sockets* UNIX (`find /run /var/run -type s 2>/dev/null`), especialmente el socket de Docker (`/var/run/docker.sock`) o sockets de APIs locales.

## Resumen rápido: Señal vs. Ruido

| Etapa | Qué evitar (Alto ruido) | Alternativa recomendada (Bajo ruido) |
| :--- | :--- | :--- |
| **Procesos** | Ejecutar scripts automáticos o `ps aux` repetidamente | Lectura puntual con `ps -eo ...` o `/proc/[0-9]*/cmdline` |
| **Red local** | Subir `nmap` y barrer toda la subred | `ss -tulnp`, `ip neigh`, `ip route` y `/dev/tcp` puntual |
| **Permisos / Escalada** | `find / -writable` o `getcap -r /` sin filtros | Rutas acotadas (`/opt`, `/etc/cron*`, `/usr/bin`) y `sudo -n -l` |
| **Credenciales** | `grep -rn "password" /` en todo el disco | Búsqueda dirigida con `-maxdepth` en `/var/www`, `/opt` y `/srv` |
| **Web / APIs** | *Fuzzing* masivo a ciegas | Peticiones `curl -sIL` / `-si` acotadas con `head` |

## Criterios para descartar o pivotar

Una enumeración efectiva exige disciplina para cortar pérdidas:

* **Descarta falsos positivos rápidos:** que un archivo exista, un binario tenga SUID o un puerto esté abierto no implica explotación directa; confirma si hay control de entrada o permiso real.

* **Evita encadenar suposiciones:** si una ruta requiere condiciones que no controlas y no ves forma de alterarlas, anótala y cambia de frente.

* **Documenta lo descartado:** registrar qué ya revisaste evita repetir comprobaciones cuando el entorno cambia o aparece un nuevo acceso.

Llevar este orden te ayuda a reducir la cantidad de comandos que lanzas y, en consecuencia, el rastro que dejas en el sistema. Sin embargo, al terminar una ronda de enumeración suele surgir una duda muy común: si ya se ejecutaron varias consultas en la sesión, *¿conviene borrar los logs o limpiar el historial de comandos para pasar aún más desapercibido?*

## Mito de OpSec: por qué no borrar logs ni el historial

A primera vista, borrar archivos de registro en `/var/log/` o vaciar `~/.bash_history` parece la continuación lógica de un enfoque de bajo ruido. En la práctica, **manipular logs o el historial durante el reconocimiento suele ser contraproducente**:

* **Genera más alerta que la propia enumeración:** truncar logs, detener servicios de registro o alterar la auditoría del kernel (`auditd`) suele disparar alertas de alta severidad en un SIEM, mucho más llamativas que haber ejecutado un `ps` o un `ss`.

* **Falsa sensación de invisibilidad:** el historial de la shell no es la única fuente de telemetría. Existen registros de procesos, red, servicios web y auditoría del sistema que no dependen de `~/.bash_history`.

* **Riesgo operativo:** tocar archivos del sistema en caliente puede corromper servicios, romper la sesión o hacerte perder contexto útil.

En lugar de intentar limpiar huellas a mitad del camino, conviene aplicar **hábitos de OpSec preventivos**:

* **No generar ruido desde el origen:** prioriza consultas nativas, puntuales y basadas en hipótesis en vez de escaneos masivos.

* **Mantener el entorno limpio:** evita dejar scripts o archivos temporales olvidados en `/tmp` o `/dev/shm`.

* **Controlar la sesión si aplica:** en entornos de laboratorio donde necesites evitar persistencia en el historial, desactiva el volcado desde el inicio de la sesión (por ejemplo, con `unset HISTFILE`) en lugar de borrar archivos después.

## Huella y mirada defensiva

Aunque este flujo reduce drásticamente el volumen de eventos frente a un script automático, no es invisible. La ejecución de `curl` hacia puertos internos, lecturas sobre rutas en `/opt` o modificaciones en scripts compartidos pueden quedar registradas en auditoría de kernel (`auditd`) o en los logs de la propia aplicación.

## Cierre

En entornos que aplican controles de integridad de archivos o técnicas de ocultamiento como <a href="{{ _022_ads.url }}">Flujos de Datos Alternativos (ADS)</a>, el defensor busca precisamente coherencia entre el proceso que ejecuta una acción, el usuario asociado y el patrón de acceso. Entender esa huella desde el lado ofensivo permite afinar la **OpSec** y, al mismo tiempo, diseñar mejores detecciones en **Blue Team**.
