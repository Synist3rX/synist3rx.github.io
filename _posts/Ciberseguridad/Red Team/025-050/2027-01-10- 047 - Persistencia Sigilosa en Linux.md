---
title: "Persistencia Sigilosa en Linux: Más Allá de rc.local y Crontab"
categories: [Ciberseguridad, Red Team]
tags: [Linux, Red Team, Persistencia, PAM, udev, Systemd, OpSec]
date: 2027-01-10
published: true
page_id: 47
---

{% assign _029_persistencia_linux = site.posts | where: "page_id", 29 | first %}
{% assign _031_evasion_deteccion_opsec = site.posts | where: "page_id", 31 | first %}
{% assign _043_abuso_cron_systemd_timers = site.posts | where: "page_id", 43 | first %}
{% assign _044_hijacking_ejecucion_ld_preload_rpath = site.posts | where: "page_id", 44 | first %}

En <a href="{{ _029_persistencia_linux.url }}" target="_blank" rel="noopener noreferrer">Persistencia en Linux con Enfoque Red Team</a> revisamos las bases clásicas (`crontab`, `rc.local`, llaves SSH) y en <a href="{{ _043_abuso_cron_systemd_timers.url }}" target="_blank" rel="noopener noreferrer">Abuso de cron y systemd Timers</a> vimos cómo las tareas programadas pueden convertirse en vectores de escalada. Sin embargo, en auditorías sobre entornos monitoreados, **los mecanismos clásicos suelen ser los primeros que revisa un analista** al buscar cambios de persistencia.

Este manual de campo revisa rutas de **persistencia menos visibles** que operan en capas distintas del sistema operativo: **reglas `udev`**, **módulos y *hooks* de `PAM`**, **generadores de `systemd`** y ***hooks* de `MOTD` / `profile.d` / Git**. Detalla cómo funcionan por dentro, qué huella pueden dejar en `auditd` / `eBPF` / `journald` y cómo cazarlas o endurecer el host.

> **Aviso de laboratorio:** Todas las pruebas y comandos de este artículo deben ejecutarse únicamente en entornos propios, laboratorios controlados o sistemas con autorización explícita por escrito.

### 📋 Ficha Técnica

| Atributo | Detalle |
| :--- | :--- |
| **Entorno** | GNU/Linux moderno (`systemd`, `udev`, `PAM`) |
| **Herramientas** | `udevadm`, `systemd-analyze`, `pam_exec.so`, `dpkg`/`rpm`, `auditd`, `eBPF` (`bpftrace`), `journalctl` |
| **Enfoque** | Persistencia en espacio de sistema disparada por eventos, verificación de integridad contra paquetes, detección y *hardening* |
| **Relación** | Extiende Persistencia (`#029`), OpSec (`#031`), `cron`/`systemd` (`#043`) y `LD_PRELOAD` (`#044`) |

## Índice

