---
title: "MongoDB: ¿Qué es y cómo funciona?"
category: Programación
permalink: /informática/024-MongoDB-Que-es-y-como-funciona
tags: [MongoDB, Bases de Datos, NoSQL, Tutorial]
date: 2023-10-21 21:00
show_words: 85
published: true
page_id: 24
---

{% assign _010_gnu_linux = site.posts | where: "page_id", 10 | first %}
{% assign _014_json = site.posts | where: "page_id", 14 | first %}

Si hablamos de Bases de Datos lo más común es pensar en SQL y su modelo relacional, pero existen alternativas como los modelos no relacionales donde MongoDB es el más destacado.

El nombre **MongoDB** proviene de "humongous" (gigantesco). Es una base de datos NoSQL orientada a documentos que almacena datos en BSON (*Binary <a href="{{ _014_json.url }}">JSON</a>*). Los documentos pueden tener estructuras diferentes dentro de una misma colección.

MongoDB ofrece consultas flexibles, índices, agregación y escalabilidad horizontal. El servidor Community Edition utiliza la Server Side Public License (SSPL); las versiones empresariales pueden tener condiciones diferentes.


## Cómo funciona MongoDB

MongoDB es una base de datos orientada a documentos, esto quiere decir que en lugar de guardar los datos en registros, guarda los datos en documentos. Estos documentos son almacenados en BSON, que es una representación binaria de JSON, y esto representa una de las diferencias más importantes con respecto a las bases de datos relacionales. MongoDB no requiere un esquema fijo: los documentos de una colección pueden tener campos y tipos diferentes.

A continuación, exploraremos algunas características clave de MongoDB:

* **Documentos**: Los datos se almacenan en documentos `BSON`, que son similares a objetos JSON. Cada documento puede tener una estructura diferente, lo que hace que MongoDB sea altamente flexible.

* **Colecciones**: Los documentos se organizan en colecciones, que son similares a tablas en bases de datos relacionales.

* **Escalabilidad**: MongoDB es altamente escalable y puede manejar grandes cantidades de datos y cargas de trabajo.

* **Consultas y búsquedas flexibles**: MongoDB permite realizar consultas complejas y búsquedas de texto completo, lo que lo hace ideal para aplicaciones que requieren flexibilidad en la recuperación de datos.

Imaginemos que tenemos una colección a la que llamamos *Libros*. Un documento podría almacenarse de la siguiente manera:

```json
{
    "title": "The Maze Runner",
    "author": "James Dashner",
    "book": 1,
    "country": "United States",
    "lenguages": "English",
    "series": "The Maze Runner Series",
    "genre": ["Young adult", "Science Fiction", "Post-Apocalyptic"],
    "published": "October 6, 2009",
    "pages": 375,
    "characters": [
        {
            "name": "Thomas",
            "books": [1, 2, 3]
        }
    ]
}
```

El documento se representa con sintaxis similar a JSON, pero MongoDB lo almacena internamente como BSON. Si no se proporciona `_id`, MongoDB genera uno de tipo `ObjectId`.

Lo interesante viene cuando queremos almacenar en una misma colección un documento como este: `{ name: "Brenda", age: "17-19", gender: "Female", type: "Immune", ...  }`. Tal como podemos ver, este no sigue el mismo esquema del primero, añadiendo algún campo nuevo que no existe en el documento anterior o incluso de un tipo distinto, pero no importa. Algo que resulta impensable en una base de datos relacional como SQL es posible en MongoDB.


## Operaciones

La manera en la que podemos utilizar las operaciones básicas de mongo, es muy sencillo.


### Bases de datos

Crear y/o seleccionar una base de datos:
```bash
use my_database
```

Ver las bases de datos:
```bash
show databases
```

Eliminar la base de datos seleccionada:
```bash
db.dropDatabase()
```


### Colecciones

Ver las colecciones:
```bash
show collections
```

Crear una colección:
```bash
db.createCollection("my_collection", <options>)
```

Los 'options' son opcionales:

| Opción | Tipo | Descripción |
|--------|:----:|-------------|
| **capped**      | **Booleano** | Si es `true`, permite una colección limitada. Una colección limitada es una colección de tamaño fijo que sobrescribe automáticamente sus entradas más antiguas cuando alcanza su tamaño máximo. Si especifica `true`, también debe especificar el parámetro de `size`. |
| **size**        | **Entero**   | Especifica el tamaño máximo en bytes para una colección limitada. Es obligatorio si el campo `capped` está a `true`. |
| **max**         | **Entero**   | Especifica el número máximo de documentos que están permitidos en la colección limitada. |

Ejemplo de uso:
```bash
db.createCollection("my_collection", {capped: true, size: 6142800, max: 10000})
```


### Create, Read, Update & Delete (CRUD)

Insertar documentos:
```bash
db.my_collection.insertOne({name: "Example", age: 30})
```

Realizar consultas:
```bash
db.my_collection.find({name: "Example"})
```

Actualizar documentos:
```bash
db.my_collection.updateOne({name: "Example"}, {$set: {age: 30}})
```

Borrar documentos:
```bash
db.my_collection.deleteOne({name: "Example"})
```


##  Operadores Avanzados


### Operadores de comparación

Utilizados en filtros:

| Operador | Descripción |
|:--------:|-------------|
| **$eq**  | Coincide con valores que son iguales a un valor especificado.              |
| **$gt**  | Coincide con valores que son mayores que un valor especificado.            |
| **$gte** | Coincide con valores que son mayores o iguales que un valor especificado.  |
| **$in**  | Coincide con cualquiera de los valores especificados en una matriz.        |
| **$lt**  | Coincide con valores que son menores que un valor especificado.            |
| **$lte** | Coincide con valores que son menores o iguales que un valor especificado.  |
| **$ne**  | Coincide con todos los valores que no son iguales a un valor especificado. |
| **$nin** | No coincide con ninguno de los valores especificados en una matriz.        |


### Indexación

Los índices son fundamentales para optimizar el rendimiento de las consultas. Puedes crear índices en campos específicos para acelerar las búsquedas. Por ejemplo:
```bash
db.my_collection.createIndex({field: 1}) // Crea un índice ascendente
db.my_collection.createIndex({other_field: -1}) // Crea un índice descendente
```


### Agregación

MongoDB permite realizar operaciones de agregación para procesar datos en la base de datos y devolver resultados calculados. Aquí hay un ejemplo de agregación que calcula el promedio de una colección:
```bash
db.my_collection.aggregate([
    { $group: { _id: null, average: { $avg: "$field" } } }
])
```


### Consultas Avanzadas

MongoDB admite una variedad de operadores avanzados para realizar consultas más complejas. Por ejemplo, puedes usar el operador $or para buscar documentos que cumplan con una de varias condiciones:
```bash
db.my_collection.find({
    $or: [
        { field1: value1 },
        { field2: value2 }
    ]
})
```


### Transacciones

MongoDB 4.0 y versiones posteriores admiten transacciones para garantizar la integridad de los datos en operaciones complejas que involucran varias operaciones. Puedes iniciar una transacción de la siguiente manera:
```bash
session = db.getMongo().startSession()
session.startTransaction()

// Realiza operaciones dentro de la transacción
session.commitTransaction() // Para confirmar los cambios
session.abortTransaction()  // Para deshacer los cambios
session.endSession()
```


### Geolocalización

MongoDB es adecuado para datos geoespaciales. Puedes realizar consultas de geolocalización y encontrar documentos cercanos a una ubicación específica:
```bash
db.my_collection.find({
    location: {
        $near: {
            $geometry: {
                type: "Point",
                coordinates: [longitude, latitude]
            },
            $maxDistance: 1000 // Distancia máxima en metros
        }
    }
})
```


### Texto Completo

Puedes realizar búsquedas de texto completo en campos de texto utilizando el índice de texto completo de MongoDB:
```bash
db.my_collection.createIndex({text_field: "text"})
db.my_collection.find({ $text: { $search: "keyword" } })
```

<br><br>
Estos son solo algunos ejemplos de comandos y operaciones más avanzados en MongoDB. La base de datos ofrece una amplia gama de funcionalidades para adaptarse a diversas necesidades.

<br>
Debemos recordar que la documentación oficial de MongoDB es una fuente valiosa para explorar aún más estas capacidades.
