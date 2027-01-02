---
title: "Recolección y Abuso de Credenciales en Linux: PAM, SSH Agents, Keyrings y Memoria"
categories: [Ciberseguridad, Red Team]
tags: [Linux, Red Team, Credenciales, SSH, PAM, Keyring, OpSec]
date: 2027-01-11
published: true
page_id: 48
---

{% assign _026_enum_ofensiva = site.posts | where: "page_id", 26 | first %}
{% assign _030_movimiento_lateral = site.posts | where: "page_id", 30 | first %}
{% assign _031_evasion_deteccion_opsec = site.posts | where: "page_id", 31 | first %}
{% assign _047_persistencia_sigilosa_linux = site.posts | where: "page_id", 47 | first %}

En <a href="{{ _047_persistencia_sigilosa_linux.url }}">Persistencia Sigilosa en Linux</a> vimos cómo subsistemas como `PAM` o `udev` permiten mantener acceso en el tiempo. El paso lógico siguiente dentro de una auditoría defensiva —especialmente antes de revisar un salto lateral en <a href="{{ _030_movimiento_lateral.url }}">Movimiento Lateral y Pivoting</a>— es **entender dónde residen y cómo circulan las credenciales vivas dentro de un host Linux**.

A diferencia de los archivos estáticos en texto plano, las credenciales en memoria y en sesión (**`SSH Agents`**, **almacenes `Keyring`/`KWallet`**, **cachés de `sudo`**, **variables de entorno** y **flujos `PAM`**) pueden pasar desapercibidas en auditorías básicas. Este manual de campo cubre su mecánica interna, verificación segura en laboratorio, telemetría con `auditd`/`eBPF` y medidas reales de *hardening*.

> **Aviso de laboratorio:** Todas las pruebas y comandos de este artículo deben ejecutarse únicamente en entornos propios, laboratorios controlados o sistemas con autorización explícita por escrito.

### 📋 Ficha Técnica

| Atributo | Detalle |
| :--- | :--- |
| **Entorno** | GNU/Linux (servidores y estaciones de trabajo) |
| **Herramientas** | `ssh-add`, `ss`, `gdb`/`gcore` (laboratorio), `secret-tool`, `auditd`, `eBPF` (`bpftrace`) |
| **Enfoque** | Abuso de `SSH_AUTH_SOCK`, lectura de `/proc/<pid>/environ`, sesiones `Keyring`, riesgo en `pam_exec.so`, límites de `ptrace_scope`, detección y *hardening* |
| **Relación** | Complementa Enumeración (`#026`), Movimiento Lateral (`#030`), OpSec (`#031`) y Persistencia Sigilosa (`#047`) |

## Índice

