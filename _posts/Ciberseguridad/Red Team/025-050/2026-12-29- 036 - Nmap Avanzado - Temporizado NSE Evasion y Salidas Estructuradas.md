---
title: "Nmap Avanzado: Temporizado, NSE, Evasión y Salidas Estructuradas"
categories: [Ciberseguridad, Red Team]
tags: [Nmap, Linux, Red Team, Enumeracion, Redes]
date: 2026-12-29
published: true
page_id: 36
---

{% assign _026_enum_ofensiva = site.posts | where: "page_id", 26 | first %}
{% assign _030_pivoting = site.posts | where: "page_id", 30 | first %}
{% assign _031_evasion_deteccion_opsec = site.posts | where: "page_id", 31 | first %}

## Nmap Avanzado: Temporizado, NSE, Evasión y Salidas Estructuradas

La mayoría de guías sobre **Nmap** se quedan en un *cheat sheet* de banderas básicas (`-sS`, `-sV`, `-O`, `-A`). Sin embargo, en una auditoría real el problema rara vez es *no saber lanzar un escaneo*, sino controlar tres variables críticas: **ruido generado en la red**, **precisión de los resultados** y **reproducibilidad de la salida**.

Este artículo complementa lo cubierto en **<a href="{{ _026_enum_ofensiva.url }}">Enumeración Ofensiva y Reconocimiento de Bajo Ruido en Linux</a>** y aterriza decisiones prácticas a nivel de paquete sobre *host discovery*, estados de puertos, UDP, *fingerprinting*, temporizado fino, *scripts* NSE, técnicas de evasión (con sus límites reales), *pivoting* y flujos de trabajo con salidas estructuradas.

> **Aviso de laboratorio:** Todas las pruebas y técnicas descritas aquí deben ejecutarse únicamente en entornos propios, laboratorios controlados o redes con autorización explícita por escrito.

### Método recomendado antes de escanear

1. Define el alcance: IPs, puertos, ventanas de prueba y criterios de aceptación.
2. Empieza con un barrido pequeño y conserva `--reason` o `--packet-trace` para confirmar la interpretación de los estados.
3. Valida los hallazgos con una segunda pasada o una herramienta independiente antes de reportarlos.
4. Guarda los resultados y registra la versión de Nmap utilizada; una ejecución reproducible incluye también el objetivo y los parámetros exactos.

### 📋 Ficha Técnica

| Atributo | Detalle |
| :--- | :--- |
| **Herramienta** | `nmap` (y `ndiff` para comparación histórica de XML) |
| **Entorno** | Linux (GNU/Linux CLI) |
| **Privilegios** | `root` para escaneos que usan *raw sockets* (`-sS`, `-sU`, `-sA`, `-O`, `-f`); `-sT` puede ejecutarse como usuario estándar |
| **Enfoque** | Control de paquetes, fiabilidad, UDP, *pivoting*, NSE, evasión y *pipelines* |

## Índice

