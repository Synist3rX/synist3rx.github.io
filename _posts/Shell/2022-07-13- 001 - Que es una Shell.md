---
title: ¿Qué es una Shell?
category: Shell
tags: [Shell, Linux, Sistemas Operativos]
date: 2022-07-13 21:00
published: true
page_id: 1
---

{% assign _002_origenes_shell = site.posts | where: "page_id", 2 | first %}
{% assign _010_gnu_linux = site.posts | where: "page_id", 10 | first %}

<div id="Shell"></div>
En informática, el **shell** (*intérprete de comandos*) es el programa que interpreta instrucciones y permite acceder a los servicios del sistema operativo.

Un shell suele trabajar mediante una <a href="#CLI">interfaz de línea de comandos</a> (<em>CLI</em>, <em>Command-Line Interface</em>). También existen interfaces gráficas (<em>GUI</em>) y de lenguaje natural (<em>NUI</em>), pero no todas se implementan mediante un shell.

Los shells son necesarios para invocar o ejecutar los distintos programas disponibles en la computadora. Un ejemplo de ello en Windows es `PowerShell`, en <a href="{{ _010_gnu_linux.url }}">GNU/Linux</a> es <a href="{{ _002_origenes_shell.url }}#Bash">Bash</a> y en macOS es <a href="{{ _002_origenes_shell.url }}#Zsh">Zsh</a> (también se puede utilizar en sistemas de GNU/Linux).

Para diferenciar tres conceptos relacionados:

- **Shell:** interpreta comandos y ejecuta programas.
- **Terminal:** programa que muestra una interfaz textual y recibe entradas del usuario.
- **CLI:** paradigma de interacción basado en texto.

Ejemplo: ejecución del comando `ls` en Bash para listar el contenido de un directorio.
```bash
root@synist3rx:~/category/shell# ls -l
```

Resultados:
```bash
total 1
-rw-r--r-- 1 synist3rx synist3rx 460 Jul 16 21:06 index.html
```

El shell no solo ejecuta programas. También:

- Expande variables y comodines.
- Gestiona tuberías (`|`) y redirecciones (`>`, `<`).
- Ejecuta archivos de script.
- Mantiene variables, funciones y el estado de la sesión.

Por ejemplo, esta tubería lista los archivos HTML y filtra las líneas que contienen `.html`:

```bash
ls -l | grep "\.html"
```

<div id="CLI"></div>
### ¿Qué es una Interfaz de línea de Comandos (CLI)?

La **interfaz de línea de comandos** (*command-line interface*) permite dar instrucciones a un programa o al sistema operativo mediante texto. Los conceptos de *CLI*, *shell* y *emulador de terminal* no son equivalentes: la CLI es el paradigma de interacción; el shell interpreta los comandos; el emulador de terminal muestra la interfaz textual.

Las CLI pueden usarse de forma interactiva, escribiendo instrucciones, o de forma automatizada mediante archivos de script.

Las CLI se utilizan en shells, lenguajes interpretados, gestores de bases de datos, clientes FTP y herramientas de ingeniería. Son especialmente frecuentes entre administradores de sistemas y desarrolladores que trabajan con sistemas Unix.

La contraparte de una CLI es la interfaz gráfica de usuario (*GUI*). Una GUI suele ser más fácil de aprender y permite visualizar acciones, pero no implica automáticamente menos funcionalidad ni mayor vulnerabilidad. La elección depende del tipo de tarea y de las preferencias del usuario.
