---
title: Tipos de Licencias de Software Libre
category: Software Libre
tags: [Software Libre, Licencias, Open Source]
date: 2022-07-19 21:00
published: true
page_id: 7
---

{% assign _008_unix = site.posts | where: "page_id", 8 | first %}
{% assign _010_gnu_linux = site.posts | where: "page_id", 10 | first %}

Las **licencias de software libre** conceden las cuatro libertades esenciales. Algunas son permisivas y otras aplican copyleft.

<br>
**Tipos de Licencias:**
* <a href="#No Protegido con Copyleft">Licencias permisivas</a>
* <a href="#Protegidas con Copyleft">Licencias con copyleft</a>
* <a href="#GNU LGPL">GNU LGPL</a>
* <a href="#BSD">BSD</a>
* <a href="#MPL">MPL</a>
* <a href="#Debian">Debian</a>
* <a href="#Open Source Initiative">Open Source Initiative</a>
* <a href="#X Windows System">X Windows System</a>

<div id="No Protegido con Copyleft"></div>

### Licencias permisivas

Las licencias permisivas permiten usar, modificar y redistribuir el código, incluso dentro de productos privativos. Suelen exigir mantener avisos de autoría y la licencia original.

<div id="Protegidas con Copyleft"></div>

### Licencias con copyleft

El copyleft utiliza el derecho de autor para exigir que las copias y trabajos derivados mantengan las mismas libertades. El alcance depende de la licencia: la GPL aplica el copyleft al código combinado y distribuido según sus términos.

<div id="GNU LGPL"></div>

### GNU LGPL

La GNU Lesser General Public License permite enlazar una biblioteca con software que no sea libre. Las modificaciones de la biblioteca deben seguir los términos de la LGPL.

<div id="BSD"></div>

### Licencia BSD

Las licencias BSD son permisivas y permiten usar, modificar y distribuir el código, incluso en productos privativos. Normalmente exigen conservar avisos de copyright y licencia.

<div id="MPL"></div>

### Mozilla Public License

La Mozilla Public License aplica copyleft a los archivos modificados, pero permite combinar ese código con archivos bajo otras licencias.

<div id="Debian"></div>

### Debian Free Software Guidelines

Las Debian Free Software Guidelines (DFSG) son criterios para determinar si una licencia permite distribuir software libre. No son una licencia específica.

<div id="Open Source Initiative"></div>

### Open Source Initiative

La Open Source Initiative (OSI) mantiene la definición de código abierto y aprueba licencias que cumplen sus criterios. Código abierto y software libre tienen objetivos relacionados, pero no todas las licencias se describen exactamente igual por ambas comunidades.

<div id="X Windows System"></div>

### Licencia de Software de x.org (X Windows System)

La licencia MIT/X11 es permisiva y se utiliza ampliamente en sistemas <a href="{{ _010_gnu_linux.url }}">Linux</a> y <a href="{{ _008_unix.url }}">Unix</a>. Permite usar, modificar y redistribuir el código, incluso en productos privativos.

Las categorías como freeware, donationware, shareware, OEM, retail y volumen describen modelos de distribución o venta, no licencias de software libre. Un programa puede ser gratuito y seguir siendo privativo.
