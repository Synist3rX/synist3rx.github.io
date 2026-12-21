---
title: "Sistemas Operativos: La Familia Unix"
category: Linux
tags: [Unix, Linux, Sistemas Operativos, Historia]
date: 2022-07-25 21:00
published: true
page_id: 13
---

{% assign _004_richard_stallman = site.posts | where: "page_id", 4 | first %}
{% assign _007_tipos_licencias_software_libre = site.posts | where: "page_id", 7 | first %}
{% assign _008_unix = site.posts | where: "page_id", 8 | first %}
{% assign _009_gnu = site.posts | where: "page_id", 9 | first %}
{% assign _010_gnu_linux = site.posts | where: "page_id", 10 | first %}
{% assign _012_linus_torvalds = site.posts | where: "page_id", 12 | first %}

*Windows de Microsoft* y *macOS de Apple*, son quizás los sistemas operativos más conocidos. Pero no son los únicos.

<div id="Unix"></div>

### UNIX

El sistema operativo <a href="{{ _008_unix.url }}">UNIX</a> fue creado por los laboratorios Bell de *AT&T* en 1969 y es un *SO* multiusuario y multitarea, que corre en diferentes computadoras, desde *supercomputadoras*, *Mainframes*, *Minicomputadoras*, computadoras personales y estaciones de trabajo.

<div id="GNU"></div>

### GNU

<a href="{{ _009_gnu.url }}">GNU</a> se inició en 1983 por <a href="{{ _004_richard_stallman.url }}">Richard Stallman</a>. Tiene como objetivo el desarrollo de un sistema operativo Unix completo y compuesto enteramente de Software libre.

<div id="GNU Hurd"></div>

### GNU Hurd

GNU tenía su propio proyecto de kernel, llamado **Hurd**. Su desarrollo avanzó más lentamente que el de Linux.

<div id="GNU Linux"></div>

### GNU/Linux

A principios de los años 90, <a href="{{ _012_linus_torvalds.url }}">Linus Torvalds</a> comenzó a escribir un sistema operativo que pudiera ejecutarse en un computador personal de la época. Al mismo tiempo, ya se desarrollaba otro proyecto con la intención de crear un sistema operativo tipo *Unix* gratuito: el proyecto *GNU*. Este proyecto tenía muchas herramientas listas, pero faltaba el núcleo del sistema. Fue cuestión de tiempo para que el núcleo Linux se distribuyera junto con las herramientas GNU, dando lugar a lo que hoy conocemos como <a href="{{ _010_gnu_linux.url }}">GNU/Linux</a> o simplemente *Linux*, un sistema operativo libre de la familia *Unix*.

GNU/Linux describe la combinación del kernel Linux con las herramientas y programas del proyecto GNU.

La GPL garantiza libertades de uso, modificación y redistribución. Linux y las herramientas GNU reciben contribuciones de personas y organizaciones de todo el mundo.

<div id="BSD"></div>

### BSD

A finales de los años 70, la Universidad de California desarrolló BSD (*Berkeley Software Distribution*). FreeBSD fue publicado por primera vez en 1993.

FreeBSD desarrolla el kernel, las herramientas y la documentación como un sistema integrado. Su licencia permisiva permite utilizar código BSD en productos comerciales.

*"A diferencia de otros, con Unix tienes libertad para elegir cómo quieres que se vea tu sistema."*

<div id="AIX"></div>

### AIX

AIX es el sistema Unix desarrollado por IBM.

<div id="HP-UX"></div>

### HP-UX

HP-UX es el sistema Unix desarrollado y mantenido por Hewlett-Packard.

<div id="Irix"></div>

### Irix

IRIX fue el sistema Unix desarrollado por Silicon Graphics para plataformas MIPS.

<div id="Minix"></div>

### Minix

Este sistema es para *PC* y *VAX*. Se distribuye con los fuentes. Compatible con la versión 7.

<div id="System V"></div>

### System V

**System V** fue una línea de Unix desarrollada por AT&T que influyó en numerosos sistemas comerciales.

<div id="Solaris"></div>

### Solaris

Solaris es un sistema Unix derivado de System V, con aportaciones de BSD.

<div id="UnixWare"></div>

### UnixWare

UnixWare es un sistema Unix derivado de System V.

<div id="Xenix"></div>

### Xenix

Xenix fue un sistema Unix desarrollado inicialmente por Microsoft a partir de una licencia de AT&T.

<div id="Otros"></div>

### Otros Sistemas Operativos UNIX

*macOS* también es un sistema *Unix* al igual que *Android* (derivado de *Linux*) e *iOS* (derivado de *Mac OS X*).

<div id="GUI"></div>

### La Parte Gráfica

Un sistema *Unix* sólo incorpora el *núcleo*, las herramientas básicas y un intérprete de comandos. Este último es el programa que recibe instrucciones del usuario en forma de texto y las procesa, así que un sistema *Unix* estándar solo presenta una terminal de letricas, al mejor estilo del *DOS* de *Microsoft* en los años 80. Pero esto no quiere decir que un sistema Unix no pueda tener una interfaz gráfica. De hecho, ha tenido muchas.

El componente principal del sistema gráfico en *Unix* es el servidor *X*, desarrollado en el *MIT* en los años 80, que permite a las aplicaciones en *Unix* acceder a la pantalla, el teclado y el ratón. Pero siguiendo su filosofía, es otro componente adicional el que presenta las ventanas y menús que conocemos: el gestor de ventanas. Funciones como: mover, minimizar o cambiar el tamaño de una ventana son responsabilidad de este componente.

Por otra parte, un ambiente de escritorio es otro componente que incluye un gestor de ventanas, explorador de archivos, reproductores multimedia, fondos de escritorio, protectores de pantalla y menús de aplicaciones, entre otras.
Existen varios entornos de escritorio, entre los primeros que existieron están *TWM* y *CDE*. Luego, aparecieron unos más modernos como *Gnome* y *KDE* y, actualmente, contamos con *MATE* y *Unity*.