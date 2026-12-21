---
title: ¿Qué es un Servidor Proxy?
category: Informática
tags: Proxy Redes Web Seguridad
date: 2023-04-15 21:00
published: true
page_id: 19
---

Un **servidor proxy** es un intermediario que recibe solicitudes de una parte y las transmite a otra. Puede actuar en nombre del cliente o del servidor, según el tipo de proxy.

Su uso principal es centralizar funciones como caché, filtrado, autenticación, registro, balanceo de carga y control de acceso. Sin embargo, un proxy no aumenta automáticamente la seguridad: también se convierte en un punto de confianza que puede observar, registrar o modificar el tráfico.

En una red empresarial, por ejemplo, un proxy puede impedir el acceso a sitios no autorizados, exigir autenticación y registrar las conexiones realizadas. En una aplicación pública, un proxy inverso puede proteger los servidores internos y distribuir las solicitudes entre varios backends.

<div id="Servidor-Proxy"></div>

## ¿Cómo funciona un servidor proxy?

En un proxy forward, el proceso básico es:

1. El cliente envía una solicitud al proxy.
2. El proxy valida la solicitud y aplica sus políticas.
3. El proxy conecta con el servidor de origen.
4. El servidor responde al proxy.
5. El proxy entrega la respuesta al cliente.

El servidor de origen observa la conexión procedente del proxy, no directamente la IP del cliente. Esta característica permite controlar, registrar y, en algunos casos, ocultar la identidad del cliente.

### Caché

Cuando el proxy recibe una solicitud, puede buscar una copia en su caché local. Si encuentra una copia, valida su vigencia con el servidor de origen mediante cabeceras como `If-Modified-Since` o `ETag`.

Si el contenido no cambió, el servidor responde `304 Not Modified`. Si la copia está desactualizada o no existe, el proxy obtiene el recurso, lo entrega al cliente y actualiza su caché.

La caché reduce el tráfico y el tiempo de respuesta, pero debe gestionar correctamente reglas de expiración, contenido dinámico, cookies y datos privados. Una configuración incorrecta puede entregar información de un usuario a otro.

<div id="Tipos-Proxies"></div>

## Diferentes tipos de proxies

La clasificación más importante distingue quién representa el proxy:

| Tipo | Representa | Uso principal |
|---|---|---|
| Proxy forward | Al cliente | Control de salida, filtrado y caché |
| Proxy inverso | Al servidor | Balanceo de carga, TLS y protección del backend |

Los proxies transparentes, anónimos y elite son variantes de proxy forward.

<div id="Proxy-Forward"></div>

### Proxy forward

El proxy forward recibe solicitudes de los clientes de una red y se conecta a Internet en su nombre. Puede requerir configuración explícita en el navegador o sistema operativo.

También puede funcionar como proxy HTTP, HTTPS, SOCKS o FTP. En HTTPS, el proxy normalmente solo observa la conexión y el destino; para inspeccionar el contenido cifrado necesita una interceptación TLS explícitamente configurada y una autoridad certificadora de confianza.

<div id="Proxy-Transparente"></div>

### Proxy transparente

Un proxy transparente intercepta el tráfico sin requerir configuración explícita en el cliente. Puede ocultar la IP original, reenviar la dirección mediante cabeceras como `X-Forwarded-For` o usar la IP del proxy como origen.

Se utiliza comúnmente para filtrado, caché y control de acceso. Ser transparente describe cómo se intercepta el tráfico, no implica anonimato.

<div id="Proxy-Anonimo"></div>

### Proxy anónimo

Un proxy anónimo oculta la dirección IP del cliente, pero puede revelar mediante sus respuestas que se está usando un proxy. El proveedor del proxy conoce la IP real y puede registrar la actividad, por lo que el anonimato no es absoluto.

<div id="Proxy-Elite"></div>

### Proxy elite

Un proxy elite oculta tanto la dirección IP del cliente como el hecho de que se está usando un proxy. Esto reduce la detección por parte del servidor de destino, pero no elimina el acceso del proveedor del proxy a la IP real ni garantiza privacidad frente a registros y análisis de tráfico.

<div id="Proxy-Inverso"></div>

### Proxy inverso

Un proxy inverso se coloca delante de uno o varios servidores web y representa al servidor, no al cliente. Los usuarios acceden al proxy, que reenvía las solicitudes al backend adecuado.

Puede ofrecer caché, terminación TLS, balanceo de carga, compresión y protección mediante un WAF. También evita que los servidores internos queden expuestos directamente a Internet, aunque no reemplaza a los cortafuegos ni a otras medidas de seguridad.

## Seguridad y privacidad

Un proxy puede mejorar el control de una red, pero introduce nuevos riesgos:

- Puede registrar URLs, usuarios, IPs y metadatos.
- Puede modificar respuestas o bloquear contenido.
- Puede capturar credenciales si se usa una interceptación TLS mal configurada.
- Puede convertirse en un único punto de fallo.
- Un proveedor no confiable puede observar o manipular el tráfico.

Para usarlo de forma segura:

- Prefiere proveedores conocidos y políticas claras de registro.
- Usa HTTPS y verifica los certificados.
- Evita proxies gratuitos para datos sensibles.
- Revisa qué información recibe el proxy y quién administra la infraestructura.
- En redes corporativas, documenta la interceptación TLS y limita quién puede acceder a los registros.

## Resumen

- Un proxy es un intermediario, no una solución automática de seguridad.
- El proxy forward representa al cliente.
- El proxy inverso representa al servidor.
- La caché puede reducir tráfico y latencia.
- Los niveles de anonimato no garantizan privacidad absoluta.
- Un proxy transparente no implica anonimato.
- Un proxy inverso ofrece protección y servicios al backend, pero no sustituye otras medidas defensivas.
