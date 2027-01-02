---
title: "Evasión de Detección y OpSec en Linux (auditd, EDR y Logs)"
categories: [Ciberseguridad, Red Team]
tags: Linux OpSec Evasión Defensa
date: 2026-12-21 21:00
published: true
page_id: 31
---

{% assign _001_shell = site.posts | where: "page_id", 1 | first %}
{% assign _022_ads = site.posts | where: "page_id", 22 | first %}
{% assign _026_enum_ofensiva = site.posts | where: "page_id", 26 | first %}
{% assign _027_estabilizacion_shell = site.posts | where: "page_id", 27 | first %}
{% assign _028_escalada_privilegios = site.posts | where: "page_id", 28 | first %}
{% assign _029_persistencia_linux = site.posts | where: "page_id", 29 | first %}
{% assign _030_pivoting = site.posts | where: "page_id", 30 | first %}

> **Alcance de este post:** las técnicas aquí descritas son ejercicios de evaluación defensiva. Deben probarse únicamente en laboratorios propios o sistemas con autorización escrita. El objetivo es medir qué detecta el entorno y mejorar sus controles, no ocultar acciones en sistemas ajenos.

## Por qué la OpSec real no es "apagar las alarmas"

A lo largo de esta serie —desde la <a href="{{ _026_enum_ofensiva.url }}">enumeración de bajo ruido</a>, la <a href="{{ _027_estabilizacion_shell.url }}">estabilización de shells</a> y la <a href="{{ _028_escalada_privilegios.url }}">escalada de privilegios</a> hasta la <a href="{{ _029_persistencia_linux.url }}">persistencia</a> y el <a href="{{ _030_pivoting.url }}">movimiento lateral</a>— repetimos una misma idea: **la verdadera OpSec comienza por comprender cómo una acción se integra en el comportamiento normal del sistema**, no por pelear contra las herramientas defensivas.

Un error típico es pensar que la evasión en Linux significa detener `auditd`, borrar `/var/log/` o matar agentes EDR. En la práctica, esas acciones generan **las alertas de mayor severidad en un SOC**. Un operador de Red Team maduro primero entiende **qué está observando el defensor** y luego adapta su forma de ejecutar comandos para minimizar anomalías o diseña pruebas controladas para validar las detecciones.

## Qué telemetría recopila un defensor en Linux

Antes de decidir cómo ejecutar una acción, conviene conocer las tres fuentes principales de visibilidad en servidores Linux modernos:

* **`auditd` (Linux Audit Framework):** puede registrar llamadas al sistema (*syscalls*) seleccionadas por reglas de auditoría, incluidas ejecuciones (`execve`) y cambios en rutas críticas. El **AUID** (*Audit UID*) conserva la identidad de auditoría cuando está disponible y cuando la sesión se inició con soporte de PAM; no todas las sesiones o contenedores lo rellenan de forma útil.

* **Registros del sistema (`journald` / `rsyslog`):** concentran eventos de autenticación (`auth.log` / `secure`), servicios web, tareas `cron` y mensajes del kernel.

* **EDRs y sensores eBPF:** herramientas modernas pueden usar **eBPF** para observar creación de procesos, conexiones de red y cargas de bibliotecas compartidas. Su cobertura depende del producto, del kernel y de los programas cargados; no sustituyen todas las fuentes de registro ni dependen del historial de la <a href="{{ _001_shell.url }}">Shell</a>.

## 1. Reconocer qué defensas están activas (sin tocarlas)

No necesitas modificar nada para saber a qué te enfrentas. Puedes comprobar qué servicios de monitoreo corren o qué reglas están visibles desde el propio espacio de usuario:

```bash
# Comando: buscar procesos de auditoría o agentes de seguridad comunes
$ ps -eo user,pid,cmd | grep -iE 'auditd|falco|osquery|wazuh|crowdstrike|sentinel|edr' | grep -v grep

# Comando: verificar si tienes lectura sobre reglas de auditd (normalmente requiere root)
$ auditctl -l 2>/dev/null
```

**Análisis:** Ver `auditd`, `wazuh-agent` o sensores basados en eBPF indica que existe telemetría potencial, pero no demuestra qué reglas o filtros están activos. Comprueba los eventos disponibles y evita asumir que todo `execve` o toda conexión se centraliza en un SIEM.

## 2. Disciplina de ejecución: reducir llamadas `execve` innecesarias

Los EDRs y `auditd` pueden usar reglas basadas en **cadenas de procesos** (*parent-child anomalies*) y en el uso repetitivo de binarios externos. Aplicar **builtins de Bash** puede reducir llamadas `execve`, pero no elimina la lectura de archivos ni la actividad de red:

* **Listar archivos sin llamar a `ls`:** usa `echo *` o `printf "%s\n" /opt/*`.

* **Leer archivos pequeños sin llamar a `cat`:** usa `while read -r line; do printf '%s\n' "$line"; done < /etc/hosts`.

* **Leer procesos sin llamar a `ps`:** recorre `/proc/[0-9]*/cmdline` usando solo redirecciones y expansiones de Bash (tal como vimos en la <a href="{{ _026_enum_ofensiva.url }}">enumeración de bajo ruido</a>).

