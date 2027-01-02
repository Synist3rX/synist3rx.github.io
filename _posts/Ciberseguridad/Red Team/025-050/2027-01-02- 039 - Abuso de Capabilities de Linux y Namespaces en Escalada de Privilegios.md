---
title: "Abuso de Capabilities de Linux y Namespaces en Escalada de Privilegios"
categories: [Ciberseguridad, Red Team]
tags: [Linux, Red Team, Capabilities, Namespaces, Escalada, OpSec]
date: 2027-01-02
published: true
page_id: 39
---

{% assign _026_enum_ofensiva = site.posts | where: "page_id", 26 | first %}
{% assign _028_escalada_priv = site.posts | where: "page_id", 28 | first %}
{% assign _031_evasion_deteccion_opsec = site.posts | where: "page_id", 31 | first %}
{% assign _037_living_off_the_land = site.posts | where: "page_id", 37 | first %}

Tradicionalmente, al auditar un sistema Linux en busca de vectores de escalada de privilegios, el primer instinto es buscar binarios con el bit **SUID** activo (`find / -perm -4000`). Sin embargo, en sistemas modernos muchos administradores reemplazan SUID por **Linux Capabilities** con la idea de aplicar el principio de mínimo privilegio.

En la práctica, asignar una capacidad equivocada a un binario legítimo (como `python3`, `tar`, `perl`, `vim` o `gdb`) puede conceder privilegios capaces de escalar a `root` o de comprometer el sistema. Además, **no aparece en las búsquedas clásicas de SUID** y puede pasar desapercibido en auditorías superficiales.

> **Aviso de laboratorio:** Todas las pruebas y comandos de este artículo deben ejecutarse únicamente en entornos propios, laboratorios controlados o sistemas con autorización explícita por escrito.

### 📋 Ficha Técnica

| Atributo | Detalle |
| :--- | :--- |
| **Entorno** | GNU/Linux (servidores estándar, hosts de contenedores y entornos endurecidos) |
| **Herramientas** | `getcap`, `capsh`, `getfattr`, `python3`, `tar`, `gdb`, lectura directa de `/proc` |
| **Enfoque** | Conjuntos de *capabilities*, `security.capability` (`xattr`), explotación práctica, *namespaces* (`uid_map`), detección (`auditd`) y *hardening* |
| **Relación** | Complementa Enumeración Ofensiva, Escalada de Privilegios, Living off the Land y OpSec en Linux |

## Índice

