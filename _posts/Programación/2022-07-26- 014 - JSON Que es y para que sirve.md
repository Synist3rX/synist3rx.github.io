---
title: "JSON: ¿Qué es y para qué sirve?"
category: Programación
tags: [JSON, Web, API, Formatos de Datos]
date: 2022-07-26 21:00
published: true
page_id: 14
---

**JSON** significa *JavaScript Object Notation* o *Notación de Objetos de JavaScript*. Es un formato de texto ligero para intercambiar datos, fácil de leer y escribir y independiente del lenguaje de programación.

A pesar de su nombre, no es necesariamente parte de JavaScript, de hecho, es un estándar basado en texto plano para el intercambio de datos, por lo que se usa en muchos sistemas que requieren mostrar o enviar información para ser interpretada por otros sistemas.

Una de las características de JSON, al ser un formato que es independiente de cualquier lenguaje de programación, es que los servicios que comparten información por este método no necesitan hablar el mismo idioma, es decir, el emisor puede ser Java y el receptor Python, pues cada uno tiene su propia librería para codificar y decodificar cadenas en este formato.

JSON es un formato común para **serializar** y **deserializar** datos en la mayoría de los lenguajes.

Un archivo *JSON* tiene como extensión **.json**, además los datos que contiene son representados en pares: *key:value*.

Aprender a interpretar JSON es fundamental para cualquier desarrollador, ya que es el formato de texto más ampliamente usado en el mundo para la comunicación entre software.

<div id="Sintaxis JSON"></div>
### Sintaxis básica de JSON

```json
{
    "key": "value",
    "key2": true,
    "key3": 7,
    "key4": false,
    "key5": null,
    "words": ["word1", "word2", "word3", "word4"],
    "otherWords": {
        "one": "Name1",
        "two": "Name2",
        "three": "Name3"
    }
}
```

JSON define seis tipos de valores: *cadena*, *número*, *booleano*, *null*, *objeto* y *arreglo*. Los números no se dividen en enteros o decimales dentro del formato.

<div id="Reglas Sintaxis JSON"></div>
### Reglas para sintaxis JSON

*JSON* es muy estricto en cuanto a los tipos de datos soportados.

Las reglas de sintaxis *JSON* que hay que conocer:

* Todos los datos del archivo deben estar rodeados de *llaves* {} si quieres representar un *objeto* y entre corchetes cuadrados si es un *arreglo* [].
* Las comillas simples no están permitidas, solamente dentro de las cadenas de texto.
* Cada clave debe estar entre comillas dobles. Aunque algunos analizadores aceptan claves repetidas, usar claves únicas evita resultados ambiguos.
* Los números no deben ir entre comillas dobles, de lo contrario se tratarán como cadenas de texto.
* El tipo de dato *null* no debe ir entre comillas dobles.
* Los valores booleanos solo pueden ser *true* o *false*.
* Cada par *clave:valor* debe terminar con una coma, excepto el último elemento.
* Para escapar un carácter se utiliza una barra invertida `\`.


### Conclusión

Comprender JSON es esencial para trabajar con APIs actuales. XML sigue siendo útil, pero JSON suele ser más sencillo de generar y consumir.

JSON fue inicialmente concebido por JavaScript, pero ahora muchos otros lenguajes lo soportan gracias a su simplicidad y su naturaleza independiente del lenguaje.

En Python, los diccionarios tienen una estructura similar a los objetos JSON, aunque no son idénticos: por ejemplo, Python admite tipos adicionales y valores como `True`, `False` y `None`.