* [1. Por qué fallan los mecanismos clásicos en entornos monitoreados](#por-que-fallan)
* [2. Reglas `udev`: ejecución disparada por eventos del kernel](#reglas-udev)
* [3. *Hooks* de `PAM` con `pam_exec.so`: persistencia ligada a la autenticación](#hooks-pam)
* [4. Generadores de `systemd`: unidades que no existen hasta el arranque](#systemd-generators)
* [5. *Hooks* de `MOTD`, `/etc/profile.d/` y `git` global](#motd-profile)
* [6. Caza de persistencia (*threat hunting*), `auditd` / `eBPF` y matriz de riesgo](#deteccion-matriz)

<br>

---

<div id="por-que-fallan"></div>

## 1. Por qué fallan los mecanismos clásicos en entornos monitoreados

Cualquier *playbook* estándar de Blue Team vigila de forma inmediata `/etc/crontab`, `/var/spool/cron/`, `~/.ssh/authorized_keys` y `/etc/systemd/system/*.service`. Una persistencia menos visible puede apoyarse en tres características:

1. **No ejecutarse en bucle cada minuto** (evitando patrones temporales obvios en logs y telemetría de procesos).
2. **Apoyarse en subsistemas legítimos** que rara vez se auditan manualmente tras el despliegue.
3. **Dispararse por evento** (un inicio de sesión, un arranque del sistema o un cambio de estado en un dispositivo).

<br>

---

<div id="reglas-udev"></div>

## 2. Reglas `udev`: ejecución disparada por eventos del kernel

**`udev`** gestiona los dispositivos en `/dev/` y permite asociar acciones a eventos del kernel (conexión de red, montaje de disco, cambio de estado de una interfaz o carga de un módulo). El proceso que ejecuta esas acciones suele recibir los privilegios y el contexto definidos por la configuración de `udev`.

Las reglas personalizadas residen en `/etc/udev/rules.d/` (y las del sistema en `/lib/udev/rules.d/`). Una regla mínima que se dispara cuando el subsistema `net` realiza una acción `add` puede llamar a un programa local:

```bash
# Ejemplo en laboratorio: /etc/udev/rules.d/99-local-net.rules
ACTION=="add", SUBSYSTEM=="net", RUN+="/usr/local/libexec/net-check.sh"
```

### El límite de `RUN+=` y cómo se desacopla con `SYSTEMD_WANTS`

`udev` ejecuta los comandos de `RUN+=` dentro de un entorno restringido y no está diseñado para procesos largos o interactivos. En la práctica, en lugar de lanzar una conexión directa desde `RUN+=`, una regla puede solicitar la activación de una unidad `systemd` desacoplada:

```bash
# Disparar un servicio systemd completo cuando se levanta un dispositivo
ACTION=="add", SUBSYSTEM=="net", TAG+="systemd", ENV{SYSTEMD_WANTS}="mi-servicio.service"
```

### Gestión y auditoría rápida

```bash
# Recargar reglas sin reiniciar el host
❯ sudo udevadm control --reload-rules

# Observar eventos en tiempo real o simular una regla (solo lectura/diagnóstico)
❯ udevadm monitor --environment --udev
❯ udevadm test /sys/class/net/lo 2>&1 | grep -E 'RUN|SYSTEMD_WANTS'

# Buscar reglas con RUN+= o SYSTEMD_WANTS en rutas personalizadas
❯ grep -rnE '(RUN\+=|SYSTEMD_WANTS)' /etc/udev/rules.d/ 2>/dev/null
```

<br>

---

<div id="hooks-pam"></div>

## 3. *Hooks* de `PAM` con `pam_exec.so`: persistencia ligada a la autenticación

**PAM (Pluggable Authentication Modules)** gobierna cómo se autentican los usuarios en `sshd`, `sudo`, `su` y `login`. El módulo legítimo **`pam_exec.so`** permite invocar un *script* externo en cada intento de autenticación, recibiendo metadatos en variables de entorno (`PAM_USER`, `PAM_RHOST`, `PAM_SERVICE`, `PAM_TYPE`) y —si se habilita `expose_authtok`— la contraseña por la entrada estándar (`stdin`).

```bash
# Ejemplo conceptual en /etc/pam.d/common-auth (solo laboratorio autorizado)
auth optional pam_exec.so quiet expose_authtok /usr/local/libexec/auth-audit.sh
```

* **`optional`** permite que el resultado del módulo no sea necesario para completar la autenticación. Esto puede ocultar fallos, pero no garantiza que el usuario pueda iniciar sesión si otras políticas o módulos fallan.
* **`quiet`** evita volcar mensajes de error a la terminal del usuario.

> **Nota defensiva:** Un módulo PAM mal escrito o un *script* con permisos débiles puede bloquear el acceso SSH a todo el servidor. En auditorías reales solo se revisa su configuración y permisos, nunca se altera sin ventana de mantenimiento y consola de respaldo.

### Cómo verificar la integridad de PAM en un host real

```bash
# Buscar cualquier uso inusual de pam_exec.so o expose_authtok
❯ grep -rnE 'pam_exec\.so|expose_authtok' /etc/pam.d/ 2>/dev/null

# Verificar que ningún módulo .so en /lib/.../security/ haya sido alterado
# En Debian/Ubuntu:
❯ dpkg -V libpam-modules libpam-runtime 2>/dev/null
# En RHEL/CentOS/Fedora:
❯ rpm -Va pam 2>/dev/null
```

<br>

---

<div id="systemd-generators"></div>

## 4. Generadores de `systemd`: unidades que no existen hasta el arranque

Los **generadores de `systemd`** son ejecutables ubicados en `/etc/systemd/system-generators/` (o `/run/systemd/system-generators/`). Durante el arranque y ciertos eventos de recarga, `systemd` puede ejecutar esos binarios para **generar dinámicamente unidades** dentro de `/run/systemd/generator/`.

Por qué pueden pasar desapercibidos:
* No siempre hay un archivo estático evidente en `/etc/systemd/system/`.
* Los analistas que solo listan unidades con `ls /etc/systemd/system/` no ven necesariamente el binario generador ni todas las unidades producidas.

### Cómo auditar generadores y sus unidades en memoria

```bash
# Listar generadores activos y verificar sus rutas y fechas de modificación
❯ ls -la /etc/systemd/system-generators/ /usr/local/lib/systemd/system-generators/ /run/systemd/system-generators/ 2>/dev/null

# Inspeccionar las unidades generadas dinámicamente en memoria
❯ ls -la /run/systemd/generator/ /run/systemd/generator.early/ /run/systemd/generator.late/ 2>/dev/null

# Validar si un generador o unidad tiene errores de sintaxis o rutas sospechosas
❯ systemd-analyze verify /run/systemd/generator/*.service 2>/dev/null
```

<br>

---

<div id="motd-profile"></div>

## 5. *Hooks* de `MOTD`, `/etc/profile.d/` y `git` global

Cuando no se requiere ejecución como `root` en el arranque, sino **mantener comportamiento durante el inicio de sesión**, existen rutas que pueden pasar desapercibidas si no se revisan:

* **`/etc/update-motd.d/`** (Debian/Ubuntu): scripts usados por componentes de MOTD para construir el *Message of the Day*. La ejecución y el usuario dependen de la configuración y del servicio que invoque el flujo.
* **`/etc/profile.d/*.sh`:** scripts que se ejecutan en cada *login shell* interactiva.
* **Configuración global de Git (`/etc/gitconfig` o `~/.gitconfig`):** directivas como `core.hooksPath`, `core.pager`, `core.sshCommand` o alias que ejecutan comandos al operar en repositorios.

### Caza rápida de archivos huérfanos (no pertenecen a ningún paquete)

En auditorías reales, la forma más rápida de detectar *scripts* plantados en `/etc/update-motd.d/` o `/etc/profile.d/` es comprobar si el gestor de paquetes los reconoce:

```bash
# En Debian/Ubuntu: listar archivos en update-motd.d y profile.d sin paquete dueño
❯ for f in /etc/update-motd.d/* /etc/profile.d/*.sh; do
    dpkg -S "$f" >/dev/null 2>&1 || echo "[HUÉRFANO] $f"
  done

# En RHEL/Fedora:
❯ for f in /etc/profile.d/*.sh; do
    rpm -qf "$f" >/dev/null 2>&1 || echo "[HUÉRFANO] $f"
  done
```

<br>

---

<div id="deteccion-matriz"></div>

## 6. Caza de persistencia (*threat hunting*), `auditd` / `eBPF` y matriz de riesgo

Tal como planteamos en <a href="{{ _031_evasion_deteccion_opsec.url }}" target="_blank" rel="noopener noreferrer">Evasión de Detección y OpSec en Linux</a>, estas rutas suelen cambiar con menos frecuencia que las tareas generales del usuario. Vigilarlas puede mejorar la detección, pero la fidelidad depende de una línea base y de excluir cambios legítimos de paquetes:

### Reglas `auditd` recomendadas

```bash
# Reglas auditd para detectar persistencia sigilosa en tiempo real
-w /etc/udev/rules.d/ -p wa -k udev_persistence
-w /lib/udev/rules.d/ -p wa -k udev_persistence
-w /etc/pam.d/ -p wa -k pam_persistence
-w /lib/x86_64-linux-gnu/security/ -p wa -k pam_module_tamper
-w /etc/systemd/system-generators/ -p wa -k systemd_generator_persistence
-w /etc/update-motd.d/ -p wa -k motd_persistence
-w /etc/profile.d/ -p wa -k profile_persistence
```

### Ejemplo rápido con `eBPF` (`bpftrace`)

Si quieres observar en vivo cualquier intento de abrir para escritura un archivo dentro de `/etc/pam.d/` o `/etc/udev/rules.d/` directamente desde el kernel:

```bash
❯ sudo bpftrace -e 'tracepoint:syscalls:sys_enter_openat /args->flags & 3/ { $p = str(args->filename); if (strcontains($p, "/etc/pam.d/") || strcontains($p, "/etc/udev/rules.d/")) { printf("PID %d (%s) abrió para escritura: %s\n", pid, comm, $p); } }'
```

### Matriz rápida de riesgo y detección

| Mecanismo | Disparador | Privilegio habitual | Señal clave en Blue Team |
| :--- | :--- | :--- | :--- |
| **Reglas `udev`** | Evento de kernel/dispositivo | `root` | Escritura en `/etc/udev/rules.d/` o uso de `RUN+=` / `SYSTEMD_WANTS`. |
| **`PAM` (`pam_exec.so`)** | Login / `sudo` / `su` | `root` | Cambio en `/etc/pam.d/`, uso de `expose_authtok` o fallo en `dpkg -V`. |
| **Generadores `systemd`** | Arranque / `daemon-reload` | `root` | Binarios nuevos en `/etc/systemd/system-generators/`. |
| **`/etc/update-motd.d/`** | Inicio de sesión SSH | `root` | Scripts huérfanos no pertenecientes a ningún paquete (`dpkg -S`). |
| **`/etc/profile.d/`** | *Login shell* interactiva | Usuario que loguea | Archivos `.sh` recientes, huérfanos o con conexiones salientes. |

## Cierre

*(Si buscas aún más profundidad en persistencia global en espacio de usuario, combina este post con <a href="{{ _044_hijacking_ejecucion_ld_preload_rpath.url }}" target="_blank" rel="noopener noreferrer">Hijacking de Ejecución en Linux (`LD_PRELOAD` y `ld.so.preload`)</a>).*
