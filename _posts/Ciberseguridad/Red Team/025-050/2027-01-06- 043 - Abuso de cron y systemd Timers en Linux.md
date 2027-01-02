---
title: "Abuso de cron y systemd Timers en Linux: Más Allá de la Persistencia Básica"
categories: [Ciberseguridad, Red Team]
tags: [Linux, Red Team, Cron, Systemd, Escalada, OpSec]
date: 2027-01-06
published: true
page_id: 43
---

{% assign _026_enum_ofensiva = site.posts | where: "page_id", 26 | first %}
{% assign _028_escalada_priv = site.posts | where: "page_id", 28 | first %}
{% assign _029_persistencia_linux = site.posts | where: "page_id", 29 | first %}
{% assign _031_evasion_deteccion_opsec = site.posts | where: "page_id", 31 | first %}

Cuando se habla de `cron` y `systemd timers` en seguridad ofensiva, la mayoría de guías los reducen a mecanismos de persistencia. Sin embargo, en auditorías reales sobre servidores Linux, **las tareas programadas legítimas que corren como `root` o como una cuenta de servicio** pueden convertirse en vectores de escalada si sus scripts, rutas, variables de entorno o permisos están mal configurados.

En este manual de campo repasamos cómo enumerar tareas sin hacer ruido (incluyendo procesos efímeros no visibles en `/etc/crontab`), explotar fallos reales (*wildcard injection*, *PATH hijacking*, scripts y directorios padre escribibles, *race conditions*), aprovechar directivas específicas de `systemd` y aplicar detección con `auditd` / `eBPF` y *hardening* verificable.

> **Aviso de laboratorio:** Todas las pruebas y comandos de este artículo deben ejecutarse únicamente en entornos propios, laboratorios controlados o sistemas con autorización explícita por escrito.

### 📋 Ficha Técnica

| Atributo | Detalle |
| :--- | :--- |
| **Entorno** | GNU/Linux (servidores con Vixie/Cronie `cron`, `anacron` y `systemd`) |
| **Herramientas** | `systemctl`, `systemd-analyze`, `find`, `ls`, `stat`, `pspy` (opcional en laboratorio), `auditd` |
| **Enfoque** | Enumeración de automatizaciones, *wildcard injection* (`tar`/`rsync`/`chown`), *PATH hijacking*, *systemd* `.service`/`.timer` y *drop-ins*, *TOCTOU*, detección y *hardening* |
| **Relación** | Complementa Enumeración Ofensiva (`#026`), Escalada (`#028`), Persistencia (`#029`) y OpSec (`#031`) |

## Índice

