---
title: "Evasión de Detección y OpSec en Linux (auditd, EDR y Logs)"
categories: [Ciberseguridad, Red Team]
tags: Linux OpSec Evasión Defensa
date: 2026-12-21 21:00
show_words: 61
published: true
page_id: 37
---

{% assign _007_shell = site.posts | where: "page_id", 7 | first %}
{% assign _028_ads = site.posts | where: "page_id", 28 | first %}
{% assign _032_enum_ofensiva = site.posts | where: "page_id", 32 | first %}
{% assign _033_estabilizacion_shell = site.posts | where: "page_id", 33 | first %}
{% assign _034_escalada_privilegios = site.posts | where: "page_id", 34 | first %}
{% assign _035_persistencia_linux = site.posts | where: "page_id", 35 | first %}
{% assign _036_pivoting = site.posts | where: "page_id", 36 | first %}

## Por qué la OpSec real no es "apagar las alarmas"

A lo largo de esta serie —desde la <a href="{{ _032_enum_ofensiva.url }}">enumeración de bajo ruido</a>, la <a href="{{ _033_estabilizacion_shell.url }}">estabilización de shells</a> y la <a href="{{ _034_escalada_privilegios.url }}">escalada de privilegios</a> hasta la <a href="{{ _035_persistencia_linux.url }}">persistencia</a> y el <a href="{{ _036_pivoting.url }}">movimiento lateral</a>— repetimos una misma idea: **la verdadera OpSec consiste en integrarte en el comportamiento normal del sistema**, no en pelear contra las herramientas defensivas.

Un error típico es pensar que la evasión en Linux significa detener `auditd`, borrar `/var/log/` o matar agentes EDR. En la práctica, esas acciones generan **las alertas de mayor severidad en un SOC**. Un operador de Red Team maduro primero entiende **qué está observando el defensor** y luego adapta su forma de ejecutar comandos para minimizar anomalías.

## Qué telemetría recopila un defensor en Linux

Antes de decidir cómo ejecutar una acción, conviene conocer las tres fuentes principales de visibilidad en servidores Linux modernos:

* **`auditd` (Linux Audit Framework):** intercepta llamadas al sistema (*syscalls*) directamente en el kernel, registrando ejecuciones (`execve`), cambios de permisos (`chmod`, `chown`), escrituras en archivos críticos y el **AUID** (*Audit UID*), que conserva tu identidad original incluso después de hacer `su` o `sudo`.

* **Registros del sistema (`journald` / `rsyslog`):** concentran eventos de autenticación (`auth.log` / `secure`), servicios web, tareas `cron` y mensajes del kernel.

* **EDRs y sensores eBPF:** herramientas modernas usan **eBPF** para observar creación de procesos, conexiones de red, cargas de bibliotecas compartidas y lecturas de memoria con mínimo impacto de rendimiento y sin depender del historial de la <a href="{{ _007_shell.url }}">Shell</a>.

## 1. Reconocer qué defensas están activas (sin tocarlas)

No necesitas modificar nada para saber a qué te enfrentas. Puedes comprobar qué servicios de monitoreo corren o qué reglas están visibles desde el propio espacio de usuario:

```bash
# Comando: buscar procesos de auditoría o agentes de seguridad comunes
$ ps -eo user,pid,cmd | grep -iE 'auditd|falco|osquery|wazuh|crowdstrike|sentinel|edr' | grep -v grep

# Comando: verificar si tienes lectura sobre reglas de auditd (normalmente requiere root)
$ auditctl -l 2>/dev/null
```

**Análisis:** Si ves `auditd`, `wazuh-agent` o sensores basados en eBPF (`falco`), asume que **cada binario que ejecutas desde disco** (`execve`) y cada conexión saliente inusual está siendo registrada y correlacionada fuera del host en un SIEM.

## 2. Disciplina de ejecución: reducir llamadas `execve` innecesarias

Los EDRs y `auditd` suelen disparar reglas basadas en **cadenas de procesos** (*parent-child anomalies*) y en el uso repetitivo de binarios externos. Aplicar **builtins de Bash** reduce drásticamente el volumen de eventos `execve`:

* **Listar archivos sin llamar a `ls`:** usa `echo *` o `printf "%s\n" /opt/*`.

* **Leer archivos pequeños sin llamar a `cat`:** usa `while read -r line; do printf '%s\n' "$line"; done < /etc/hosts`.

