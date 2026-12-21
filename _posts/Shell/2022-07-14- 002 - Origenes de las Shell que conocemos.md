---
title: Orígenes de las Shell que conocemos
category: Shell
tags: [Shell, Linux, Historia, Sistemas Operativos]
date: 2022-07-14 21:00
published: true
page_id: 2
---

{% assign _008_unix = site.posts | where: "page_id", 8 | first %}
{% assign _009_gnu = site.posts | where: "page_id", 9 | first %}
{% assign _010_gnu_linux = site.posts | where: "page_id", 10 | first %}

<div id="Thompson"></div>
### La Primera Shell

El **Thompson shell** fue el primer shell de <a href="{{ _008_unix.url }}">Unix</a>. Fue escrito por **Ken Thompson** e incluido en la primera versión de Unix, publicada en 1971. Aunque era un intérprete sencillo y no estaba diseñado como lenguaje de scripts complejo, introdujo conceptos básicos que influyeron en los shells posteriores.

<div id="Bourne"></div>
### El reemplazo de la Thompson shell: Bourne shell

La **Bourne shell** (`sh`) incorporó control de procesos, redirección de entrada y salida, lectura de archivos y un lenguaje de comandos para escribir scripts. Fue el intérprete usado en las primeras versiones de Unix y se convirtió en un estándar de facto.

Fue desarrollada por *Stephen Bourne* en los Laboratorios Bell de AT&T. Apareció en UNIX Versión 7, publicada en 1979, donde era el intérprete predeterminado. Sustituyó al Thompson shell, cuyo ejecutable también se llamaba `sh`.

La mayoría de los sistemas tipo Unix incluyen un intérprete compatible con Bourne shell en `/bin/sh`. En algunos sistemas `/bin/sh` es una implementación de Bourne shell, mientras que en otros es un enlace a una implementación compatible, como Bash o Dash.

El estándar POSIX define una sintaxis y un conjunto de características comunes para los shells. Su lenguaje de comandos está basado en el de Korn shell, pero no obliga a que `/bin/sh` sea una instalación de Korn shell.

<div id="Ksh"></div>
### KornShell: el shell basado en Bourne shell

**KornShell** (`ksh`) fue desarrollado por *David Korn* en los Laboratorios Bell de AT&T. Su desarrollo comenzó en 1980 y fue presentado públicamente en 1983. Mantiene compatibilidad con Bourne shell y añade funciones interactivas inspiradas en C shell, además de una edición avanzada de la línea de comandos.

La principal ventaja de *ksh* sobre otros intérpretes de comandos tradicionales de *Unix*, es el uso como *lenguaje de programación*. Desde su concepción, se le agregaron gradualmente muchas capacidades.

<div id="Bash"></div>
### Bash: el shell del software libre

**GNU Bash** o simplemente **Bash** (*Bourne-again shell*) es un shell de Unix y un lenguaje de scripting escrito por *Brian Fox* para el sistema operativo <a href="{{ _009_gnu.url }}">GNU</a>. Fue creado como reemplazo de software libre de Bourne shell y apareció por primera vez en 1989.

Es el shell interactivo predeterminado en muchas distribuciones de <a href="{{ _010_gnu_linux.url }}">GNU/Linux</a>. También fue el shell predeterminado de macOS hasta Catalina (10.15), donde fue reemplazado por Zsh. Existen versiones para Windows y Android.

Bash puede ejecutar comandos de forma interactiva o leerlos desde un archivo de script. Incluye expansión de archivos, tuberías, sustitución de comandos, variables, funciones y estructuras de control. Mantiene compatibilidad con POSIX, pero añade extensiones propias.

El nombre del intérprete es un acrónimo de 'Bourne-again shell' (intérprete de órdenes Bourne, de nuevo), un juego de palabras con el nombre del intérprete Bourne que reemplaza y la noción de "nacer de nuevo" (born-again).

En 2014 se descubrió *Shellshock*, una vulnerabilidad que afectaba a varias versiones de Bash y permitía ejecutar comandos mediante variables de entorno manipuladas. La falla recibió atención internacional y fue corregida mediante actualizaciones de seguridad.

<div id="Zsh"></div>
### Z shell: potencia y personalización

**Z shell** (`zsh`) es un intérprete potente para sistemas tipo Unix, como BSD y <a href="{{ _010_gnu_linux.url }}">GNU/Linux</a>. Fue escrito por *Paul Falstad* en 1990, cuando era estudiante en la Universidad de Princeton.

Zsh se diseñó para el uso interactivo e incorpora funciones de Bash, ksh y tcsh, además de características propias. macOS Catalina, lanzada en octubre de 2019, adoptó Zsh como shell predeterminado, reemplazando a Bash.

El nombre `zsh` procede del nombre de inicio de sesión de Zhong Shao, profesor de Yale y entonces profesor asistente en Princeton. Falstad consideró que `zsh` era un buen nombre para el shell.