* [1. Descubrimiento de hosts (*Host Discovery*)](#host-discovery)
* [2. Estados de puertos y mecánicas de escaneo (`-sS`, `-sT`, `-sA`, `-sN`/`-sF`/`-sX`)](#fundamentos-escaneo)
* [3. Escaneo UDP sin perder el día](#escaneo-udp)
* [4. Detección de versiones y SO sin trampas](#fingerprinting)
* [5. Temporizado y control fino de paquetes](#temporizado)
* [6. NSE (Nmap Scripting Engine) en tres pasos](#nse)
* [7. Técnicas de evasión y sus límites reales](#evasion)
* [8. Escaneo a través de túneles y *pivoting*](#pivoting)
* [9. Salidas estructuradas y *pipelines* reproducibles](#salidas)
* [10. Tabla de decisión rápida y cierre](#resumen)

<br>

---

<div id="host-discovery"></div>
## 1. Descubrimiento de hosts (*Host Discovery*)

Antes de tocar un solo puerto, Nmap intenta determinar qué direcciones IP están vivas. Si omites `-Pn` y ejecutas como `root` en una red remota, Nmap no lanza solo un *ping*: envía por defecto cuatro sondas en paralelo:

1. **ICMP Echo Request** (`-PE`)
2. **TCP SYN** al puerto `443` (`-PS443`)
3. **TCP ACK** al puerto `80` (`-PA80`)
4. **ICMP Timestamp Request** (`-PP`)

En una red LAN local, en cambio, usa **ARP** (`-PR`), que es mucho más rápido y fiable porque los equipos necesitan responder ARP para comunicarse dentro de la misma subred.

```bash
# Barrido de hosts vivos sin escanear puertos (-sn) usando sondas personalizadas
❯ sudo nmap -sn -PE -PS22,80,443,3389 -PA80,443 -n 10.10.10.0/24

# Forzar descubrimiento ARP en LAN local (evita filtros ICMP)
❯ sudo nmap -sn -PR -n 192.168.1.0/24

# Ver exactamente qué sonda confirmó cada host (utilísima para depurar firewalls)
❯ sudo nmap -sn -PE -PS22,443 --reason -n 10.10.10.0/24
```

### Cuándo usar `-Pn` (y su coste real)

Si un firewall bloquea ICMP y no responde a los puertos por defecto (`80`/`443`), Nmap marcará el host como *down* y ni siquiera lo escaneará. Usar **`-Pn`** omite esta fase y trata todas las IPs como activas. Es imprescindible en redes segmentadas o detrás de firewalls restrictivos, pero dispara el tiempo de ejecución si lo aplicas sobre un `/24` con muchas IPs vacías.

<br>

---

<div id="fundamentos-escaneo"></div>
## 2. Estados de puertos y mecánicas de escaneo

Antes de interpretar un escaneo, conviene tener claro qué intercambio de paquetes produce cada estado reportado por Nmap (y si tienes dudas, añade **`--reason`** para que imprima el motivo exacto, o **`--packet-trace`** en pocos puertos para ver cada paquete en crudo):

| Estado | Qué envió/recibió Nmap | Significado real en red |
| :--- | :--- | :--- |
| `open` | Recibió `SYN/ACK` (en `-sS`/`-sT`) o respuesta de aplicación en UDP. | Una aplicación acepta activamente conexiones en ese puerto. |
| `closed` | Recibió `RST` en TCP o *ICMP Port Unreachable* en UDP. | El puerto es accesible, pero no hay servicio escuchando. |
| `filtered` | Sin respuesta tras agotar reintentos, o recibió *ICMP administratively prohibited*. | Un firewall, ACL o pérdida de paquetes impide determinar el estado. |
| `unfiltered` | Recibió `RST` ante un `ACK` (`-sA`). | El puerto es alcanzable, pero Nmap no puede saber si está abierto o cerrado. |
| `open\|filtered` | Sin respuesta en escaneos UDP, NULL, FIN o Xmas. | No hubo forma de distinguir entre puerto abierto y paquete descartado. |

### `-sS` vs. `-sT` vs. `-sA`

* **SYN Scan (`-sS`):** modo por defecto con `root`. Envía `SYN`, espera `SYN/ACK` y corta el *handshake* con `RST`. No completa la conexión a nivel de aplicación y es considerablemente más rápido.
* **TCP Connect (`-sT`):** delega la conexión al *kernel* (`connect()`). Completa el *three-way handshake* (`SYN` → `SYN/ACK` → `ACK`), dejando más rastro en logs de aplicación, pero no requiere *raw sockets*.
* **ACK Scan (`-sA`):** no sirve para descubrir puertos abiertos; sirve para **mapear reglas de filtrado**. Si el firewall es *stateless*, los puertos accesibles devuelven `RST` (`unfiltered`). Si es *stateful*, suele descartar los `ACK` inesperados (`filtered`).

### Escaneos TCP *stealth* clásicos (`-sN`, `-sF`, `-sX`)

Los escaneos **NULL** (`-sN`, sin flags), **FIN** (`-sF`, solo flag `FIN`) y **Xmas** (`-sX`, flags `FIN`, `PSH` y `URG`) explotan una regla histórica de la RFC 793: si un puerto está cerrado responde `RST`, y si está abierto ignora el paquete (`open|filtered`). Hoy tienen dos límites importantes:

1. **No funcionan contra pilas Windows** (responden `RST` tanto en puertos abiertos como cerrados).
2. Los firewalls *stateful* e IDS modernos suelen descartarlos o marcarlos inmediatamente como tráfico anómalo.

```bash
# Fase 1: barrido rápido de todos los puertos TCP evitando DNS y hosts sin respuesta
❯ sudo nmap -sS -Pn -n --open -p- --min-rate 2000 10.10.10.10

# Mapeo rápido de reglas de firewall en puertos comunes mostrando el motivo
❯ sudo nmap -sA -Pn -n --reason -p 22,80,443,445,3389 10.10.10.10

# Depuración puntual de paquetes en un único puerto sospechoso
❯ sudo nmap -sS -Pn -n -p 443 --reason --packet-trace 10.10.10.10
```

<br>

---

<div id="escaneo-udp"></div>
## 3. Escaneo UDP sin perder el día

Muchas auditorías ignoran **UDP** porque es notoriamente lento. La razón no es necesariamente un fallo de Nmap: algunos sistemas limitan la tasa de respuestas ICMP por puerto o por host. En sistemas Linux antiguos o configuraciones concretas puede haber una respuesta *ICMP Port Unreachable* por segundo; el valor exacto depende del kernel y de su configuración. Escanear los 65.535 puertos UDP completos puede tardar horas.

La estrategia correcta es acotar primero a los servicios de alto valor (`53/DNS`, `67-68/DHCP`, `69/TFTP`, `123/NTP`, `161-162/SNMP`, `500/ISAKMP`, `514/Syslog`) o a `--top-ports`:

```bash
# Top 20 puertos UDP con reintentos limitados y detección de versión ligera
❯ sudo nmap -sU -Pn -n --top-ports 20 --max-retries 1 --version-intensity 0 10.10.10.10

# Puertos UDP específicos de alto valor en infraestructura
❯ sudo nmap -sU -sV -Pn -n -p 53,69,123,161,500,514 10.10.10.10
```

### Lección operativa

En UDP, un puerto marcado como `open|filtered` no confirma nada por sí solo. Combinar `-sU` con `-sV` (o con `--version-intensity` baja) obliga a enviar sondas específicas de protocolo (DNS, SNMP, NTP) que sí provocan respuestas claras cuando el servicio existe.

<br>

---

<div id="fingerprinting"></div>
## 4. Detección de versiones y SO sin trampas

Las banderas `-sV` y `-O` son heurísticas con límites claros:

* **`-sV` (Version Detection):** envía sondas para comparar *banners* y respuestas contra la base de firmas `nmap-service-probes`. El ajuste `--version-intensity` (`0` a `9`, por defecto `7`) controla cuántas sondas se prueban:
  * Valores bajos (`2`–`3`) reducen tráfico y tiempo en puertos estándar.
  * Valores altos (`9` o `--version-all`) ayudan con servicios en puertos no convencionales, a costa de mucho ruido.
* **`-O` (OS Detection):** analiza peculiaridades de la pila TCP/IP (TTL inicial, tamaño de ventana, opciones TCP). Exige al menos un puerto `open` y uno `closed`; si el host no cumple esa condición, añade **`--osscan-limit`** para no perder tiempo intentando adivinar un SO imposible.

```bash
# Identificación equilibrada únicamente sobre los puertos descubiertos en la Fase 1
❯ sudo nmap -sV --version-intensity 5 -O --osscan-limit -n -p 22,80,443,8080 10.10.10.10
```

### Por qué fallan en entornos modernos

Detrás de un *reverse proxy*, balanceador de carga o WAF, el TTL y las opciones TCP corresponden al equipo intermedio, no al servidor final. En esos escenarios, las cabeceras HTTP, los certificados TLS y los errores de aplicación suelen ser mucho más fiables para el *fingerprinting* que `-O`.

<br>

---

<div id="temporizado"></div>
## 5. Temporizado y control fino de paquetes

Las plantillas `-T0` a `-T5` agrupan múltiples límites internos de espera, paralelismo y retraso entre sondas:

| Plantilla | Nombre | *Initial / minimum scan delay* | *Max RTT timeout* | Uso práctico |
| :--- | :--- | :--- | :--- | :--- |
| `-T0` | *Paranoid* | `5m` | `5m` | Escaneo serial extremo para evadir IDS simples (inviable en rangos grandes). |
| `-T1` | *Sneaky* | `15s` | `10s` | Muy lento; útil solo sobre pocos puertos críticos. |
| `-T2` | *Polite* | `400ms` | `10s` | Reduce carga y paralelismo en equipos antiguos o redes frágiles. |
| `-T3` | *Normal* | `0` | `10s` | Valor por defecto; equilibrio conservador. |
| `-T4` | *Aggressive* | `0` | `1250ms` | Estándar en redes LAN estables y laboratorios. |
| `-T5` | *Insane* | `0` | `300ms` | Puede descartar respuestas legítimas si la latencia sube unos milisegundos. |

Los valores de esta tabla son de referencia y pueden variar entre versiones de Nmap. Las plantillas son puntos de partida: una opción fina posterior en la línea de comandos suele anular el valor equivalente de la plantilla. Por ejemplo, `-T4 --max-retries 2` conserva las optimizaciones menores de `-T4`, pero fija el máximo de reintentos en dos.

Cuando necesitas **precisión y velocidad predecible** en lugar de una plantilla ciega, conviene ajustar los parámetros por separado (incluyendo el tamaño de grupo de hosts con `--min-hostgroup` / `--max-hostgroup` para rangos amplios):

```bash
# Barrido grande con reintentos acotados, grupo de hosts y límite de tiempo por host
❯ sudo nmap -sS -Pn -n --max-retries 2 --min-rate 500 --min-hostgroup 32 --host-timeout 5m 10.10.10.0/24

# Escaneo pausado para no saturar enlaces lentos o servicios delicados
❯ sudo nmap -sS -Pn -n --scan-delay 250ms --max-parallelism 10 -p 1-1024 10.10.10.10
```

### Lección operativa

Si un barrido rápido (`--min-rate 3000` o superior) devuelve menos puertos de los esperados, valida siempre con una segunda pasada más conservadora (`--max-retries 3`, sin tasas agresivas) sobre los puertos críticos o sospechosos.

<br>

---

<div id="nse"></div>
## 6. NSE (Nmap Scripting Engine) en tres pasos

El verdadero salto de productividad en Nmap está en **NSE** (`/usr/share/nmap/scripts/`). Los *scripts* se organizan por categorías: `auth`, `broadcast`, `default`, `discovery`, `dos`, `exploit`, `external`, `fuzzer`, `intrusive`, `malware`, `safe`, `version` y `vuln`. NSE no ejecuta scripts dentro de un entorno aislado; ejecutar `--script vuln`, `exploit` o `dos` a ciegas puede generar ruido excesivo, consultar servicios externos o afectar la estabilidad de un servicio.

### Paso 1: localizar, actualizar e inspeccionar antes de ejecutar

```bash
# Buscar scripts locales por palabra clave
❯ ls /usr/share/nmap/scripts/ | grep -i http

# Actualizar la base de datos de scripts tras añadir alguno personalizado (.nse)
❯ sudo nmap --script-updatedb

# Consultar qué hace un script y qué argumentos acepta sin tocar el objetivo
❯ nmap --script-help http-enum
❯ nmap --script-help "ssl-* and safe"
```

### Paso 2: combinar categorías con lógica booleana

```bash
# Solo scripts seguros relacionados con HTTP o TLS (excluyendo broadcast)
❯ nmap -sV -p 80,443 --script "(http-* or ssl-*) and safe and not broadcast" 10.10.10.10
```

### Paso 3: pasar argumentos reales con `--script-args`

```bash
# Personalizar User-Agent y ruta base en scripts HTTP
❯ nmap -p 80,443 --script http-title,http-headers,http-methods \
  --script-args http.useragent="Mozilla/5.0",http-methods.url-path="/api" 10.10.10.10
```

### Lección operativa

Trata los resultados de la categoría `vuln` como **pistas a verificar manualmente**, nunca como vulnerabilidades confirmadas: muchos *scripts* se basan únicamente en números de versión de *banners* (*backporting* de parches en Debian, Ubuntu o RHEL genera falsos positivos constantes).

<br>

---

<div id="evasion"></div>
## 7. Técnicas de evasión y sus límites reales

Nmap incluye banderas clásicas pensadas para alterar la forma de los paquetes y dificultar el filtrado básico o la atribución inmediata:

* **Fragmentación (`-f`, `--mtu`):** divide la cabecera IP/TCP en fragmentos pequeños (múltiplos de 8 bytes con `--mtu`).
* **Señuelos (`-D`):** intercala IPs falsas junto a la IP real (`-D RND:5,ME`) para dificultar el rastreo inmediato en logs.
* **Puerto de origen (`-g` / `--source-port`):** fija un puerto origen confiable en reglas antiguas mal diseñadas (como `53` para DNS o `80` para HTTP).
* **Relleno de datos (`--data-length`):** añade bytes aleatorios para modificar el tamaño típico de las sondas de Nmap.
* **TTL / *checksum* (`--ttl`, `--badsum`):** ajusta el *Time To Live* o envía un *checksum* TCP/UDP inválido para detectar si responde el host final o un dispositivo intermedio (un host sano descarta paquetes con *checksum* erróneo; algunos firewalls o IDS mal configurados responden).

```bash
# Ejemplo en laboratorio: señuelos, puerto origen 53 y relleno de longitud
❯ sudo nmap -sS -Pn -n -D RND:5,ME -g 53 --data-length 24 -p 80,443 10.10.10.10
```

### Por qué no son magia

Como profundizamos en **<a href="{{ _031_evasion_deteccion_opsec.url }}">Evasión de Detección y OpSec en Linux (auditd, EDR y Logs)</a>**, estas técnicas funcionan principalmente frente a filtros *stateless* o configuraciones heredadas. En entornos actuales:

1. Los *firewalls stateful*, IDS y WAF reensamblan fragmentos IP antes de inspeccionar (`-f` pierde efectividad e incluso puede disparar alertas propias).
2. Un volumen elevado de paquetes con puerto origen `53` y *payloads* aleatorios destaca inmediatamente en cualquier SIEM o regla de correlación.
3. Los señuelos (`-D`) no ocultan tu IP real: solo la mezclan con otras (y además requieren cuidado para no enviar tráfico no deseado hacia terceros).

Además, `--badsum` no es una técnica de evasión útil en sí misma: es una prueba diagnóstica. Al enviar paquetes con checksum inválido, Nmap comprueba si algún dispositivo intermedio responde pese a que el destino debería descartarlos. Una respuesta puede indicar una implementación o un dispositivo que no valida correctamente esos paquetes.

<br>

---

<div id="pivoting"></div>
## 8. Escaneo a través de túneles y *pivoting*

Cuando necesitas enumerar una subred interna desde un punto de pivote mediante SOCKS / `proxychains` (como vimos en **<a href="{{ _030_pivoting.url }}">Movimiento Lateral y Pivoting en Redes Linux</a>**), las reglas cambian por completo:

* **Obligatorio `-sT`:** los *proxies* SOCKS solo reenvían conexiones TCP completas (`connect()`), no *raw sockets*. Por tanto `-sS`, `-sU`, `-O` y `-f` no funcionan a través de `proxychains`.
* **Obligatorio `-Pn` y `-n`:** el *ping* ICMP no atraviesa el túnel SOCKS y la resolución DNS local suele fallar o fugarse fuera del túnel.
* **Acota puertos y concurrencia:** escanear `-p-` por `proxychains` es extremadamente lento; apunta primero a puertos críticos (`22,80,443,445,3306,3389,5432,8080`).
* **Comprueba la resolución DNS del proxy:** `-n` evita que Nmap resuelva nombres de destino, pero no garantiza por sí solo que una cadena de herramientas se comporte de forma coherente. Activa y verifica la configuración de DNS de `proxychains` si realmente necesitas resolver desde el otro extremo del túnel.

```bash
# Escaneo compatible con proxychains a través de un túnel SOCKS
❯ proxychains -q nmap -sT -Pn -n --open -p 22,80,443,445,8080 172.16.20.10
```

<br>

---

<div id="salidas"></div>
## 9. Salidas estructuradas y *pipelines* reproducibles

Leer cientos de líneas de salida estándar a mano es lento y propenso a errores. La bandera **`-oA <prefijo>`** genera los tres formatos útiles de una sola vez:

* `.nmap`: texto legible para revisión rápida.
* `.gnmap`: formato *greppable* (una línea por host), ideal para *pipelines* en Bash.
* `.xml`: salida estructurada para herramientas externas, *dashboards* y comparación histórica.

### Flujo reproducible en dos fases

```bash
# Fase 1: barrido completo de puertos TCP guardando los tres formatos
❯ mkdir -p scans
❯ sudo nmap -sS -Pn -n -p- --min-rate 2000 -oA scans/fase1_puertos 10.10.10.10

# Extraer únicamente la lista de puertos abiertos separada por comas
❯ PORTS=$(grep -oE '[0-9]+/open' scans/fase1_puertos.gnmap | cut -d/ -f1 | sort -nu | paste -sd, -)
❯ test -n "$PORTS" || { echo "No se encontraron puertos TCP abiertos"; exit 1; }

# Fase 2: enumeración profunda solo sobre los puertos confirmados
❯ sudo nmap -sV --version-intensity 5 -sC -Pn -n -p "$PORTS" -oA scans/fase2_servicios 10.10.10.10
```

Si escaneas una subred completa y solo quieres listar las IPs vivas desde `.gnmap`:

```bash
❯ awk '/Up$/{print $2}' scans/fase1_puertos.gnmap
```

### Comparar cambios en el tiempo con `ndiff`

Cuando auditas una red en diferentes fechas o tras aplicar reglas de *hardening*, `ndiff` compara dos archivos XML y resalta únicamente los puertos que se abrieron, cerraron o cambiaron de versión de servicio:

```bash
❯ ndiff scans/lab_semana1.xml scans/lab_semana2.xml
```

<br>

---

<div id="resumen"></div>
## 10. Tabla de decisión rápida

| Objetivo | Combinación recomendada | Qué evitar |
| :--- | :--- | :--- |
| **Descubrimiento en LAN** | `-sn -PR -n` | Confiar solo en ICMP si hay firewalls locales |
| **Barrido inicial TCP** | `-sS -Pn -n --open -p- --min-rate 1000` | Lanzar `-A` sobre un `/24` completo sin filtrar puertos |
| **Depuración de estado** | `--reason` / `--packet-trace` (en 1–2 puertos) | Asumir `filtered` sin comprobar si hay respuesta ICMP o silencio |
| **Escaneo UDP práctico** | `-sU -Pn -n --top-ports 20 --max-retries 1` | Escanear `-sU -p-` sin acotar puertos |
| **Escaneo vía túnel / SOCKS** | `proxychains -q nmap -sT -Pn -n` (puertos clave) | Intentar `-sS`, `-sU`, `-O` o `-f` sobre SOCKS |
| **Enumeración con NSE** | `--script-help` → categorías `safe` / `discovery` | Ejecutar `vuln` o `intrusive` sin revisar alcance |
| **Trazabilidad e informes** | `-oA <nombre>` + pipeline `.gnmap` + `ndiff` | Copiar y pegar solo texto plano sin respaldo XML |

## Cierre

Dominar **Nmap** no consiste en memorizar la bandera más agresiva ni la lista más larga de opciones, sino en entender qué paquetes estás enviando, cómo los interpreta la red intermedia y cómo conservar resultados reproducibles y comparables.
