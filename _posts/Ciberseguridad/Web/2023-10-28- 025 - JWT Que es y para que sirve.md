---
title: "JWT: ¿Qué es y para qué sirve?"
categories: Ciberseguridad Web
tags: JWT Tokens Autenticación Seguridad API
date: 2023-10-28 21:00
published: true
page_id: 25
---

{% assign _014_json = site.posts | where: "page_id", 14 | first %}
{% assign _018_codificacion_b64 = site.posts | where: "page_id", 18 | first %}

## ¿Qué es JWT?

Un **JWT** (*JSON Web Token*) es un estándar abierto definido por el <a href="https://datatracker.ietf.org/doc/html/rfc7519" target="_blank" rel="noopener noreferrer">RFC 7519</a>. Representa información como un objeto <a href="{{ _014_json.url }}">JSON</a> firmado y compacta.

Un JWT no cifra su contenido: la firma garantiza integridad y autenticidad, pero el encabezado y la carga útil pueden ser decodificados por cualquiera.

### Estructura de un JWT

Un *JWT* tiene la siguiente estructura: **header.payload.signature**

* **Header** (***Encabezado***): identifica el tipo de token y el algoritmo de firma, por ejemplo `HS256` o `RS256`.

* **Payload** (***Carga útil***): contiene claims en formato JSON, como identificadores de usuario, roles o permisos.

* **Signature** (***firma***): se calcula sobre el encabezado y la carga útil. Permite verificar que el token no fue modificado.

Cada parte se codifica con <a href="{{ _018_codificacion_b64.url }}">Base64URL</a>, una variante segura para URLs, y se concatena con puntos.


### Creación de un JWT

