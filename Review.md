* [Representaciones](#representaciones)
* [Acciones](#acciones)
* [Respuestas](#respuestas)

## Representaciones
#### Representación JSON Minimum
```javascript
{
  id: /*Tipo Integer*/,
  comentario: /*Tipo String*/,
  puntuacion: /*Tipo Integer*/
}
```
#### Representación JSON Detail
```javascript
{
  id: /*Tipo Integer*/,
  comentario: /*Tipo String*/,
  puntuacion: /*Tipo Integer*/,
  artesano: { /*Artesano en su Representación JSON Minimum*/ }
}
```

## Acciones
|Método           |REST    |URL             |Descripción                         |Parámetros              |
|-----------------|:------:|----------------|------------------------------------|------------------------|
|createReview()   |POST    |/artesanos{id_a} /reviews       |Crea objeto Review para en Artesano con un  id_a dado |_id_a\*, puntuacion\*, comentario_     |
|getReview()      |GET     |/artesanos{id_a} /reviews/{id}   |Consulta un Review con un ID dado de un artesano con un id_a dado    |_id_a\*, id\*_                    |
|getReviews()     |GET     |/artesanos{id_a} /reviews/       |Consulta todos los Reviews de un Artesano con un id_a dado|                       _id_a\*_ |
|updateReview()   |PUT     |/artesanos{id_a} /reviews{id}   |Actualiza un Review con un ID dado de un Artesano con un id_a dado   |_id_a\*, id\*, puntuacion\*, comentario_ |
|deleteReview()   |DELETE  |/artesanos{id_a} /reviews/{id}   |Elimina un Review con un ID dado de un Artesano con un id_a dado     |_id_a\*, id\*_                    |
>_Los parámetros con * son obligatorios_

## Respuestas
|Acción|Código|Descripción|Cuerpo|
|------|:------:|-----------|------|
|createReview()|200|**OK**|Review en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|createReview()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|getReview()|200|**OK**|Review en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|getReview()|404|**NOT FOUND**<br>No existe el Review con el id dado|Mensaje de Error|
|updateReview()|200|**OK**|Review actualizada en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|updateReview()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|deleteReview()|200|**OK**||
|deleteReview()|403|**FORBIDEN**<br>Se intenta eliminar un review que no le pertenece al artesano o no existe|Mensaje de Error|
 