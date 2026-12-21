---
title: ¿Qué es el Flujo de Datos Alternativo (ADS)?
category: Informática
tags: [Windows, ADS, PowerShell, CMD, Sistemas Operativos]
date: 2023-05-06 21:00
show_words: 44
published: true
page_id: 22
---

Los **flujos alternativos de datos** (*Alternate Data Streams* o **ADS**) son una característica de NTFS que permite asociar datos adicionales a un archivo. Estos datos se almacenan dentro del archivo, no como un archivo independiente.

Es posible ver los *ADS* en Windows con los comandos:

CMD: `dir /r`

PowerShell: `Get-Item .\file.etc -Stream *`

También es posible crear uno (con notepad) o abrirlo y mirar su contenido con los siguientes comandos:

CMD: `notepad "file.etc:stream_name"`

Ejemplo: `notepad "master.zip:Zone.Identifier"`

PowerShell: `Get-Content .\file.etc -Stream Zone.Identifier`

También deben saber que los *ADS* solo existirán en un Disco con formato *NTFS*.

Crear un ADS no modifica el contenido de la secuencia principal, pero sí puede aumentar el tamaño del archivo y afectar a sus metadatos. Los ADS pueden perderse al copiar el archivo a otro sistema de archivos que no soporte esta característica.

<div id="Archivos-ADS"></div>

## Archivos con flujos alternativos de datos

Esto solo funciona en una unidad con formato **NTFS**. Tiene sus limitaciones, es importante resaltar que estas capas ocultas de texto no son posibles de compartir al sacar el archivo del disco duro. Estas capas no son más que flujos de datos que apuntan al mismo archivo.

<img class="general-img" src="/assets/images/028/alternate_data_streams_ADS.png" width="300" align="right">
Desde Windows 2000, NTFS admite **flujos alternativos de datos**. Un ADS se identifica mediante el nombre del archivo seguido de dos puntos y el nombre del flujo, por ejemplo `archivo.txt:stream`.

Los ADS no son una forma segura de ocultar información. Herramientas administrativas y de seguridad pueden enumerarlos, y su uso puede ser detectado por antivirus y sistemas de monitoreo.

<div id="Archivos-y-Clusters"></div>

### Archivos y clústeres

Un archivo es una unidad de datos en el sistema de archivos a la que un usuario puede acceder y administrar. Un archivo debe tener un nombre único en su directorio.
Consiste en una o más **secuencias de bytes** que contienen un conjunto de datos relacionados, más un conjunto de atributos (también llamados propiedades) que describen el archivo o los datos dentro del archivo. El tiempo de creación de un archivo es un ejemplo de un atributo de archivo.

Cuando se crea un archivo, se crea una secuencia predeterminada sin nombre para almacenar todos los datos escritos en el archivo mientras está abierto.
También puede crear secuencias adicionales dentro del archivo. Estas secuencias adicionales se denominan **secuencias alternativas**.

Los atributos de archivo no se almacenan en las secuencias de datos con los datos del archivo, sino que se almacenan en otro lugar y son administrados por el sistema operativo.

Todos los datos del sistema de archivos, incluidos el código de arranque del sistema y los directorios, son almacenados por el sistema de archivos **NTFS** en archivos. Otros sistemas de archivos almacenan esta información en regiones de disco externas al sistema de archivos.
Una ventaja de almacenar esta información en archivos es que Windows puede localizar, acceder y mantener la información fácilmente. Otras ventajas son que cada uno de estos archivos puede estar protegido por un descriptor de seguridad y, en el caso de daños parciales en el disco, pueden reubicarse rápidamente en una parte más segura del disco.

La unidad de almacenamiento fundamental de NTFS es el clúster, que es un **grupo de sectores**.
Esto permite que el sistema de archivos optimice la administración de los datos del disco independientemente del tamaño del sector del disco establecido por el controlador de disco de hardware. Si el disco a administrar es grande y grandes cantidades de datos se mueven y organizan en una sola operación, el administrador puede ajustar el tamaño del clúster para acomodar esto.

<div id="Crear-Archivo-con-ADS"></div>

## ¿Cómo crear un archivo de texto con flujos alternativos?

Probemos con un archivo de texto.

Podemos crear o acceder a un flujo alternativo con Notepad mediante: `notepad file.txt:ads_name`.
Podemos crear tantos como queramos y acceder a ellos utilizando el nombre asignado al *ADS*.

<img class="general-img" src="/assets/images/028/hidden_section.png" width="240" align="right">
Si abrimos el archivo normalmente, el contenido del ADS no aparecerá. Podemos escribir datos en la secuencia principal y mantener otro contenido independiente en el ADS.
Pueden hacerse tantas capas como queramos, lo importante es que se llamen diferente.

<img class="general-img" src="/assets/images/028/command_dir-r.png" width="270" align="right">
Si el archivo tiene espacios en el nombre, debe escribirse entre comillas. El comando `dir /r` permite enumerar los ADS asociados a los archivos. Los nombres aparecen con la terminación `:$DATA`.

Los ADS pueden asociarse a archivos con distintas extensiones, no solo a archivos `.txt`. Su uso debe evaluarse con cuidado porque puede afectar a copias, respaldos, escaneo antivirus y análisis forense.