* [1. Qué son las Capabilities y cómo funcionan los 5 conjuntos](#fundamentos-capabilities)
* [2. Enumeración de bajo ruido (con y sin `getcap`)](#enumeracion-capabilities)
* [3. Capacidades críticas y abuso práctico](#abuso-capabilities)
* [4. Capabilities dentro de *Namespaces* y contenedores](#namespaces-contenedores)
* [5. Detección con `auditd` y *hardening* verificable](#deteccion-hardening)
* [6. Matriz rápida de referencia y diagnóstico](#matriz-referencia)

<br>

---

<div id="fundamentos-capabilities"></div>

## 1. Qué son las Capabilities y cómo funcionan los 5 conjuntos

Desde el kernel 2.2, Linux divide los privilegios absolutos de `root` en unidades más pequeñas llamadas **capabilities** (documentadas en `capabilities(7)`). En lugar de darle a un programa todo el poder del superusuario solo para abrir el puerto 80, puedes asignarle únicamente `cap_net_bind_service`.

A nivel de proceso y archivo existen **cinco conjuntos** clave:

* **Permitted (`p`):** el techo de capacidades que el proceso *puede* activar en algún momento.
* **Effective (`e`):** las capacidades que el kernel verifica *actualmente* para permitir o denegar una acción privilegiada.
* **Inheritable (`i`):** las capacidades que pueden preservarse a través de un `execve()` hacia un nuevo proceso hijo.
* **Ambient:** introducidas en Linux 4.3 para permitir que procesos no privilegiados hereden capacidades de forma más predecible.
* **Bounding (`CapBnd`):** el límite absoluto del proceso; ninguna operación `execve()` puede obtener una capacidad que no esté en este conjunto.

### ¿Cuál es la diferencia práctica entre `+ep`, `+p` y `+ei`?

* **`= cap_setuid+ep`:** la capacidad está en *Permitted* y *Effective* desde el arranque del binario; puede usarse de inmediato.
* **`= cap_setuid+p` (sin `+e`):** puede seguir siendo relevante en programas que pueden activar capacidades por sí mismos mediante `capset()`, pero el binario debe ofrecer una vía para hacerlo; no todas las aplicaciones pueden convertir `Permitted` en `Effective`.
* **`= cap_setuid+ei`:** permite que el conjunto *Inheritable* se preserve en determinadas cadenas de `execve()`, siempre que el proceso padre y el binario siguiente estén preparados para recibirla.

En disco, Linux no guarda estos permisos en los bits clásicos `rwx`, sino en un atributo extendido (`xattr`) llamado **`security.capability`**. Si un archivo se copia con `cp` normal (sin `-a` o `--preserve=xattr`), pierde sus *capabilities*.

<br>

---

<div id="enumeracion-capabilities"></div>

## 2. Enumeración de bajo ruido (con y sin `getcap`)

Como extensión directa a lo visto en <a href="{{ _026_enum_ofensiva.url }}" target="_blank" rel="noopener noreferrer">Enumeración Ofensiva y Reconocimiento de Bajo Ruido</a>, existen dos niveles de revisión: **binarios en disco** y **capacidades del proceso actual**.

### Con herramientas estándar (`getcap`, `capsh` y `getfattr`)

```bash
# Buscar binarios con file capabilities asignadas en todo el sistema
❯ getcap -r / 2>/dev/null

# Consultar las capacidades efectivas, permitidas y el bounding set del proceso actual
❯ capsh --print

# Inspeccionar el atributo extendido crudo en un binario concreto
❯ getfattr -d -m security.capability /usr/bin/python3
```

### Sin `getcap` instalado (lectura directa en `/proc`)

En contenedores mínimos (Alpine/BusyBox) o servidores endurecidos donde `libcap` no está instalado, puedes consultar las máscaras hexadecimales del proceso actual directamente en `/proc/self/status`, junto con otros dos indicadores críticos (`NoNewPrivs` y `Seccomp`):

```bash
# Mostrar máscaras de capabilities, NoNewPrivs y filtro Seccomp del proceso actual
❯ grep -E '^(Cap|NoNewPrivs|Seccomp)' /proc/self/status
```

Si `NoNewPrivs` es `1`, el kernel impedirá que el proceso o sus hijos adquieran nuevos privilegios mediante SUID o *file capabilities*. Por su parte, si `Seccomp` es `2` (modo filtro), ciertas *syscalls* pueden estar bloqueadas aunque el proceso tenga una capacidad nominalmente activa.

Para decodificar una máscara hexadecimal obtenida de `CapEff` o `CapBnd`:

```bash
# Decodificar una máscara hexadecimal usando capsh (en el host o en tu laboratorio)
❯ capsh --decode=0000003fffffffff
```

<br>

---

<div id="abuso-capabilities"></div>

## 3. Capacidades críticas y abuso práctico

En línea con las metodologías de <a href="{{ _028_escalada_priv.url }}" target="_blank" rel="noopener noreferrer">Escalada de Privilegios en Linux</a> y <a href="{{ _037_living_off_the_land.url }}" target="_blank" rel="noopener noreferrer">Living off the Land en Linux</a>, estas son las capacidades que con mayor frecuencia permiten escalar a `root` o comprometer el sistema cuando se asignan a binarios equivocados:

### `cap_setuid` y `cap_setgid` (la vía más directa)

Permiten cambiar arbitrariamente el `UID` o `GID` del proceso. Si `cap_setuid` está presente en un intérprete como `python3` o `perl`, la escalada es inmediata:

```bash
# Python 3 con cap_setuid+ep
❯ python3 -c 'import os; os.setuid(0); os.system("/bin/sh")'

# Perl con cap_setuid+ep
❯ perl -e 'use POSIX qw(setuid); POSIX::setuid(0); exec "/bin/sh";'
```

*(Nota: si solo tiene `cap_setgid`, no obtendrás `uid=0`, pero podrás asumir grupos privilegiados como `shadow`, `docker` o `disk` y escalar desde ahí).*

### `cap_dac_read_search` (lectura arbitraria de archivos)

Permite ignorar los permisos de lectura (`DAC`) en archivos y de búsqueda en directorios. Permite leer `/etc/shadow`, llaves privadas SSH en `/root/.ssh/`, configuraciones o *tokens* internos:

```bash
# Ejemplo con tar teniendo cap_dac_read_search+ep
❯ tar -cf - /etc/shadow | tar -xOf -
```

### `cap_dac_override` (lectura y escritura arbitraria)

Más peligrosa aún que la anterior: ignora las comprobaciones de lectura, escritura y ejecución. En un editor o intérprete permite modificar `/etc/passwd`, `/etc/sudoers` o inyectar llaves en `/root/.ssh/authorized_keys` sin ser `root`.

### `cap_chown` y `cap_fowner` (control de propiedad y permisos)

* **`cap_chown`** permite cambiar el propietario y grupo de cualquier archivo del sistema (por ejemplo, apropiarse de `/etc/shadow` o de un *script* de `cron`).
* **`cap_fowner`** permite ignorar la verificación de que el proceso sea dueño del archivo en operaciones como `chmod`, facilitando volver escribible un archivo crítico propiedad de `root`.

### `cap_net_raw` (captura de tráfico local)

Permite abrir *raw sockets* para inspeccionar tráfico de red en la interfaz del host (por ejemplo, con `tcpdump`, `tshark` o un *script* mínimo en Python). Aunque no da `root` por sí sola, en redes internas sin cifrado (HTTP, FTP, Telnet, SNMPv1/v2) suele exponer credenciales y *tokens* de sesión.

### `cap_sys_ptrace` (inyección en procesos)

Permite depurar e inspeccionar la memoria de otros procesos del sistema, sujetos además a restricciones como `ptrace_scope`, los namespaces de usuario/PID y las políticas de LSM. Si un binario como `gdb` o `python3` tiene `cap_sys_ptrace` en un entorno sin aislamiento adecuado, puede ser posible adjuntarse a un proceso privilegiado y ejecutar código en su contexto.

### `cap_sys_admin` (el "mini-root")

Concentra operaciones privilegiadas como montar sistemas de archivos (`mount`), manipular *namespaces*, gestionar `cgroups` y acceder a funciones críticas del kernel. Su impacto depende del contexto de namespaces y del kernel; no debe considerarse automáticamente equivalente a `root` en el host.

<br>

---

<div id="namespaces-contenedores"></div>

## 4. Capabilities dentro de *Namespaces* y contenedores

Un error común al revisar salidas de `capsh --print` o `/proc/self/status` dentro de un contenedor es asumir que tener **`cap_sys_admin`** o **`cap_setuid`** significa automáticamente tener `root` en el host físico.

En realidad, el alcance de una capacidad depende estrictamente del **namespace** en el que se ejecuta el proceso:

* **Contenedores sin `user namespaces` (privilegiados o mal configurados):** si un contenedor recibe `--privileged` o `--cap-add=SYS_ADMIN` compartiendo el *user namespace* del host, sí puede montar discos físicos (`/dev/sda1`), manipular `cgroups` o intentar escapar hacia el sistema anfitrión.
* **Contenedores con `user namespaces` aislados:** un proceso puede aparecer como `uid=0` con todas las capacidades *dentro* de su propio *namespace*, pero el kernel traduce ese `UID` a un usuario sin privilegios en el host (por ejemplo `100000`), bloqueando cualquier acción fuera de su aislamiento.

### Cómo verificar el mapeo real (`uid_map`)

```bash
# Formato: <uid_dentro_del_ns>  <uid_en_el_host>  <cantidad_de_ids>
❯ cat /proc/self/uid_map
```

* Si ves `0          0 4294967295`, tu `uid=0` **sí coincide con `root` real del host**.
* Si ves `0     100000      65536`, tu `uid=0` está mapeado al usuario sin privilegios `100000` en el host.

Por eso, antes de asumir un vector de escape en un contenedor, siempre verifica tres cosas en conjunto: `cat /proc/self/uid_map`, si hay dispositivos reales del host expuestos (`ls -la /dev`), y el estado de `NoNewPrivs` / `Seccomp` en `/proc/self/status`.

<br>

---

<div id="deteccion-hardening"></div>

## 5. Detección con `auditd` y *hardening* verificable

Tal como vimos en <a href="{{ _031_evasion_deteccion_opsec.url }}" target="_blank" rel="noopener noreferrer">Evasión de Detección y OpSec en Linux</a>, las capacidades extendidas se almacenan como **atributos extendidos (`xattr`)** en el sistema de archivos (`security.capability`). Desde el lado defensivo, pueden auditarse y endurecerse de forma muy precisa:

### Reglas de auditoría (`auditd`)

```bash
# Detectar modificaciones de capabilities sobre procesos en tiempo real
-a always,exit -F arch=b64 -S capset -k cap_modification

# Detectar asignación de file capabilities mediante setxattr (usado por setcap)
-a always,exit -F arch=b64 -S setxattr,lsetxattr,fsetxattr -k file_cap_change
```

### Prácticas de *hardening*

1. **Nunca asignar capabilities a intérpretes genéricos:** evitar por completo `setcap` sobre `python3`, `perl`, `ruby`, `bash`, `tar`, `vim` o `gdb`.
2. **Revisar periódicamente con `getcap -r / 2>/dev/null`:** comparar la salida contra una línea base conocida del servidor.
3. **Activar `NoNewPrivileges=yes` en unidades `systemd`:** impide que un servicio o cualquiera de sus procesos hijos adquiera nuevos privilegios mediante SUID o *file capabilities*.
4. **Restringir el *Bounding Set* en contenedores y servicios:** en `systemd` con `CapabilityBoundingSet=` (por ejemplo, dejando únicamente `CAP_NET_BIND_SERVICE` si un servicio web solo necesita el puerto 80/443), y en Docker/Podman usando `--cap-drop=ALL` y añadiendo solo lo indispensable.

<br>

---

<div id="matriz-referencia"></div>

## 6. Matriz rápida de referencia y diagnóstico

| Capability | Impacto típico | Binarios peligrosos si la poseen | Prioridad en auditoría |
| :--- | :--- | :--- | :--- |
| **`cap_setuid`** | Escalada directa a `uid=0` (`root`). | `python3`, `perl`, `ruby`, `php` | **Crítica** |
| **`cap_sys_admin`** | Operaciones de montaje, `cgroups` y posible escape. | Cualquier binario/contenedor | **Crítica** |
| **`cap_dac_override`** | Lectura y escritura arbitraria en disco. | Editores, intérpretes, `vim` | **Crítica** |
| **`cap_sys_ptrace`** | Inyección y lectura de memoria en otros procesos. | `gdb`, `python3`, depuradores | **Crítica** |
| **`cap_dac_read_search`** | Lectura arbitraria (`/etc/shadow`, llaves SSH). | `tar`, `cp`, `python3`, `cat` | **Alta** |
| **`cap_chown` / `cap_fowner`** | Cambio de propietario o permisos de archivos críticos. | `python3`, utilidades de archivos | **Alta** |
| **`cap_net_raw`** | Captura de tráfico en la red local (*sniffing*). | `tcpdump`, `python3`, `wireshark` | **Media** |

## Cierre

Cuando audites un entorno Linux moderno y no encuentres binarios SUID ni reglas claras en `sudo -l`, revisar las **capabilities** (y el contexto de **namespaces** donde operan) suele revelar privilegios ocultos que pasaron completamente fuera del radar.
