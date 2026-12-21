---
title: ¿Qué es la Memoria Caché?
category: Informática
tags: Caché Rendimiento Informática
date: 2023-04-22 21:00
published: true
page_id: 20
---

La **memoria caché** es una capa de almacenamiento temporal que guarda datos o resultados utilizados con frecuencia. Su objetivo es reducir el tiempo de acceso respecto a una memoria o recurso más lento.

La caché de CPU se encuentra cerca del procesador y suele organizarse en niveles: **L1**, **L2** y **L3**. La L1 es la más rápida y pequeña; la L3 es más lenta y grande, pero sigue siendo más rápida que la RAM.

Cuando la CPU necesita datos, primero busca una copia en la caché. Si la encuentra, se produce un **acierto de caché** (*cache hit*). Si no está, se produce un **fallo de caché** (*cache miss*) y la CPU debe obtenerla del siguiente nivel de caché o de la RAM.

La **caché software** puede almacenar datos calculados o copias obtenidas desde un recurso más lento. Por ejemplo, el navegador guarda recursos web en memoria o disco para reutilizar imágenes, scripts y hojas de estilo sin volver a descargarlos.

Los datos almacenados pueden ser el resultado de un cálculo anterior o una copia de otro lugar. Una caché funciona mejor cuando las solicitudes futuras reutilizan datos recientes o cercanos. Este comportamiento se conoce como localidad temporal y espacial.

### Tipos principales de caché

* **Caché de CPU**: almacena instrucciones y datos próximos al procesador. Se organiza normalmente en niveles L1, L2 y L3.

* **Caché de disco**: utiliza memoria RAM para guardar datos recientemente leídos o escritos. Puede reducir el acceso al disco, aunque debe sincronizarse correctamente para evitar perder datos en caso de fallo.

* **Caché web**: guarda respuestas HTTP para reducir ancho de banda, carga del servidor y tiempo de respuesta. Puede ser privada, como la del navegador; compartida, como la de un proxy; o estar integrada en el servidor de origen.
 
Existe una relación entre tamaño, velocidad y costo. Las memorias más rápidas suelen ser pequeñas y caras, mientras que las más grandes y económicas tienen mayor latencia.

Una caché puede mejorar tanto la latencia como el ancho de banda:

* **Latencia**: es el tiempo necesario para obtener un dato. Una caché cercana al procesador reduce este tiempo. La obtención previa (*prefetching*) puede anticipar futuras lecturas, aunque puede desperdiciar ancho de banda si las predicciones fallan.

* **Ancho de banda**: una caché permite leer bloques mayores y reducir solicitudes pequeñas. Esto mejora el rendimiento del recurso subyacente y evita repetir operaciones costosas.

Etimológicamente la palabra procede del inglés cache (escondite secreto para guardar mercancías, habitualmente de contrabando), y esta a su vez del francés cache, (escondido u oculto).