* **Leer procesos sin llamar a `ps`:** recorre `/proc/[0-9]*/cmdline` usando solo redirecciones y expansiones de Bash (tal como vimos en la <a href="{{ _032_enum_ofensiva.url }}">entrada #32</a>).

* **Comprobar un puerto sin `nmap` ni `nc`:** usa `/dev/tcp/<IP>/<PUERTO>` con `timeout`.

**Nota sobre archivos sensibles:** incluso usando *builtins* de Bash (sin invocar `cat`), la lectura de archivos monitoreados como `/etc/shadow` o rutas de configuración críticas puede disparar una alerta de `auditd` si existe una regla *watch* (`-w`) sobre esa ruta. Valida siempre el impacto real en un entorno de pruebas antes de dar por buena una técnica.

## 3. Ejecución en memoria y cuidado con `/tmp`

Muchos controles de integridad y EDRs vigilan especialmente la creación y ejecución de archivos en **`/tmp`**, **`/var/tmp`** y **`/dev/shm`**.

* **Evitar dejar scripts en disco:** cuando necesites ejecutar una prueba rápida en Python o Perl, usa `python3 -c '...'` o pásalo por `stdin` en lugar de escribir un `.py` en `/tmp`.

* **Cuidado con *fileless execution* (`memfd_create`):** aunque en Linux existen técnicas para cargar binarios ELF directamente en memoria mediante `memfd_create`, los EDRs modernos con eBPF ya monitorizan esta *syscall*. Úsala solo si entiendes exactamente qué telemetría genera y si aporta un beneficio real frente a usar herramientas nativas del sistema.

* **Limpieza inmediata de artefactos:** si durante una evaluación autorizada tuviste que subir una herramienta temporal (como `chisel`), bórrala apenas termines la fase y verifica que no quede ningún proceso huérfano corriendo.

## 4. Control del historial de shell (OpSec preventiva)

Como ya establecimos en la serie, **nunca borres `~/.bash_history` con `rm` ni truncues logs en caliente**. Si en tu entorno de laboratorio necesitas evitar que una sesión interactiva vuelque comandos al archivo de historial, contrólalo al abrir la sesión:

```bash
# Comando: desactivar el archivo de historial solo para la sesión actual
$ unset HISTFILE
$ export HISTSIZE=0
$ export HISTFILESIZE=0

# Comando: en Bash con HISTCONTROL=ignorespace o ignoreboth, un espacio inicial omite la línea del historial
$  id
```

**Nota crítica:** esto **solo** afecta a `~/.bash_history`. No oculta tus comandos ante `auditd`, `journald`, los logs de la aplicación ni un EDR.

## 5. Evasión de firmas y coherencia de nombres

Si en una prueba autorizada necesitas mantener un script de apoyo o un túnel ligero:

* **Evita nombres obvios:** un proceso llamado `./nmap`, `./chisel`, `./linpeas.sh` o `./reverse.sh` dispara alertas por nombre de binario en cuestión de segundos.

* **Respeta rutas y horarios:** lanzar transferencias masivas de datos a las 03:00 AM desde una cuenta de servicio que solo responde tráfico web es una anomalía estadística inmediata para cualquier SIEM.

* **Controla el tráfico de red (*jitter* y volumen):** en lugar de exfiltrar cientos de megabytes de golpe, acota la recolección únicamente a la evidencia mínima necesaria para demostrar el impacto en tu reporte.

## Resumen rápido: Qué delata vs. Qué funciona

| Acción | Por qué te delata (Alto ruido) | Enfoque OpSec recomendado |
| :--- | :--- | :--- |
| **Borrar `/var/log/` o `~/.bash_history`** | Alerta crítica inmediata en SIEM y pérdida de contexto | `unset HISTFILE` al iniciar sesión; no tocar logs |
| **Detener `auditd` o un agente EDR** | Genera alerta de *tampering* de alta severidad | Operar con *Living off the Land* asumiendo visibilidad |
| **Subir scripts automáticos a `/tmp`** | Alerta de escritura/ejecución en rutas temporales | Consultas puntuales en memoria o *builtins* de Bash |
| **Cadenas de procesos raras (`nginx` -> `nc`)** | Firma clásica de post-explotación en EDR | Minimizar shells redundantes y reutilizar canales legítimos |

## Huella y mirada defensiva

Para un equipo de **Blue Team**, defenderse contra un operador que aplica buena OpSec exige ir más allá de las firmas estáticas:

* **Priorizar telemetría de kernel (`auditd` / eBPF):** no depender jamás del historial de Bash del usuario, sino centralizar logs en un servidor remoto inmutable al que el host comprometido no tenga acceso de borrado.

* **Correlacionar el `auid` y el árbol de procesos:** aunque alguien escale a `root` o renombre un binario, el identificador de sesión original (`auid`) y la secuencia de procesos padre-hijo revelan el origen real de la acción.

* **Cazar anomalías de comportamiento:** vigilar conexiones salientes inesperadas desde cuentas de servicio, uso de `memfd_create`, ejecución de binarios desde `/tmp` o `/dev/shm`, y cambios en archivos críticos —igual que en Windows se auditan metadatos ocultos como <a href="{{ _028_ads.url }}">Flujos de Datos Alternativos (ADS)</a>.

## Cierre del bloque de Red Team en Linux

Con esta entrada cerramos un bloque completo de especialización en **Linux para Red Team**:

1. **#32 \| <a href="{{ _032_enum_ofensiva.url }}">Enumeración ofensiva y reconocimiento de bajo ruido.</a>**

2. **#33 \| <a href="{{ _033_estabilizacion_shell.url }}">Estabilización de shells y control de sesión.</a>**

3. **#34 \| <a href="{{ _034_escalada_privilegios.url }}">Escalada de privilegios con enfoque Red Team.</a>**

4. **#35 \| <a href="{{ _035_persistencia_linux.url }}">Persistencia en Linux con enfoque Red Team.</a>**

5. **#36 \| <a href="{{ _036_pivoting.url }}">Movimiento lateral y pivoting en redes Linux.</a>**

6. **#37 \| Evasión de detección y OpSec (`auditd`, EDR y logs).**

Cada técnica ofensiva tiene su contraparte defensiva: entender ambas es lo que convierte una práctica de laboratorio en un criterio profesional de ciberseguridad.