* [1. Enumeración de bajo ruido (`cron`, `anacron` y `systemd timers`)](#enumeracion-tareas)
* [2. Vectores reales de abuso en `cron`](#vectores-cron)
* [3. Diferencias y superficie extra en `systemd timers` / `.service`](#vectores-systemd)
* [4. *Race conditions* y archivos temporales en tareas programadas](#race-conditions)
* [5. Detección con `auditd` / `eBPF` y *hardening* verificable](#deteccion-hardening)
* [6. Matriz rápida de diagnóstico](#matriz-diagnostico)

<br>

---

<div id="enumeracion-tareas"></div>

## 1. Enumeración de bajo ruido (`cron`, `anacron` y `systemd timers`)

Como extensión directa de <a href="{{ _026_enum_ofensiva.url }}">Enumeración Ofensiva y Reconocimiento de Bajo Ruido en Linux</a>, antes de tocar nada conviene mapear las tres capas habituales de automatización:

```bash
# 1. Revisar crontab global, directorios estándar y anacron
❯ cat /etc/crontab /etc/anacrontab 2>/dev/null
❯ ls -la /etc/cron.* /var/spool/cron/crontabs 2>/dev/null

# 2. Listar TODOS los timers de systemd (incluyendo inactivos, de sistema y de usuario)
❯ systemctl list-timers --all --no-pager
❯ systemctl --user list-timers --all --no-pager 2>/dev/null

# 3. Localizar unidades .service/.timer personalizadas
❯ find /etc/systemd/system /usr/local/lib/systemd -type f \( -name "*.service" -o -name "*.timer" \) 2>/dev/null
❯ find /etc/cron* /etc/systemd/system /etc/anacrontab -writable 2>/dev/null
```

### ¿Qué pasa con los *cronjobs* de `root` que no puedes leer?

`/var/spool/cron/crontabs/root` suele tener permisos `600` (`root:crontab`). Sin privilegios, no puedes leer ese archivo, pero **sí puedes observar la ejecución real de procesos** mediante lectura rápida de `/proc` (por ejemplo, con **`pspy`** en un laboratorio autorizado o un bucle ligero) para descubrir qué *scripts* se ejecutan cada minuto.

> **Tip operativo:** No te quedes solo en los archivos `.timer`. Una tarea que corre cada 5 minutos suele ejecutarse a través de un `.service` cuyo `ExecStart=` llama a un *script* en `/opt/`, `/usr/local/bin/` o `/srv/`. **Revisa siempre los permisos del *script* y de todos sus directorios padre.**

<br>

---

<div id="vectores-cron"></div>

## 2. Vectores reales de abuso en `cron`

En línea con <a href="{{ _028_escalada_priv.url }}">Escalada de Privilegios en Linux con Enfoque Red Team</a>, los tres fallos más comunes en *cronjobs* legítimos son:

### A. Scripts o directorios padre escribibles

Si un *cronjob* ejecuta `/opt/scripts/backup.sh` como `root`, incluso si `backup.sh` tiene permisos `755` y es propiedad de `root`, **si el directorio `/opt/scripts` es escribible por tu usuario** (y no tiene el *sticky bit*), puedes renombrar `backup.sh` y colocar tu propio archivo con el mismo nombre:

```bash
# Comprobar permisos de toda la ruta padre en un solo comando
❯ namei -l /opt/scripts/backup.sh
```

### B. *PATH hijacking*

Cuando un `/etc/crontab` define un `PATH` que incluye un directorio donde tienes escritura **antes** de `/usr/bin`, o un *script* invoca comandos sin ruta absoluta (`tar`, `rsync`, `curl`, `python3`), basta con crear un ejecutable malicioso con ese nombre en el primer directorio escribible del `PATH`:

```bash
# Ejemplo: si el crontab tiene PATH=/usr/local/bin:/usr/bin:/bin y /usr/local/bin es escribible
❯ printf '#!/bin/sh\ncp /bin/bash /tmp/rootbash && chmod +s /tmp/rootbash\n' > /usr/local/bin/tar
❯ chmod +x /usr/local/bin/tar
```

### C. *Wildcard injection* (`tar`, `rsync`, `chown`)

A nivel interno, el *globbing* (`*`) lo expande la shell **antes** de llamar a `execve()`. Si un *script* privileged ejecuta `cd /var/www/uploads && tar -czf /backup/uploads.tar.gz *` en un directorio donde puedes crear archivos, cualquier nombre de archivo que empiece por `--` será interpretado por el binario como un **flag en `argv[]`**:

```bash
# En el directorio controlado por el cronjob (ejemplo con tar):
❯ printf '#!/bin/sh\ncp /bin/sh /tmp/sh_root && chmod +s /tmp/sh_root\n' > /var/www/uploads/payload.sh
❯ chmod +x /var/www/uploads/payload.sh
❯ touch -- "--checkpoint=1"
❯ touch -- "--checkpoint-action=exec=sh payload.sh"
```

* **Con `rsync`:** un archivo llamado `-e sh payload.sh` (o `--rsh=sh payload.sh`) puede forzar la ejecución del *script*.
* **Con `chown` / `chmod`:** un archivo `--reference=<archivo_controlado>` puede alterar la propiedad o permisos del destino que el *cronjob* está recorriendo.

<br>

---

<div id="vectores-systemd"></div>

## 3. Diferencias y superficie extra en `systemd timers` / `.service`

A diferencia de `cron` (que hereda un entorno mínimo), las unidades `systemd` exponen directivas que amplían o reducen drásticamente la superficie de ataque:

```bash
# Inspeccionar la configuración completa (incluyendo drop-ins en .d/)
❯ systemctl cat mantenimiento.service mantenimiento.timer

# Evaluar el nivel de endurecimiento de la unidad (0.0 = muy seguro, 10.0 = expuesto)
❯ systemd-analyze security mantenimiento.service | tail -n 10
```

Qué buscar dentro de un `.service` que corre como `root`:

* **`ExecStartPre=` / `ExecStart=` / `ExecStopPost=`:** cualquier *script* secundario o auxiliar que apunte a una ruta escribible.
* **`Environment=` / `EnvironmentFile=`:** si el archivo de entorno es escribible por un usuario normal, puedes inyectar `LD_PRELOAD`, `LD_LIBRARY_PATH` o `PYTHONPATH` dependiendo del binario que se ejecute.
* **`WorkingDirectory=`:** relevante si el servicio ejecuta rutas relativas (`./cleanup.sh`).
* **`PrivateTmp=no` (o ausente):** permite que el servicio comparta `/tmp` con el resto de usuarios del sistema.

Si tienes permisos para modificar el propio archivo `.service` (o un *drop-in* en `/etc/systemd/system/<unidad>.service.d/override.conf`), puedes alterar qué comando ejecuta la unidad y bajo qué identidad. La modificación debe pasar por `systemctl daemon-reload` y el siguiente disparo o reinicio aplicable (muy similar al uso descrito en <a href="{{ _029_persistencia_linux.url }}">Persistencia en Linux con Enfoque Red Team</a>).

<br>

---

<div id="race-conditions"></div>

## 4. *Race conditions* y archivos temporales en tareas programadas

Un fallo sutil ocurre cuando un *script* privilegiado crea un archivo temporal con nombre predecible en `/tmp` (por ejemplo, `/tmp/backup_tmp.sh` o `/tmp/report.log`) sin usar `mktemp` ni `PrivateTmp=yes`:

* Si el archivo se crea, se llena y luego se ejecuta o se le aplica `chmod`/`chown`, un usuario local puede usar **enlaces simbólicos (*symlink attacks*)** o sobrescribirlo en la ventana de tiempo entre comprobación y uso (*TOCTOU*), siempre que `fs.protected_symlinks` no lo bloquee.

<br>

---

<div id="deteccion-hardening"></div>

## 5. Detección con `auditd` / `eBPF` y *hardening* verificable

Tal como destacamos en <a href="{{ _031_evasion_deteccion_opsec.url }}">Evasión de Detección y OpSec en Linux</a>, vigilar las rutas de automatización puede producir alertas de alta fidelidad, siempre que se establezca una línea base de cambios y ejecuciones legítimos:

### Reglas `auditd`

```bash
# Vigilar cambios en crontabs, anacron y directorios de cron
-w /etc/crontab -p wa -k cron_modification
-w /etc/cron.d/ -p wa -k cron_modification
-w /var/spool/cron/crontabs/ -p wa -k cron_modification
-w /etc/anacrontab -p wa -k cron_modification

# Vigilar creación o edición de unidades systemd personalizadas y drop-ins
-w /etc/systemd/system/ -p wa -k systemd_unit_modification
```

### Prácticas de *hardening*

1. **Rutas absolutas siempre:** tanto para el *script* como para cada binario invocado dentro del *script*, evitando confiar en `PATH`.
2. **Fin de los comodines sin `--`:** usar `tar -czf backup.tar.gz -- ./*` o rutas explícitas para neutralizar *wildcard injection*.
3. **Permisos estrictos en toda la cadena de rutas:** validar con `namei -l` que ni el *script* (`0750` o `0700`) ni sus directorios padre sean escribibles por usuarios no privilegiados. Además, el propietario y el grupo deben corresponder al rol que ejecuta la tarea.
4. **Endurecimiento nativo en `systemd`:** aplicar `PrivateTmp=yes`, `ProtectSystem=strict`, `NoNewPrivileges=yes`, `CapabilityBoundingSet=` y `ReadWritePaths=` mínimos necesarios.

<br>

---

<div id="matriz-diagnostico"></div>

## 6. Matriz rápida de diagnóstico

| Vector | Señal en enumeración | Impacto típico | Mitigación directa |
| :--- | :--- | :--- | :--- |
| **Script o dir padre escribible** | `namei -l` o `find -writable` sobre rutas en `ExecStart=`/`crontab` | Ejecución directa como el usuario de la tarea | Permisos `0750`/`0700` propiedad de `root`. |
| ***PATH hijacking*** | `PATH` con ruta escribible antes de `/usr/bin` | Ejecución de binario falso en la siguiente corrida | Fijar `PATH=/usr/sbin:/usr/bin:/sbin:/bin` y rutas absolutas. |
| ***Wildcard injection*** | `tar *`, `rsync *`, `chown *` en dir escribible | Ejecución arbitraria vía flags como nombres de archivo | Usar `--` antes del argumento o `find -print0`. |
| **`EnvironmentFile=` escribible** | Archivo `.env` editable en unidad `systemd` | Inyección de variables (`LD_PRELOAD`, `PATH`, `PYTHONPATH`) | Restringir permisos a `0640` / `root`. |
| **Archivos temporales en `/tmp`** | Nombres predecibles sin `mktemp` | Sobrescritura / *symlink attack* (*TOCTOU*) | Usar `mktemp` y `PrivateTmp=yes` en `systemd`. |

# Cierre

Antes de buscar exploits complejos de kernel en un servidor Linux, revisar cada *cronjob* y cada `.timer`/`.service` de `systemd` (con `namei -l` y `systemd-analyze security`) suele ofrecer la vía más limpia y realista de escalada.
