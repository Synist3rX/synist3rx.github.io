---
title: "OverTheWire: Bandit (Niveles 0 al 10)"
categories: Ciberseguridad Wargames
tags: [OverTheWire, Bandit, Linux, Writeup, Red Team, CLI]
date: 2026-12-23
published: true
page_id: 33
---

{% assign _001_shell = site.posts | where: "page_id", 1 | first %}
{% assign _018_codificacion_b64 = site.posts | where: "page_id", 18 | first %}
{% assign _032_otw_leviathan = site.posts | where: "page_id", 32 | first %}
{% assign _034_otw_bandit_11_20 = site.posts | where: "page_id", 34 | first %}

## 🏴‍☠️ OverTheWire — Bandit (Writeup)

**Bandit** es el wargame introductorio de **<a href="https://overthewire.org/wargames/" target="_blank" rel="noopener noreferrer">OverTheWire</a>**, diseñado para principiantes que buscan dominar los fundamentos de la línea de comandos de Linux necesarios antes de abordar retos más avanzados.

Antes de entrar en ingeniería inversa con `gdb` o explotación de binarios SUID como en **<a href="{{ _032_otw_leviathan.url }}">Leviathan</a>**, **Bandit** es el terreno ideal para afianzar la navaja suiza de Linux: rutas problemáticas, archivos ocultos, búsqueda por atributos, filtrado de texto y codificaciones básicas.

> **Nota sobre spoilers:** Las contraseñas reales de cada nivel se omiten o censuran (`********`) para centrar el post en la mecánica de consola y las trampas habituales de Linux.

### 📋 Ficha Técnica del Wargame

| Atributo | Detalle |
| :--- | :--- |
| **Plataforma** | Linux (GNU/Linux CLI) |
| **Dificultad** | 1 / 10 |
| **Niveles** | Niveles 0 → 10  (`bandit0` a `bandit10`) de 34 totales |
| **Servidor SSH** | `bandit.labs.overthewire.org` (Puerto `2220`) |
| **Acceso Inicial** | Usuario: `bandit0` / Contraseña: `bandit0` |
| **Ruta de contraseñas** | `/etc/bandit_pass/banditX` |
| **Enfoque** | Fundamentos de terminal, manejo de archivos, permisos, redes, Bash, CLI, `find`, `grep`, `sort`/`uniq`, `strings`, `base64` |
| **Nota de laboratorio** | Evitar dejar archivos temporales en `~`; usar `/tmp` o `mktemp -d` cuando haga falta |

## Índice