* **Comprobar un puerto sin `nmap` ni `nc`:** usa `/dev/tcp/<IP>/<PUERTO>` con `timeout`.

**Nota sobre archivos sensibles:** incluso usando *builtins* de Bash (sin invocar `cat`), la lectura de archivos monitoreados como `/etc/shadow` o rutas de configuración críticas puede disparar una alerta de `auditd` si existe una regla *watch* (`-w`) sobre esa ruta. Valida siempre el impacto real en un entorno de pruebas antes de dar por buena una técnica.

## 3. Ejecución en memoria y cuidado con `/tmp`

Muchos controles de integridad y EDRs vigilan especialmente la creación y ejecución de archivos en **`/tmp`**, **`/var/tmp`** y **`/dev/shm`**.

* **Evitar dejar scripts innecesarios en disco:** cuando necesites ejecutar una prueba rápida en Python o Perl, considera `python3 -c '...'` o pasar el contenido por `stdin`. El argumento en línea puede quedar visible en `ps`, `auditd` o el registro de procesos.

* **Cuidado con la ejecución en memoria (`memfd_create`):** Linux permite crear archivos anónimos respaldados por memoria y ejecutar contenido desde ellos, pero esto deja señales propias (`/proc/<pid>/exe`, syscalls y relaciones de procesos). Valida el beneficio y la telemetría en el entorno autorizado.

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

* **No confíes en renombrar binarios:** cambiar el nombre de `nmap`, `chisel` o una shell puede evitar una firma literal, pero no convierte la actividad en legítima. El proceso, los argumentos, la relación padre-hijo y la red siguen dejando señales.

* **Respeta rutas y horarios:** lanzar transferencias masivas de datos a las 03:00 AM desde una cuenta de servicio que solo responde tráfico web es una anomalía estadística inmediata para cualquier SIEM.

* **Controla el tráfico de red (*jitter* y volumen):** en lugar de exfiltrar cientos de megabytes de golpe, acota la recolección únicamente a la evidencia mínima necesaria para demostrar el impacto en tu reporte.

## Resumen rápido: Qué delata vs. Qué funciona

| Acción | Por qué te delata (Alto ruido) | Enfoque OpSec recomendado |
| :--- | :--- | :--- |
| **Borrar `/var/log/` o `~/.bash_history`** | Alerta crítica inmediata en SIEM y pérdida de contexto | `unset HISTFILE` al iniciar sesión; no tocar logs |
| **Detener `auditd` o un agente EDR** | Genera alerta de *tampering* de alta severidad | Operar con *Living off the Land* asumiendo visibilidad |
| **Subir scripts automáticos a `/tmp`** | Posible alerta de escritura/ejecución en rutas temporales | Consultas puntuales en memoria o *builtins* de Bash, siempre que sean apropiados |
| **Cadenas de procesos raras (`nginx` -> `nc`)** | Firma clásica de post-explotación en EDR | Minimizar shells redundantes y reutilizar canales legítimos |

## Huella y mirada defensiva

Para un equipo de **Blue Team**, defenderse contra un operador que aplica buena OpSec exige ir más allá de las firmas estáticas:

* **Priorizar telemetría de kernel (`auditd` / eBPF):** no depender jamás del historial de Bash del usuario, sino centralizar logs en un servidor remoto inmutable al que el host comprometido no tenga acceso de borrado.

* **Correlacionar el `auid` y el árbol de procesos:** aunque alguien escale a `root` o renombre un binario, el identificador de sesión original (`auid`) y la secuencia de procesos padre-hijo revelan el origen real de la acción.

* **Cazar anomalías de comportamiento:** vigilar conexiones salientes inesperadas desde cuentas de servicio, uso de `memfd_create`, ejecución de binarios desde `/tmp` o `/dev/shm`, y cambios en archivos críticos —igual que en Windows se auditan metadatos ocultos como <a href="{{ _022_ads.url }}">Flujos de Datos Alternativos (ADS)</a>.

## Cierre del bloque de Red Team en Linux

Con esta entrada cerramos un bloque completo de especialización en **Linux para Red Team**:

1. **#26 \| <a href="{{ _026_enum_ofensiva.url }}">Enumeración ofensiva y reconocimiento de bajo ruido.</a>**

2. **#27 \| <a href="{{ _027_estabilizacion_shell.url }}">Estabilización de shells y control de sesión.</a>**

3. **#28 \| <a href="{{ _028_escalada_privilegios.url }}">Escalada de privilegios con enfoque Red Team.</a>**

4. **#29 \| <a href="{{ _029_persistencia_linux.url }}">Persistencia en Linux con enfoque Red Team.</a>**

5. **#30 \| <a href="{{ _030_pivoting.url }}">Movimiento lateral y pivoting en redes Linux.</a>**

6. **#31 \| Evasión de detección y OpSec (`auditd`, EDR y logs).**

Cada técnica ofensiva tiene su contraparte defensiva: entender ambas es lo que convierte una práctica de laboratorio en un criterio profesional de ciberseguridad.