#### Header (Algorithm & Token Type)
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```
Base64: `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9`

#### Payload (Data)
```json
{
  "name": "John Doe",
  "iat": 1516239022
}
```
Base64: `eyJuYW1lIjoiSm9obiBEb2UiLCJpYXQiOjE1MTYyMzkwMjJ9`

#### Verify Signature
```python
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  "your-256-bit-secret"
)
```
Base64: `hqWGSaFpvbrXkOWc6lrnffhNWR19W_S1YKFBx2arWBk`

#### JWT (Encoded)

Encoded: **header**.**payload**.**signature**
```python
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJuYW1lIjoiSm9obiBEb2UiLCJpYXQiOjE1MTYyMzkwMjJ9.hqWGSaFpvbrXkOWc6lrnffhNWR19W_S1YKFBx2arWBk
```

Podemos ver más claramente el como funciona JWT en esta web: **<a href="https://jwt.io/" target="_blank" rel="noopener noreferrer">JWT.io</a>**


### Algoritmos de firma

El JWT puede utilizar varios algoritmos de firma para garantizar la integridad y autenticidad de los datos en el token. Los algoritmos de firma disponibles en JWT son especificados en el campo "alg" del encabezado del token (header). Algunos de los algoritmos comunes son:

1. **HMAC** (Hash-based Message Authentication Code):

    * **HS256**: Utiliza HMAC con SHA-256 como función hash.
    * **HS384**: Utiliza HMAC con SHA-384 como función hash.
    * **HS512**: Utiliza HMAC con SHA-512 como función hash.

2. **RSA** (Rivest-Shamir-Adleman):

    * **RS256**: Utiliza RSA con SHA-256 para la firma.
    * **RS384**: Utiliza RSA con SHA-384 para la firma.
    * **RS512**: Utiliza RSA con SHA-512 para la firma.

3. **ECDSA** (Elliptic Curve Digital Signature Algorithm):

    * **ES256**: Utiliza ECDSA con SHA-256 como función hash.
    * **ES384**: Utiliza ECDSA con SHA-384 como función hash.
    * **ES512**: Utiliza ECDSA con SHA-512 como función hash.

4. **Ninguno** (`none`): permite crear un token sin firma. Solo debe aceptarse en entornos controlados y nunca como mecanismo de autenticación.

La elección depende de la infraestructura. HS256 usa una clave compartida; RS256 y ES256 utilizan pares de claves pública y privada. En ambos casos, la clave correspondiente debe protegerse y el algoritmo debe validarse explícitamente.

La seguridad de JWT depende de la implementación, la protección de claves y el manejo de fechas de vencimiento y revocación.

En el **RFC 7518** que habla sobre **JSON Web Algorithms (JWA)**, podremos encontrar una lista completa de los tipos de algoritmos que podemos utilizar: <a href="https://datatracker.ietf.org/doc/html/rfc7518#section-3" target="_blank" rel="noopener noreferrer">3. Cryptographic Algorithms for Digital Signatures and MACs</a>


### ¿Qué son los Claims?

Los **claims** son declaraciones que se incluyen en la carga útil.

Son una parte fundamental de un JWT y se utilizan para transportar información sobre el usuario o la entidad a la que se refiere el token.

Son representados como pares clave-valor en formato *JSON* y proporcionan información adicional sobre el token. Hay tres tipos de claims en un JWT: claims registrados, claims públicos y claims privados.

1. **Claims Registrados** (*Registered Claims*): Estos son un conjunto de claims predefinidos cuyos nombres y significados están registrados en la especificación de JWT. Algunos de los claims registrados más comunes son:

    * `iss` (**Issuer**): Identifica al emisor del token.
    * `sub` (**Subject**): Identifica al sujeto del token, generalmente el ID del usuario.
    * `aud` (**Audience**): Especifica a quién va dirigido el token.
    * `exp` (**Expiration Time**): Indica la fecha y hora de vencimiento del token.
    * `nbf` (**Not Before**): Indica la fecha y hora a partir de la cual el token es válido.
    * `iat` (**Issued At**): Indica la fecha y hora en que se emitió el token.
    * `jti` (**JWT ID**): Proporciona un identificador único para el token.

2. **Claims Públicos** (*Public Claims*): son nombres definidos por la aplicación. Deben evitar colisiones con los claims registrados.

    Por ejemplo, puedes incluir claims públicos como `name`, `user_id`, `role` o `email`.

3. **Claims Privados** (*Private Claims*): son claims acordados entre el emisor y el receptor. Deben evitar colisiones con claims registrados o públicos.

Ejemplo de un JWT con claims:
```json
{
  "sub": "1234567890",
  "name": "John Doe",
  "exp": 1609459200,
  "email": "johndoe@example.com",
  "custom_claim": "some value"
}
```

Los claims transportan información sobre usuario, roles y permisos. Al validar el JWT, el servidor verifica la firma y las restricciones necesarias antes de usar esos datos.

No incluyas contraseñas ni datos sensibles en el payload. Base64URL solo codifica; no cifra.


### Cómo funciona JWT

1. **Autenticación**: Un usuario inicia sesión proporcionando su nombre de usuario y contraseña. El servidor autentica las credenciales del usuario.

2. **Generación del JWT**: una vez autenticado, el servidor crea un JWT con información sobre el usuario. Después lo firma y lo envía al cliente.

3. **Almacenamiento del JWT**: el cliente puede almacenarlo en una cookie segura o en otro mecanismo. Las cookies `HttpOnly`, `Secure` y `SameSite` ayudan a reducir riesgos, pero la elección depende del tipo de aplicación.

4. **Uso del JWT**: el cliente envía el JWT en el encabezado `Authorization`, normalmente con el esquema `Bearer`. El servidor verifica firma, algoritmo, fechas y audiencia.

5. **Autorización**: El servidor utiliza la información en el JWT para determinar qué acciones o recursos tiene permitido el usuario. Por ejemplo, puede verificar si el usuario tiene los permisos para darle acceso o restringirlo.

6. **Renovación**: los JWT deben tener una fecha de vencimiento breve. Para renovar sesiones se suele utilizar un refresh token con controles adicionales, no simplemente emitir un JWT nuevo sin validación.


### Consideraciones de seguridad

* Se debe mantener la clave secreta segura y no se debe compartir con nadie. Si se compromete, los JWT pueden ser falsificados.

* No almacenes información confidencial en el payload; Base64URL no cifra.

* Valida `exp`, `nbf`, `iss` y `aud`. Define una estrategia de revocación para tokens comprometidos.

* Utiliza HTTPS para proteger la transmisión del JWT.

<br>
*JWT* es una forma eficaz y versátil de autenticación y autorización en aplicaciones web. Sin embargo, es importante implementarlo de manera segura y seguir las mejores prácticas para evitar vulnerabilidades.