* [Nivel 0 → 1](#nivel-0) — Acceso SSH y lectura inicial
* [Nivel 1 → 2](#nivel-1) — Archivo con nombre `-`
* [Nivel 2 → 3](#nivel-2) — Rutas con espacios y *word splitting*
* [Nivel 3 → 4](#nivel-3) — Archivos ocultos (*dotfiles*)
* [Nivel 4 → 5](#nivel-4) — Identificación real con `file`
* [Nivel 5 → 6](#nivel-5) — Búsqueda por tipo, tamaño y permisos (`find`)
* [Nivel 6 → 7](#nivel-6) — Búsqueda global y redirección de `stderr`
* [Nivel 7 → 8](#nivel-7) — Filtrado de palabra exacta (`grep -w`)
* [Nivel 8 → 9](#nivel-8) — Detección de línea única (`sort | uniq -u`)
* [Nivel 9 → 10](#nivel-9) — Extracción de texto legible (`strings`)
* [Nivel 10 → 11](#nivel-10) — Decodificación Base64 (`base64 -d`)

### 💡 Recomendaciones Oficiales de la Plataforma

* **Consulta de documentación:** Ante un comando desconocido, revisar su manual con `man <comando>` (navegación con `/` y salida con `q`) o `help <comando>` si es un *built-in* de la <a href="{{ _001_shell.url }}">shell</a> (`cd`, `export`, etc.).

* **Persistencia de credenciales:** Las contraseñas de cada nivel no se guardan automáticamente y pueden rotar periódicamente, por lo que conviene almacenarlas localmente junto con las notas técnicas.

* **Nota para máquinas virtuales (NAT):** Si ocurre un error de tipo *"broken pipe"* al conectar por SSH desde una VM en modo NAT, añadir `IPQoS throughput` en `/etc/ssh/ssh_config` o cambiar el adaptador de red a modo puente (*Bridged*).

<br>

---

<div id="nivel-0"></div>

## Nivel 0 → 1

**Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en un archivo llamado `readme` ubicado en el directorio *home*.

### 1. Acceso y Reconocimiento

Nos conectamos por SSH:

* Host: `bandit.labs.overthewire.org`
* Port: `2220`
* User: `bandit0`
* Pass: `bandit0`

```bash
❯ ssh bandit0@bandit.labs.overthewire.org -p 2220
```

Al listar el contenido del directorio *home* de `bandit0` con `ls -la`, encontramos un archivo regular llamado `readme` perteneciente al usuario `bandit1` y al grupo `bandit0` (con permisos `-rw-r-----`):

```bash
bandit0@bandit:~$ ls -la
-rw-r-----   1 bandit1 bandit0  438 Oct 25 13:36 readme
```

### 2. Análisis y Explotación

Leemos el contenido de `readme` directamente con `cat` para extraer la credencial del siguiente nivel:

```bash
bandit0@bandit:~$ cat readme
Congratulations on your first steps into the bandit game!!
...
The password you are looking for is: ********
```

### 3. Lección del Nivel

Validar siempre el contenido del directorio inicial con `ls -la` (para ver permisos, propietarios y posibles archivos ocultos desde el primer momento) antes de asumir rutas o nombres.

<br>

---

<div id="nivel-1"></div>

## Nivel 1 → 2

**Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en un archivo llamado `-` ubicado en el directorio *home*.

### 1. Conexión y Reconocimiento

Al iniciar sesión por SSH como `bandit1` y listar el directorio *home*, encontramos un archivo de 33 bytes cuyo nombre es un único guion (`-`):

```bash
❯ sshpass -p '********' ssh bandit1@bandit.labs.overthewire.org -p 2220
bandit1@bandit:~$ ls -la
-rw-r-----   1 bandit2 bandit1   33 Oct 25 13:37 -
```

### 2. Análisis y Explotación

En la convención POSIX/GNU, un guion aislado (`-`) pasado como argumento a utilidades como `cat` representa la entrada estándar (`stdin`) en lugar de un archivo en disco. Para forzar su interpretación como ruta de archivo, se antepone el directorio explícito (`~/-` o `./-`):

```bash
bandit1@bandit:~$ cat ./-
********
```

*(Alternativas válidas: `cat < -`, `cat ~/-`, `cat ../bandit1/-`, ...)*

### 3. Lección del Nivel

En utilidades POSIX, `-` suele significar *stdin* o el inicio de una bandera; prefijar `./-` o usar redirección `< -` elimina la ambigüedad.

<br>

---

<div id="nivel-2"></div>

## Nivel 2 → 3

**Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en un archivo llamado `--spaces in this filename--` ubicado en el directorio *home*.

### 1. Reconocimiento

Al iniciar sesión como `bandit2` y listar el directorio *home*, aparece un archivo de 33 bytes cuyo nombre empieza por doble guion y contiene espacios en blanco (`--spaces in this filename--`):

```bash
bandit2@bandit:~$ ls -la
-rw-r-----   1 bandit3 bandit2   33 Oct 25 13:37 --spaces in this filename--
```

### 2. Análisis y Explotación
Para leer el archivo sin errores de sintaxis en la shell ni interpretación errónea de opciones:
* Se antepone `~/` (o `./`) para neutralizar el prefijo `--`.
* Se escapan los espacios con barra invertida (`\ `) —o se encierra la ruta entre comillas— para que `cat` lo reciba como un único argumento:

```bash
bandit2@bandit:~$ cat ~/--spaces\ in\ this\ filename--
********
```

### 3. Lección del Nivel

Los espacios en nombres de archivo rompen el *parsing* por defecto en consola si no se entrecomillan o escapan con `\`.

<br>

---

<div id="nivel-3"></div>

## Nivel 3 → 4

**Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en un archivo oculto dentro del directorio `inhere`.

### 1. Reconocimiento

Al iniciar sesión como `bandit3`, observamos el subdirectorio `inhere`. Al listar su contenido incluyendo archivos ocultos (`ls -la`), encontramos el fichero `...Hiding-From-You` de 33 bytes:

```bash
bandit3@bandit:~$ ls -la
drwxr-xr-x   2 root root 4096 Oct 25 13:37 inhere
bandit3@bandit:~$ ls -la inhere/
-rw-r----- 1 bandit4 bandit3   33 Oct 25 13:37 ...Hiding-From-You
```

### 2. Análisis y Explotación

En sistemas tipo Unix, cualquier archivo cuyo nombre comience por `.` queda oculto ante un `ls` estándar. Una vez localizado, leemos su contenido con `cat`:

```bash
bandit3@bandit:~$ cat inhere/...Hiding-From-You
********
```

### 3. Lección del Nivel

`ls` sin `-a` oculta *dotfiles*; siempre conviene revisar subdirectorios con `ls -la` (o `-A` para omitir `.` y `..`) o directamente con `find`.

<br>

---

<div id="nivel-4"></div>

## Nivel 4 → 5

**Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en el único archivo legible por humanos (*human-readable*) dentro del directorio `inhere`. *(Consejo: si la terminal se desconfigura al imprimir caracteres binarios, ejecutar `reset`).*

### 1. Reconocimiento

Al iniciar sesión con SSH como `bandit4` y acceder a `inhere/`, encontramos diez archivos nombrados desde `-file00` hasta `-file09`, todos de 33 bytes y con guion inicial:

```bash
bandit4@bandit:~$ cd inhere/
bandit4@bandit:~/inhere$ ls -la
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file00
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file01
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file02
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file03
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file04
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file05
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file06
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file07
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file08
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file09
```

### 2. Análisis
Para inspeccionar el formato de todos los archivos sin riesgo de imprimir datos binarios en pantalla, ejecutamos `file ./*` (anteponiendo `./` para evitar que los nombres con `-` sean interpretados como banderas):

```bash
bandit4@bandit:~/inhere$ file ./*
./-file00: data
./-file01: data
./-file02: Non-ISO extended-ASCII text, with NEL line terminators, with escape sequences
./-file03: data
./-file04: data
./-file05: data
./-file06: data
./-file07: ASCII text
./-file08: data
./-file09: Non-ISO extended-ASCII text, with no line terminators
```

El único archivo de texto plano válido es `./-file07` (`ASCII text`).

### 3. Explotación
Leemos `./-file07` conservando el prefijo de ruta relativa `./`:

```bash
bandit4@bandit:~/inhere$ cat ./-file07
********
```

### 4. Lección del Nivel

`file` identifica el tipo real del contenido (ASCII/texto frente a datos binarios) y `./` protege al comando frente a nombres de archivo que empiezan por `-`.

<br>

---

<div id="nivel-5"></div>

## Nivel 5 → 6

**Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en algún archivo dentro del directorio `inhere` y cumple con todas estas propiedades:
 - legible por humanos (*human-readable*)
 - tamaño de `1033` bytes
 - no ejecutable (*not executable*)

### 1. Búsqueda de Archivos

Al iniciar sesión como `bandit5`, utilizamos `find` desde el directorio actual para localizar archivos regulares (`-type f`) que no tengan permisos de ejecución (`! -executable`) y pesen exactamente 1033 bytes (`-size 1033c`):

```bash
bandit5@bandit:~$ find . -type f ! -executable -size 1033c
./inhere/maybehere07/.file2
```

### 2. Lectura y Limpieza de Salida
Leemos el archivo oculto `./inhere/maybehere07/.file2` mediante `cat` y encadenamos `xargs` al final para limpiar los espacios en blanco sobrantes al final de la salida:

```bash
bandit5@bandit:~$ cat ./inhere/maybehere07/.file2 | xargs
********
```

### 3. Lección del Nivel

Combinar `-type f`, `-size` y `! -executable` acota universos grandes de archivos en segundos sin abrirlos uno por uno.

<br>

---

<div id="nivel-6"></div>

## Nivel 6 → 7

**Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en algún lugar del servidor y cumple con todas estas propiedades:
 - propiedad del usuario `bandit7`
 - propiedad del grupo `bandit6`
 - tamaño de `33` bytes

### 1. Búsqueda Global en el Sistema de Archivos

Al iniciar sesión como `bandit6`, buscamos en todo el sistema de archivos (`/`) un archivo regular (`-type f`) que pertenezca al usuario `bandit7` (`-user bandit7`), al grupo `bandit6` (`-group bandit6`) y tenga exactamente 33 bytes (`-size 33c`). Redirigimos `stderr` (`2>/dev/null`) para descartar los mensajes de *Permission denied* al recorrer directorios restringidos:

```bash
bandit6@bandit:~$ find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
/var/lib/dpkg/info/bandit7.password
```

### 2. Lectura y Obtención de la Contraseña
Leemos el archivo localizado en `/var/lib/dpkg/info/bandit7.password` con `cat` para obtener la credencial del siguiente nivel:

```bash
bandit6@bandit:~$ cat /var/lib/dpkg/info/bandit7.password
********
```

### 3. Lección del Nivel

Conocer los descriptores estándar (`0=stdin`, `1=stdout`, `2=stderr`) permite limpiar búsquedas globales sobre `/` sin perder la coincidencia entre mensajes de error.

<br>

---

<div id="nivel-7"></div>

## Nivel 7 → 8

**Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en el archivo `data.txt` junto a la palabra `millionth`.

### 1. Reconocimiento

Al iniciar sesión como `bandit7` y listar el directorio *home* con `ls -la`, encontramos un archivo bastante grande llamado `data.txt` (`4184396` bytes, ~4.1 MB) perteneciente al usuario `bandit8` y al grupo `bandit7` con permisos `-rw-r-----`:

```bash
bandit7@bandit:~$ ls -la
-rw-r-----   1 bandit8 bandit7 4184396 Oct 25 13:37 data.txt
```

### 2. Filtrado y Extracción de la Contraseña
Dado que `data.txt` supera los 4 MB, filtramos únicamente la línea que contiene la palabra `millionth` mediante `grep` (o directamente `grep millionth data.txt`):

* **Opción 1 (búsqueda directa de la línea):**

```bash
bandit7@bandit:~$ cat data.txt | grep millionth
millionth	********
```

* **Opción 2 (búsqueda directa con grep):**

```bash
bandit7@bandit:~$ grep -w "millionth" data.txt
millionth	********
```

### 3. Lección del Nivel

Usar `-w` en `grep` mejora la precisión al buscar identificadores exactos en archivos grandes o logs con ruido.

<br>

---

<div id="nivel-8"></div>

## Nivel 8 → 9

**Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en el archivo `data.txt` y es la única línea de texto que aparece una sola vez.

### 1. Reconocimiento

Al iniciar sesión como `bandit8` y listar el directorio *home* con `ls -la`, encontramos el archivo `data.txt` (`33033` bytes) perteneciente al usuario `bandit9` y al grupo `bandit8` con permisos `-rw-r-----`:

```bash
bandit8@bandit:~$ ls -la
-rw-r-----   1 bandit9 bandit8 33033 Oct 25 13:37 data.txt
```

### 2. Ordenamiento y Extracción de la Línea Única
El comando `uniq` solo detecta líneas duplicadas consecutivas, por lo que primero ordenamos el contenido de `data.txt` con `sort` y luego usamos `uniq -u` (*unique*) para imprimir únicamente las líneas que no se repiten:

```bash
bandit8@bandit:~$ sort data.txt | uniq -u
********
```

### 3. Lección del Nivel

`uniq -u` exige entrada ordenada previamente; encadenar `sort | uniq -u` es el patrón estándar en terminal.

<br>

---

<div id="nivel-9"></div>

## Nivel 9 → 10

**Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en el archivo `data.txt` dentro de una de las pocas cadenas legibles por humanos (*human-readable*), precedida por varios caracteres `=`.

### 1. Reconocimiento

Al iniciar sesión como `bandit9` y listar el directorio *home* con `ls -la`, encontramos el archivo `data.txt` (`19382` bytes) perteneciente a `bandit10` y al grupo `bandit9`. Al verificar su tipo con `file`, comprobamos que es un archivo binario (`data`), por lo que no conviene leerlo directamente con `cat`:

```bash
bandit9@bandit:~$ ls -la
-rw-r-----   1 bandit10 bandit9 19382 Oct 25 13:36 data.txt
bandit9@bandit:~$ file data.txt
data.txt: data
```

### 2. Extracción de Cadenas Legibles y Obtención de la Contraseña
Utilizamos `strings` para extraer las secuencias de caracteres imprimibles dentro del binario `data.txt` y filtramos con `grep ===` aquellas precedidas por `=`:

* **Opción 1 (inspección de las líneas candidatas):**
```bash
bandit9@bandit:~$ strings data.txt | grep ===
========== the
========== password
========== is
========== ********
```

* **Opción 2 (aislando directamente el último campo de la última coincidencia):**
Tomamos la última línea con `tail -n 1` y usamos `awk 'NF{print $NF}'` para imprimir únicamente el último campo no vacío (la contraseña):

```bash
bandit9@bandit:~$ strings data.txt | grep === | tail -n 1 | awk 'NF{print $NF}'
********
```

### 3. Lección del Nivel

`strings` permite recuperar texto útil de archivos mezclados con ruido binario o cabeceras no imprimibles sin corromper la terminal.

<br>

---

<div id="nivel-10"></div>

## Nivel 10 → 11

**Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en el archivo `data.txt`, que contiene datos codificados en <a href="{{ _018_codificacion_b64.url }}">Base64</a>.

### 1. Reconocimiento y Explotación

Al iniciar sesión como `bandit10` y listar el directorio *home* con `ls -la`, encontramos el archivo `data.txt` (`69` bytes) perteneciente al usuario `bandit11` y al grupo `bandit10`. Al inspeccionar su contenido con `cat`, observamos una cadena alfanumérica terminada en `==`, patrón característico de **Base64**:

```bash
bandit10@bandit:~$ ls -la
-rw-r-----   1 bandit11 bandit10   69 Oct 25 13:37 data.txt
bandit10@bandit:~$ cat data.txt
VGhlIHBhc3N3b3JkIGlzIHBZZk9ZNkh3VXNEajVyTDlVdnloVTdNQ212OHZONVJvCg==
```

### 2. Decodificación y Obtención de la Contraseña
Pasamos el contenido de `data.txt` a `base64 -d` (*decode*) para revelar el texto plano y obtener la credencial del siguiente nivel:

```bash
bandit10@bandit:~$ cat data.txt | base64 -d
The password is ********
```

### 3. Lección del Nivel

Reconocer codificaciones estándar (como Base64) evita confundir formatos de representación o transporte con cifrado real.

<br>

---

## Resumen Rápido y Cierre

| Comando / Patrón | Uso principal |
| :--- | :--- |
| `cat ./-` / `"..."` | Nombres especiales o con espacios |
| `find ... 2>/dev/null` | Búsqueda por atributos sin ruido en `stderr` |
| `sort \| uniq -u` | Ordenar y aislar líneas únicas |
| `strings` / `base64 -d` | Recuperar texto legible y decodificar |

Con los fundamentos cerrados en este bloque, el siguiente paso natural es la entrega **<a href="{{ _034_otw_bandit_11_20.url }}">Bandit (Niveles 11 → 20)</a>** para cubrir codificaciones, compresión encadenada y sockets.
