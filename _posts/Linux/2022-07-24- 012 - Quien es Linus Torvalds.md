---
title: ¿Quién es Linus Torvalds?
category: Linux
tags: [Linus Torvalds, Linux, Historia, Sistemas Operativos]
date: 2022-07-24 21:00
published: true
page_id: 12
---

{% assign _008_unix = site.posts | where: "page_id", 8 | first %}
{% assign _009_gnu = site.posts | where: "page_id", 9 | first %}
{% assign _010_gnu_linux = site.posts | where: "page_id", 10 | first %}
{% assign _011_minix = site.posts | where: "page_id", 11 | first %}

**Linus Benedict Torvalds** (Helsinki, Finlandia, 28 de diciembre de 1969) es un ingeniero de software finlandés-estadounidense. Es conocido por crear y mantener el kernel <a href="{{ _010_gnu_linux.url }}">Linux</a>. También desarrolló Git.

### Creación de Linux

En Finlandia, *Linus Torvalds*, por entonces estudiante de Ciencias de la Computación de la *Universidad de Helsinki*, decidió realizar la entonces cuantiosa inversión de 3500 dólares estadounidenses para adquirir un nuevo ordenador con el *microprocesador 80386* de *Intel*, el cual funcionaba a *33 MHz* y tenía 4 MB de memoria *RAM*. El pago lo realizaría a plazos, pues no disponía de tal cantidad de dinero en efectivo.

Normalmente, este ordenador lo usaba para tener acceso por línea telefónica a la red informática de su Universidad, pero debido a que no le gustaba el sistema operativo con el cual trabajaba, denominado *Minix*, decidió crear uno él mismo. Inicialmente escribió un programa de bajo nivel que no utilizaba el kernel de MINIX. En sus primeros intentos consiguió arrancar el ordenador y ejecutar dos procesos que mostraban *“AAAAABBBBB”*.

La siguiente necesidad que tuvo fue la de poder descargar y subir archivos de su universidad, pero para implementar esta funcionalidad en el software emulador era necesario crear un controlador de disco. Así que después de un trabajo continuo y duro, creó un controlador compatible con el sistema de archivos de *Minix*. En ese momento, se percató de que estaba creando algo más que un simple emulador de terminal, así que, emprendió la tarea de crear un sistema operativo partiendo de cero. Sin embargo, ante la opción de quedarse con el núcleo inacabado, decidió compartirlo. *"Mis razones para lanzar Linux fueron bastante egoístas"*, declaró, *"no quería el dolor de cabeza de tratar de lidiar con partes del sistema operativo que veía como una mierda. Quería ayuda"*.

Torvalds llamó inicialmente *Linux* a su proyecto y también consideró el nombre *Freax*. Ari Lemmke, quien administraba el servidor FTP, eligió el nombre `Linux` para el directorio de descarga.

Después de anunciar el 25 de agosto de 1991 su intención de seguir desarrollando su sistema para construir un reemplazo de *Minix*, el 17 de septiembre sube al servidor de *FTP* proporcionado por su universidad la versión 0.01 de *Linux* con 10 000 líneas de código. A partir de ese momento *Linux* empezó a evolucionar rápidamente.