- [Índice](#índice)
- [1. Abuso de `SSH Agent Forwarding` (`SSH_AUTH_SOCK`)](#1-abuso-de-ssh-agent-forwarding-ssh_auth_sock)
  - [Verificación en un host comprometido](#verificación-en-un-host-comprometido)
- [2. Credenciales expuestas en procesos (`/proc/<pid>/environ` y `cmdline`)](#2-credenciales-expuestas-en-procesos-procpidenviron-y-cmdline)
- [3. *Keyrings* de sesión (`GNOME Keyring` y `KWallet`)](#3-keyrings-de-sesión-gnome-keyring-y-kwallet)
- [4. Memoria de procesos, `ptrace_scope` y caché de `sudo`](#4-memoria-de-procesos-ptrace_scope-y-caché-de-sudo)
- [5. Captura en flujos `PAM` y credenciales de servicios](#5-captura-en-flujos-pam-y-credenciales-de-servicios)
- [6. Detección (`auditd` / `eBPF`), *hardening* y matriz de riesgo](#6-detección-auditd--ebpf-hardening-y-matriz-de-riesgo)
  - [Reglas `auditd` recomendadas](#reglas-auditd-recomendadas)
  - [Ejemplo rápido con `eBPF` (`bpftrace`)](#ejemplo-rápido-con-ebpf-bpftrace)
  - [Matriz rápida de riesgo y *hardening*](#matriz-rápida-de-riesgo-y-hardening)
- [Cierre](#cierre)

<br>

---

<div id="ssh-agent"></div>

## 1. Abuso de `SSH Agent Forwarding` (`SSH_AUTH_SOCK`)

Cuando un administrador se conecta a un servidor intermedio usando **`ssh -A`** (o tiene `ForwardAgent yes` en su `~/.ssh/config`), el servidor crea un **socket Unix** temporal (habitualmente en `/tmp/ssh-XXXXXXXX/agent.<pid>`) y exporta su ruta en la variable `SSH_AUTH_SOCK`.

Aunque el socket suele tener permisos restringidos al propio usuario (`0600`), **un usuario `root` —o cualquier proceso que corra con el mismo UID— puede apuntar su variable `SSH_AUTH_SOCK` a ese socket** para autenticarse contra otros servidores internos sin conocer ni extraer nunca la llave privada del administrador.

### Verificación en un host comprometido

```bash
# Buscar sockets de SSH agent activos en /tmp
❯ find /tmp -maxdepth 2 -type s -name 'agent.*' 2>/dev/null

# Confirmar permisos y propietario del socket
❯ ls -la /tmp/ssh-*/agent.* 2>/dev/null

# En entorno de laboratorio (como root o el mismo usuario):
❯ SSH_AUTH_SOCK=/tmp/ssh-XXXX/agent.12345 ssh-add -l
```

* Si `ssh-add -l` devuelve una o más identidades cargadas, esa sesión puede reutilizar el agente para autenticarse en destinos donde esa llave pública esté autorizada. Esto no revela la llave privada ni garantiza que el destino aceptará la identidad.

<br>

---

<div id="proc-environ"></div>

## 2. Credenciales expuestas en procesos (`/proc/<pid>/environ` y `cmdline`)

Como parte de la revisión de bajo ruido descrita en <a href="{{ _026_enum_ofensiva.url }}">Enumeración Ofensiva en Linux</a>, inspeccionar los archivos virtuales de `/proc` puede revelar *tokens*, claves de API o contraseñas pasadas por línea de comandos o variables de entorno a procesos activos:

```bash
# Inspeccionar el entorno de procesos visibles para tu usuario (filtrando palabras clave comunes)
❯ tr '\0' '\n' < /proc/self/environ | grep -iE 'pass|token|secret|key|auth|aws|db'

# Revisar argumentos de procesos (si hidepid no está activo en /proc)
❯ ps -eo pid,user,args | grep -iE 'pass|token|secret|mysql|curl|redis' | grep -v grep
```

En hosts donde `/proc` se monta sin `hidepid=2` (o `hidepid=invisible`), un usuario local puede tener acceso a los argumentos de línea de comandos (`cmdline`) de procesos de otros usuarios, sujeto a los permisos y políticas de LSM aplicados. `/proc/<pid>/environ` puede seguir estando restringido por permisos de propietario.

<br>

---

<div id="keyrings"></div>

## 3. *Keyrings* de sesión (`GNOME Keyring` y `KWallet`)

En estaciones de trabajo Linux de desarrolladores o administradores, las credenciales de navegadores, clientes SSH, Git y tokens de nube suelen almacenarse cifradas en **`GNOME Keyring`** (vía `libsecret` / `D-Bus`) o **`KWallet`**.

Cuando el usuario ya inició sesión y desbloqueó su escritorio, el almacén puede permanecer **desbloqueado en memoria** para comodidad del usuario. Desde el contexto de ese mismo usuario (o si se hereda su `DBUS_SESSION_BUS_ADDRESS`), herramientas legítimas como `secret-tool` pueden consultar entradas sin pedir de nuevo la contraseña maestra, dependiendo de la política configurada en el llavero:

```bash
# Comprobar si existe una sesión D-Bus activa
❯ echo "$DBUS_SESSION_BUS_ADDRESS"

# En entorno de laboratorio con sesión gráfica activa:
❯ secret-tool search --all service github 2>/dev/null
```

<br>

---

<div id="memoria-ptrace"></div>

## 4. Memoria de procesos, `ptrace_scope` y caché de `sudo`

Procesos como `sshd`, navegadores, agentes de backup o clientes de base de datos manipulan credenciales en memoria RAM. En kernels modernos, el parámetro **`kernel.yama.ptrace_scope`** restringe qué procesos pueden inspeccionar o adjuntarse a la memoria de otros mediante `ptrace()`:

```bash
# Verificar el nivel de restricción de ptrace en el host
❯ cat /proc/sys/kernel/yama/ptrace_scope
```

* **`0` (clásico):** permite `ptrace` sobre procesos del mismo UID bajo las relaciones tradicionales, sujeto a otros controles.
* **`1` (restringido, común en Ubuntu/Debian):** limita el adjunto a relaciones jerárquicas permitidas y a excepciones.
* **`2` (solo admin):** restringe el adjunto a procesos con `CAP_SYS_PTRACE` o a administradores según el contexto.
* **`3` (sin adjunto):** impide adjuntar a otros procesos hasta que cambie la configuración o se reinicie el sistema.

Además, **`sudo`** mantiene un *timestamp* de autenticación en caché (habitualmente en `/run/sudo/ts/`). Cuando se habilita `timestamp_type=global` o el entorno permite reutilizar la misma TTY/PID dentro de una sesión comprometida, puede evitar que se solicite la contraseña de nuevo durante la ventana de expiración (`timestamp_timeout`). El comportamiento exacto depende de la configuración y de la versión de sudo.

<br>

---

<div id="pam-credenciales"></div>

## 5. Captura en flujos `PAM` y credenciales de servicios

Como detallamos en <a href="{{ _047_persistencia_sigilosa_linux.url }}">Persistencia Sigilosa en Linux</a>, cualquier alteración privilegiada sobre la pila de autenticación (`PAM`) —por ejemplo, mediante `pam_exec.so` con `expose_authtok` o un módulo `.so` malicioso— representa un riesgo crítico porque puede exponer datos de autenticación al programa externo en el momento de la autenticación.

En una auditoría defensiva, el foco debe estar en confirmar que:
1. No existan módulos desconocidos ni referencias inesperadas a `pam_exec.so` o `expose_authtok` en `/etc/pam.d/`.
2. Los paquetes `pam` mantengan su integridad verificable (`dpkg -V` / `rpm -Va`).

<br>

---

<div id="deteccion-matriz"></div>

## 6. Detección (`auditd` / `eBPF`), *hardening* y matriz de riesgo

Tal como planteamos en <a href="{{ _031_evasion_deteccion_opsec.url }}">Evasión de Detección y OpSec en Linux</a>, vigilar las operaciones de inspección de memoria (`ptrace`) y cambios en la configuración de autenticación o *mounts* de `/proc` puede generar telemetría de alto valor cuando se cruza con una línea base del host:

### Reglas `auditd` recomendadas

```bash
# Vigilar llamadas a ptrace (inspección de memoria entre procesos)
-a always,exit -F arch=b64 -S ptrace -k process_memory_inspect

# Vigilar cambios en configuración SSH y sudoers
-w /etc/ssh/sshd_config -p wa -k sshd_config_change
-w /etc/sudoers -p wa -k sudoers_change
-w /etc/sudoers.d/ -p wa -k sudoers_change
```

### Ejemplo rápido con `eBPF` (`bpftrace`)

Para observar en tiempo real qué procesos invocan `ptrace` sobre otros PIDs en el host:

```bash
❯ sudo bpftrace -e 'tracepoint:syscalls:sys_enter_ptrace { printf("PID %d (%s) ejecutó ptrace sobre PID %d (req=%d)\n", pid, comm, args->pid, args->request); }'
```

### Matriz rápida de riesgo y *hardening*

| Superficie | Riesgo principal | *Hardening* recomendado |
| :--- | :--- | :--- |
| **`SSH Agent Forwarding`** | Reutilización del socket `SSH_AUTH_SOCK` por `root` o el mismo UID | Configurar `AllowAgentForwarding no` en el servidor y usar `ProxyJump` (`-J`) en el cliente. |
| **`/proc/<pid>/cmdline` y `environ`** | Exposición de secretos en argumentos o variables | Montar `/proc` con `hidepid=invisible` (`hidepid=2`) y pasar secretos por archivo/vault, no por CLI. |
| **`Keyrings` de sesión** | Consulta de secretos mientras el llavero está desbloqueado | Bloquear sesión al ausentarse, usar `secret` timeouts y separar credenciales críticas. |
| **Memoria y `ptrace`** | Volcado de credenciales desde procesos vivos | Mantener `kernel.yama.ptrace_scope >= 1`; evaluar `2` en servidores endurecidos según los requisitos operativos. |
| **Caché de `sudo`** | Reutilización de sesión privilegiada | Usar `Defaults timestamp_type=tty` y un `timestamp_timeout` bajo. |

## Cierre

Gestionar credenciales en Linux va mucho más allá de proteger `/etc/shadow` y las llaves privadas en disco: el verdadero salto en seguridad llega cuando se desactiva `Agent Forwarding` en favor de **`ProxyJump`**, se evita pasar secretos por línea de comandos y se endurecen `/proc`, `ptrace_scope` y la caché de `sudo`.
