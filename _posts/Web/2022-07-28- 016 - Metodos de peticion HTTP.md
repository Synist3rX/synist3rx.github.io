---
title: Métodos de petición HTTP
category: Web
tags: HTTP Web Protocolos API
date: 2022-07-28 21:00
published: true
page_id: 16
---

### ¿Qué es el HTTP?

**HTTP** (*Hypertext Transfer Protocol* o **Protocolo de Transferencia de Hipertexto**) es un protocolo de aplicación que define el formato de las peticiones y respuestas entre clientes y servidores. Los clientes pueden ser navegadores, aplicaciones móviles, scripts o robots.

HTTP permite intercambiar recursos como texto, imágenes, vídeos, hojas de estilo y scripts. En sitios modernos, el tráfico normalmente usa HTTPS, la versión protegida por TLS.

HTTP ha evolucionado desde HTTP/1.0 y HTTP/1.1 hasta HTTP/2 y HTTP/3. HTTP/2 permite multiplexar varias solicitudes sobre una conexión; HTTP/3 utiliza QUIC sobre UDP.

### Métodos HTTP

HTTP define métodos de petición para indicar la operación que se desea realizar sobre un recurso. Los métodos también se conocen como *HTTP verbs*.

### GET

El método **GET** solicita una representación de un recurso. Debe utilizarse para recuperar datos sin modificar el estado del servidor.

### HEAD

El método **HEAD** solicita las mismas cabeceras que una petición `GET`, pero sin el cuerpo de la respuesta.

### POST

El método **POST** envía datos a un recurso. Suele utilizarse para crear recursos o ejecutar operaciones que producen efectos secundarios.

### PUT

El método **PUT** reemplaza el recurso indicado por la carga útil. Si el recurso no existe, puede crearlo según la implementación.

### DELETE

El método **DELETE** solicita eliminar un recurso.

### CONNECT

El método **CONNECT** establece un túnel hacia el servidor identificado por el recurso.

### OPTIONS

El método **OPTIONS** describe las opciones de comunicación disponibles para el recurso.

### TRACE

El método **TRACE** devuelve la solicitud recibida para diagnosticar la ruta hasta el servidor. Puede estar deshabilitado por razones de seguridad.

### PATCH

El método **PATCH** aplica modificaciones parciales a un recurso.
