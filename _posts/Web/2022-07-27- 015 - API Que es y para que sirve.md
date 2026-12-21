---
title: "API: ¿Qué es y para qué sirve?"
category: Web
tags: API Web Desarrollo Arquitectura
date: 2022-07-27 21:00
published: true
page_id: 15
---

{% assign _014_json = site.posts | where: "page_id", 14 | first %}

Una **API** (*Application Programming Interface* o *Interfaz de Programación de Aplicaciones*) define cómo distintos componentes de software pueden comunicarse. Actúa como una interfaz: el cliente conoce las operaciones disponibles, pero no necesita conocer la implementación interna del servidor.

La arquitectura de las APIs suele explicarse en términos de cliente y servidor. El cliente envía una solicitud y el servidor procesa la operación y devuelve una respuesta.

<div id="Endpoint"></div>
### ¿Qué es un Endpoint?

Un **endpoint** es una URL de una API que recibe peticiones, por ejemplo `/users` o `/users/{id}/gallery`. Cada endpoint suele aceptar uno o varios métodos HTTP y devolver una respuesta.

Un **entrypoint** es el punto de entrada principal de una aplicación o sitio, por ejemplo `home.html`. No es equivalente a un endpoint: una página web puede mostrar datos obtenidos desde varios endpoints.

<div id="Tipos de API"></div>
### ¿Cómo funcionan las API?

Las APIs pueden implementar diferentes estilos de comunicación. Los más conocidos son SOAP, RPC, WebSocket y REST.

#### API de SOAP

Las APIs SOAP intercambian mensajes estructurados mediante XML. Suelen usar contratos formales como WSDL y pueden incluir características avanzadas de seguridad y transacciones.

#### API de RPC

Las APIs RPC permiten ejecutar una función remota como si fuera una función local. El cliente envía el nombre del procedimiento y sus argumentos; el servidor devuelve el resultado.

#### API de WebSocket

WebSocket establece una conexión bidireccional persistente entre cliente y servidor. Permite enviar mensajes en cualquier dirección sin abrir una nueva conexión para cada petición. Puede transportar <a href="{{ _014_json.url }}">JSON</a>, texto o datos binarios.

#### API de REST

Las APIs REST utilizan recursos identificados por URLs y métodos HTTP para representar operaciones. No son necesariamente más rápidas que WebSocket; se usan cuando el modelo petición-respuesta es suficiente.

<div id="API REST"></div>
### ¿Qué son las API REST?

**REST** significa *Representational State Transfer* o *Transferencia de Estado Representacional*. Es un estilo arquitectónico basado en recursos, representaciones y métodos HTTP como `GET`, `POST`, `PUT` y `DELETE`.

Una API REST suele ser sin estado: cada petición contiene la información necesaria para procesarla y el servidor no depende de una sesión creada por solicitudes anteriores. La respuesta puede usar <a href="{{ _014_json.url }}">JSON</a>, XML, texto o otro formato.

REST no es un protocolo ni un estándar único, sino un conjunto de restricciones arquitectónicas. Una API puede usar HTTP sin cumplir completamente el modelo REST.

Una API que sigue las restricciones REST se considera **RESTful**.
