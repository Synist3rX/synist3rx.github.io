---
title: "OverTheWire: Bandit (Niveles 11 al 20)"
categories: Ciberseguridad Wargames
tags: [OverTheWire, Bandit, Linux, Writeup, Red Team, CLI]
date: 2026-12-24
published: true
page_id: 34
---

{% assign _028_escalada_privilegios = site.posts | where: "page_id", 28 | first %}
{% assign _032_otw_leviathan = site.posts | where: "page_id", 32 | first %}
{% assign _033_otw_bandit_0_10 = site.posts | where: "page_id", 33 | first %}
{% assign _035_otw_bandit_21_33 = site.posts | where: "page_id", 35 | first %}

## 🏴‍☠️ OverTheWire — Bandit (Niveles 11 al 20)

En la primera entrega (**<a href="{{ _033_otw_bandit_0_10.url }}">Bandit: Niveles 0 al 10</a>**) consolidamos las bases de la terminal en Linux. En este segundo bloque (`11 → 20`), el enfoque sube de nivel hacia la **transformación de datos** (ROT13, volcados hexadecimales y compresión encadenada), **comunicaciones por red** (SSH con clave privada, sockets TCP en texto plano, cifrado SSL/TLS y escaneo de puertos) y los primeros pasos con **binarios `setuid`**.

> **Nota sobre spoilers:** Las contraseñas reales de cada nivel se omiten o censuran (`********`) para centrar la guía en la metodología técnica y el uso de herramientas de consola.

### 📋 Ficha Técnica

| Atributo | Detalle |
| :--- | :--- |
| **Plataforma** | Linux (GNU/Linux CLI) |
| **Dificultad** | 1 / 10 |
| **Rango cubierto** | Niveles 11 → 20 (`bandit11` a `bandit20`) de 34 totales |
| **Servidor SSH** | `bandit.labs.overthewire.org` (Puerto `2220`) |
| **Ruta de contraseñas** | `/etc/bandit_pass/banditX` |
| **Enfoque** | ROT13, `xxd`, compresión recursiva, SSH con clave, TCP/TLS (`nc`, `ncat`), `nmap`, `diff` y `setuid` |
| **Nota de laboratorio** | Usar `/tmp` o `mktemp -d` para descompresiones y no ensuciar el *home* |

## Índice

* [Nivel 11 → 12](#nivel-11) — Cifrado clásico por sustitución (ROT13 con `tr`)
* [Nivel 12 → 13](#nivel-12) — Volcado hexadecimal (`xxd -r`) y descompresión encadenada
* [Nivel 13 → 14](#nivel-13) — Autenticación SSH mediante clave privada (`-i`)
* [Nivel 14 → 15](#nivel-14) — Envío de datos por socket TCP plano (`nc`)
* [Nivel 15 → 16](#nivel-15) — Conexión cifrada SSL/TLS (`ncat --ssl`)
* [Nivel 16 → 17](#nivel-16) — Escaneo de puertos con `nmap` y sondeo TLS
* [Nivel 17 → 18](#nivel-17) — Comparación de archivos línea por línea (`diff`)
* [Nivel 18 → 19](#nivel-18) — Evasión de cierre de sesión en `.bashrc`
* [Nivel 19 → 20](#nivel-19) — Abuso de binario `setuid` (`bandit20-do`)
* [Nivel 20 → 21](#nivel-20) — Callback TCP local con `suconnect`

<br>

---

<div id="nivel-11"></div>

## Nivel 11 → 12

**Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en el archivo `data.txt`, donde todas las letras minúsculas (`a-z`) y mayúsculas (`A-Z`) han sido rotadas 13 posiciones (cifrado **ROT13**).

### 1. Conexión y Reconocimiento

Al iniciar sesión como `bandit11` y listar el directorio *home* con `ls -la`, encontramos el archivo `data.txt` (`49` bytes) perteneciente a `bandit12` y al grupo `bandit11`. Al leerlo con `cat`, observamos un texto cifrado mediante sustitución monoalfabética de 13 posiciones (`ROT13`), donde los números y caracteres especiales permanecen sin rotar:

```bash
❯ sshpass -p '********' ssh bandit11@bandit.labs.overthewire.org -p 2220
bandit11@bandit:~$ ls -la
-rw-r-----   1 bandit12 bandit11   49 Oct 25 13:37 data.txt
bandit11@bandit:~$ cat data.txt
Gur cnffjbeq vf TEBbmJCB8DlA0zTewHxVQ0JPLxMvDkeA
```

### 2. Análisis y Explotación

Aplicamos `tr` (*translate*) mapeando `[a-zA-Z]` hacia `[n-za-mN-ZA-M]` para desplazar cada letra 13 posiciones en el alfabeto y revelar el texto plano (dado que ROT13 es simétrico, aplicar 13 posiciones invierte exactamente la rotación):

```bash
bandit11@bandit:~$ cat data.txt | tr '[a-zA-Z]' '[n-za-mN-ZA-M]'
The password is ********
```

### 3. Lección del Nivel

`tr` es la forma más rápida de aplicar sustituciones de caracteres directamente en consola sin recurrir a scripts externos. Al igual que Base64, ROT13 es ofuscación trivial y no ofrece confidencialidad real.

<br>

---

<div id="nivel-12"></div>

## Nivel 12 → 13

**Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en `data.txt`, un volcado hexadecimal (*hexdump*) de un archivo comprimido repetidas veces.

### 1. Conexión y Reconocimiento

Al iniciar sesión como `bandit12`, encontramos `data.txt`. Al inspeccionar su contenido, comprobamos que es un volcado hexadecimal generado con `xxd` (offsets a la izquierda, bytes en hexadecimal al centro y representación ASCII a la derecha):

```bash
bandit12@bandit:~$ ls -la
-rw-r-----   1 bandit13 bandit12 2646 Oct 25 13:37 data.txt
bandit12@bandit:~$ head -n 3 data.txt
00000000: 1f8b 0808 ff05 de6a 0203 6461 7461 322e  .......j..data2.
00000010: 6269 6e00 0149 02b6 fd42 5a68 3931 4159  bin..I...BZh91AY
00000020: 2653 59b8 b8d3 6700 001d 7fff ffde cfce  &SY...g.........
bandit12@bandit:~$ exit
```

### 2. Reversión del Hexdump y Descompresión Iterativa

Copiamos el volcado hexadecimal a un archivo local `data` y revertimos la representación hexadecimal a binario con `xxd -r`, utilizando `sponge` para escribir de forma segura sobre el mismo archivo sin truncarlo antes de leerlo. Al inspeccionar el resultado con `file`, identificamos el primer formato comprimido (`gzip`):

```bash
# Guardamos el volcado hexadecimal
❯ nano data
# Revertimos la representación hexadecimal
❯ cat data | xxd -r | sponge data
❯ file data
data: gzip compressed data, was "data2.bin", last modified: Sun Oct 25 13:37:03 2026, 
max compression, from Unix, original size modulo 2^32 585
```

Renombramos el archivo según su tipo real (`data.gz`), extraemos con `7z` (o con la herramienta nativa: `gzip -d`, `bzip2 -d`, `tar -xf`) y repetimos el ciclo `file` → renombrar/identificar → extraer hasta llegar al último archivo (`data9.bin`):

```bash
❯ mv data data.gz
❯ 7z l data.gz
❯ 7z x data.gz
❯ ls -la
❯ file data2.bin
data2.bin: bzip2 compressed data, block size = 900k
```

Al verificar que `data9.bin` es texto plano (`ASCII text`), lo leemos con `cat`:

```bash
❯ file data9.bin
data9.bin: ASCII text
❯ cat data9.bin
The password is ********
```

### 3. Lección del Nivel

En archivos comprimidos de forma anidada, `file` lee los *magic bytes* de cabecera y evita depender de extensiones falsas o ausentes. Además, `sponge` (del paquete `moreutils`) permite escribir en el mismo archivo que se está leyendo por tubería.

<br>

---

<div id="nivel-13"></div>

## Nivel 13 → 14

**Objetivo del nivel:** La contraseña para el siguiente nivel está en `/etc/bandit_pass/bandit14` y solo puede leerla `bandit14`. En lugar de contraseña, el nivel entrega una clave privada SSH.

### 1. Conexión y Reconocimiento

Al iniciar sesión como `bandit13`, encontramos `HINT` (`467` bytes) y `sshkey.private` (`2602` bytes), una clave privada en formato OpenSSH:

```bash
❯ sshpass -p '********' ssh bandit13@bandit.labs.overthewire.org -p 2220
bandit13@bandit:~$ ls -la
-rw-r-----   1 bandit14 bandit13  467 Oct 25 13:37 HINT
-rw-r-----   1 bandit14 bandit13 2602 Oct 25 13:37 sshkey.private
bandit13@bandit:~$ cat sshkey.private
-----BEGIN OPENSSH PRIVATE KEY-----
********
-----END OPENSSH PRIVATE KEY-----
bandit13@bandit:~$ exit
```

### 2. Preparación de la Clave y Autenticación con SSH

Guardamos la clave localmente y restringimos sus permisos con `chmod 600` (lectura/escritura únicamente para el propietario), requisito obligatorio de OpenSSH para evitar el error `UNPROTECTED PRIVATE KEY FILE`:

```bash
# Guardamos la clave RSA
❯ nano sshkey.private
# Restringimos los permisos
❯ chmod 600 sshkey.private
```

Nos autenticamos como `bandit14` usando `-i sshkey.private` para leer `/etc/bandit_pass/bandit14` (de forma interactiva o directa):

```bash
❯ ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220 cat /etc/bandit_pass/bandit14
********
```

### 3. Lección del Nivel

La autenticación SSH con clave privada es estándar en entornos reales; una clave sin *passphrase* que queda disponible para un usuario permite autenticarse como el destino sujeto a las opciones configuradas en `authorized_keys`.

<br>

---

<div id="nivel-14"></div>

## Nivel 14 → 15

**Objetivo del nivel:** Obtener la contraseña del siguiente nivel enviando la contraseña actual al puerto `30000` en `localhost`.

### 1. Conexión y Envío por Socket TCP

Al iniciar sesión como `bandit14`, abrimos una conexión TCP interactiva hacia `localhost:30000` con `nc` (*Netcat*) y enviamos la contraseña actual de `bandit14`:

```bash
bandit14@bandit:~$ nc localhost 30000
********
Correct!
********
```

### 2. Análisis y Obtención de la Contraseña

El servicio local que escucha en 127.0.0.1:30000 valida la contraseña de bandit14 recibida por el flujo TCP y, tras confirmar Correct!, devuelve directamente en la misma conexión la credencial correspondiente a bandit15.

### 3. Lección del Nivel

`nc` permite interactuar de forma directa con servicios de red TCP/UDP en texto plano, siendo una herramienta básica tanto para depuración como para pruebas de conectividad.

<br>

---

<div id="nivel-15"></div>

## Nivel 15 → 16

**Objetivo del nivel:** Enviar la contraseña actual al puerto `30001` en `localhost` utilizando cifrado **SSL/TLS**.

### 1. Conexión Cifrada y Envío de Credencial

A diferencia del nivel anterior (TCP plano), el puerto `30001` exige cifrado SSL/TLS. Usamos `ncat --ssl` para negociar la sesión cifrada y enviar la contraseña de `bandit15`:

```bash
bandit15@bandit:~$ ncat --ssl localhost 30001
********
Correct!
********
```
Al establecer el túnel SSL/TLS con `ncat --ssl` y enviar la credencial de `bandit15`, el servicio local valida el acceso, responde `Correct!` y devuelve la contraseña para `bandit16`.

### 2. `nc` vs. `ncat`

* **`nc` (*Netcat* clásico):** Herramienta tradicional de red para leer y escribir datos sobre conexiones TCP o UDP en texto plano. Aunque existen variantes (como *netcat-openbsd* o *GNU netcat*), el `nc` clásico no ofrece soporte nativo directo y uniforme para túneles SSL/TLS como bandera estándar de conexión cifrada.
* **`ncat` (suite *Nmap*):** Implementación moderna de Netcat que incorpora funciones avanzadas como cifrado SSL/TLS (`--ssl`), control de acceso por IP, *broker* de chat, *proxying* y autenticación. Permite conectarse directamente a servicios TLS sin envolver `nc` con otra herramienta.

### 3. Lección del nivel

Cuando un puerto habla TLS, un cliente de texto plano como `nc` no completa el *handshake*; `ncat --ssl` (o `openssl s_client`) resuelve el canal cifrado sin envoltorios externos.

<br>

---

<div id="nivel-16"></div>

## Nivel 16 → 17

**Objetivo del nivel:** Identificar qué puerto entre `31000` y `32000` en `localhost` habla SSL/TLS y devuelve las credenciales del siguiente nivel al enviarle la contraseña actual.

### 1. Escaneo de Puertos Abiertos con `nmap`

Escaneamos `localhost` en el rango `31000-32000` usando `--open` (solo puertos abiertos), `-T5` (temporizado agresivo), `-n` (sin resolución DNS) y `-p31000-32000`:

```bash
❯ sshpass -p '********' ssh bandit16@bandit.labs.overthewire.org -p 2220
bandit16@bandit:~$ nmap --open -T5 -n -p31000-32000 localhost
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-04 06:28 +0000
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00013s latency).
Other addresses for localhost (not scanned): ::1
Not shown: 996 closed tcp ports (conn-refused)
PORT      STATE SERVICE
31046/tcp open  unknown
31518/tcp open  unknown
31691/tcp open  unknown
31790/tcp open  unknown
31960/tcp open  unknown

Nmap done: 1 IP address (1 host up) scanned in 0.06 seconds
```

### 2. Sondeo SSL/TLS y Obtención de la Clave Privada SSH

Probamos conexión cifrada con `ncat --ssl` en los puertos abiertos. El puerto `31046/tcp` rechaza la negociación TLS (`Input/output error`), mientras que `31790/tcp` valida la contraseña y entrega la clave privada SSH de `bandit17`:

```bash
bandit16@bandit:~$ ncat --ssl localhost 31046
Ncat: Input/output error.
bandit16@bandit:~$ ncat --ssl localhost 31790
********
Correct!
-----BEGIN OPENSSH PRIVATE KEY-----
********
-----END OPENSSH PRIVATE KEY-----
```

### 3. Preparación de la Clave y Lectura de la Credencial

Guardamos la clave en `bandit17.key`, restringimos permisos con `chmod 600` y leemos `/etc/bandit_pass/bandit17`:

```bash
# Guardamos la Clave
❯ nano bandit17.key
# Restringimos Permisos
❯ chmod 600 bandit17.key
# Leemos la Contraseña de bandit17
❯ ssh -i bandit17.key bandit17@bandit.labs.overthewire.org -p 2220 cat /etc/bandit_pass/bandit17
********
```

### 4. Lección del Nivel

Combinar descubrimiento rápido de puertos (`nmap`) con pruebas dirigidas (`ncat --ssl`) permite aislar el único servicio legítimo dentro de un rango ruidoso en segundos.

<br>

---

<div id="nivel-17"></div>

## Nivel 17 → 18

**Objetivo del nivel:** Encontrar la única línea que cambió entre `passwords.old` y `passwords.new` (la línea nueva corresponde a `bandit18`).

### 1. Reconocimiento y Comparación con `diff`

Al iniciar sesión como `bandit17`, encontramos ambos archivos de `3300` bytes. Comparamos línea por línea con `diff`:

```bash
bandit17@bandit:~$ ls -la
-rw-r-----   1 bandit18 bandit17 3300 Oct 25 13:37 passwords.new
-rw-r-----   1 bandit18 bandit17 3300 Oct 25 13:37 passwords.old
bandit17@bandit:~$ diff passwords.old passwords.new
42c42
< pmTDnZLl0kLXTAU71zRbREj4tnzETcSP
---
> ********
```

La marca `42c42` indica que la línea 42 fue modificada (*changed*): `<` muestra el valor anterior en `passwords.old` y `>` el valor actualizado en `passwords.new`.

### 2. Lección del Nivel

`diff` ahorra tiempo y evita errores humanos al auditar cambios puntuales entre versiones de configuraciones, listas o credenciales.

<br>

---

<div id="nivel-18"></div>

## Nivel 18 → 19

**Objetivo del nivel:** Leer el archivo `readme` en el *home* de `bandit18` pese a que `.bashrc` cierra la sesión interactiva automáticamente.

### 1. Intento de Conexión Interactiva y Diagnóstico del Bloqueo

Al conectar de forma interactiva por SSH, `.bashrc` se ejecuta y expulsa la sesión mostrando `Byebye !`:

```bash
❯ sshpass -p '********' ssh bandit18@bandit.labs.overthewire.org -p 2220
...
Byebye !
Connection to bandit.labs.overthewire.org closed.
```

### 2. Ejecución Remota de Comandos y *shell* con `bash -p`

Cuando pasamos un comando directamente en la línea de `ssh` (en lugar de abrir una shell interactiva estándar que dispare el cierre de `.bashrc`), el servidor ejecuta el comando solicitado y devuelve la salida. Al listar el directorio home con `ls -la`, confirmamos que `readme` (*33 bytes*) y `.bashrc` (*3874 bytes*) pertenecen a `bandit19` y al grupo `bandit18`:

```bash
❯ sshpass -p '********' ssh bandit18@bandit.labs.overthewire.org -p 2220 ls -la
...
-rw-r-----   1 bandit19 bandit18 3874 Oct 25 13:37 .bashrc
-rw-r-----   1 bandit19 bandit18   33 Oct 25 13:37 readme
```

Para leer `readme` y obtener la contraseña de `bandit19`, podemos ejecutar `cat` directamente o solicitar una `bash` con la bandera `-p`:

* **Opción 1 (ejecución directa de `cat readme` vía SSH):**

```bash
❯ sshpass -p '********' ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme
********
```

* **Opción 2 (invocar `bash -p` para evitar archivos de inicio):** En `bash`, la opción `-p` activa el modo privileged (restricted/privileged mode): cuando se invoca con `-p` (o cuando el *effective UID/GID* no coincide con el real *UID/GID*), `bash` no lee `~/.bashrc` ni `ENV`, evitando que la instrucción de cierre colocada en `.bashrc` expulse la sesión al arrancar el shell:

```bash
❯ sshpass -p '********' ssh bandit18@bandit.labs.overthewire.org -p 2220 bash -p
cat readme
********
exit
```

### 3. Lección del nivel

Cuando una restricción vive únicamente en el perfil de inicio interactivo (`.bashrc`/`.profile`), ejecutar un comando remoto directo por SSH o invocar `bash -p` (modo privilegiado que omite `.bashrc` y `ENV`) suele esquivarla sin esfuerzo.

<br>

---

<div id="nivel-19"></div>

## Nivel 19 → 20

**Objetivo del nivel:** Utilizar el binario `setuid` ubicado en el directorio *home* para leer `/etc/bandit_pass/bandit20`.

### 1. Reconocimiento y Explotación del Binario `setuid`

Al iniciar sesión como `bandit19`, encontramos un binario de nombre `bandit20-do`, propiedad de `bandit20` y del grupo `bandit19`, con el bit **`setuid`** activo (`-rwsr-x---`, donde la `s` indica `setuid` + ejecución):

```bash
bandit19@bandit:~$ ls -la
-rwsr-x---   1 bandit20 bandit19 14880 Oct 25 13:37 bandit20-do
bandit19@bandit:~$ file bandit20-do
bandit20-do: setuid ELF 32-bit LSB executable, Intel i386, version 1 (SYSV), 
dynamically linked, interpreter /lib/ld-linux.so.2, 
BuildID[sha1]=263f71465a75a599f568ae40f1caca2a9e937892, 
for GNU/Linux 3.2.0, not stripped
```

### 2. Uso del Binario `setuid` y Lectura de la Contraseña

Ejecutamos `./bandit20-do` sin argumentos para consultar su mensaje de uso, verificamos el contexto de usuario efectivo con `./bandit20-do whoami` (que devuelve `bandit20` gracias al bit `setuid`) y leemos `/etc/bandit_pass/bandit20`:

```bash
bandit19@bandit:~$ ./bandit20-do
Run a command as another user.
  Example: ./bandit20-do whoami
bandit19@bandit:~$ ./bandit20-do whoami
bandit20
bandit19@bandit:~$ ./bandit20-do cat /etc/bandit_pass/bandit20
********
```

### 2. Lección del Nivel

Este reto introduce el mecanismo de elevación temporal por bit **`setuid`** (ejecución con el EUID del propietario del binario), un vector clave en **<a href="{{ _028_escalada_privilegios.url }}">Escalada de Privilegios en Linux</a>** y en **<a href="{{ _032_otw_leviathan.url }}">Leviathan</a>**.

<br>

---

<div id="nivel-20"></div>

## Nivel 20 → 21

**Objetivo del nivel:** Interactuar con el binario `setuid` `suconnect`, que se conecta a un puerto TCP local, lee una línea y, si coincide con la contraseña de `bandit20`, devuelve la contraseña de `bandit21`.

### 1. Reconocimiento del Binario `suconnect`

Al iniciar sesión como `bandit20`, encontramos `suconnect`, binario ELF 32-bit con bit **`setuid`** activo (`-rwsr-x---`) propiedad de `bandit21`. Al ejecutarlo sin argumentos muestra su sintaxis y comportamiento:

```bash
bandit20@bandit:~$ ls -la
-rwsr-x---   1 bandit21 bandit20 15604 Oct 25 13:37 suconnect
bandit20@bandit:~$ ./suconnect
Usage: ./suconnect <portnumber>
This program will connect to the given port on localhost using TCP. 
If it receives the correct password from the other side, the next 
password is transmitted back.
```

### 2. Interacción Con Dos Sesiones Simultáneas

Levantamos un *listener* TCP en la **Sesión (1)** con `nc -nlvp 4646` (sin DNS `-n`, detallado `-v`, escucha `-l` en puerto `-p 4646`) y ejecutamos `./suconnect 4646` en la **Sesión (2)**. Al enviar la contraseña de `bandit20` desde la Sesión (1), `suconnect` la valida y transmite la de `bandit21`:

```bash
# Sesión (1) - Listener TCP con Netcat
bandit20@bandit:~$ nc -nlvp 4646
Listening on 0.0.0.0 4646
Connection received on 127.0.0.1 57322
********
********
```

```bash
# Sesión (2) - Ejecución del binario setuid
bandit20@bandit:~$ ./suconnect 4646
Read: ********
Password matches, sending next password
```

### 3. Lección del nivel

Controlar un puerto local de escucha (con dos sesiones SSH o multiplexores como `tmux`/`screen`) permite responder *callbacks* TCP de binarios locales sin depender de servidores externos.

<br>

---

## Resumen rápido y cierre

| Comando / Patrón | Uso principal |
| :--- | :--- |
| `tr 'a-zA-Z' 'n-za-mN-ZA-M'` | Decodificar ROT13 |
| `xxd -r` / `sponge` / `file` | Revertir hex y detectar capas comprimidas |
| `ssh -i key` + `chmod 600` | Autenticación SSH con clave privada |
| `nc` / `ncat --ssl` | Sockets TCP en texto plano y cifrado SSL/TLS |
| `nmap --open -T5 -n -p...` | Escaneo rápido de puertos locales |
| `diff` | Comparar diferencias entre archivos |
| `ssh ... "cmd"` / `bash -p` | Evitar bloqueos en `.bashrc` |
| `./binario-setuid` | Ejecución con privilegios efectivos del propietario |

Con los retos de red, codificación, compresión encadenada y los primeros binarios `setuid` resueltos, el siguiente paso natural es cerrar la serie con **<a href="{{ _035_otw_bandit_21_33.url }}">Bandit (Niveles 21 → 33)</a>**, enfocado en *cron jobs*, fuerza bruta TCP, escapes de Vim/`more` y auditoría de repositorios Git.
