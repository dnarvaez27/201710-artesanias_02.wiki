* [Representaciones](#representaciones)
* [Acciones](#acciones)
* [Respuestas](#respuestas)

## Representaciones
#### Representación JSON Minimum

```javascript
{
  id: /*Tipo Long*/,
  nombre: /*Tipo String*/,
  descripción: /*String*/
}
```
#### Representación JSON Detail

```javascript
{
  id: /*Tipo Long*/,
  nombre:  /*Tipo String*/,
  descripción: /*String*/,
  artesano: { /*Artesano en su Representación JSON Minimum*/ }
}
```

## Acciones
|Método|REST|URL|Descripción|Parámetros|
|---|:---:|---|---|---|
|crearArtesania()|POST|/artesanos/{id}/artesanias|Crea  objeto artesanía |_id\*, nombre\*, descripción_|
|getArtesania()|GET|/artesanos/{id} /artesanias/{id_artesania}|Consulta una artesanía de un artesano, con un id dado por parámetro|_id\*, id_artesania\*_|
|getArtesanias()|GET|/artesanos/{id} /artesanias|Consulta todas las artesanías de un artesano|_id\*_|
|actualizarDatos()|PUT|/artesanos/{id} /artesanias/{id_artesania }|Se actualizan los datos de una artesanía dado su id|_id*, id_artesania\*, nombre*, descripción_|
|deleteArtesania()|DELETE|/artesanos/{id} /artesanias/{id_artesania }|Elimina una artesanía dado su id|_id\*, id_artesania\*_|
>_Los parámetros con * son obligatorios_

## Respuestas
|Acción|Código|Descripción|Cuerpo|
|------|:------:|-----------|------|
|crearArtesania()|200|**OK**|Artesanía en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|crearArtesania()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|getArtesania()|200|**OK**|Artesanía en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|getArtesania()|404|**NOT FOUND**<br>No existe la artesanía con el id dado|Mensaje de Error|
|actualizarDatos()|200|**OK**|Artesanía actualizada en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|actualizarDatos()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|deleteArtesania()|200|**OK**||
|deleteArtesania()|403|**FORBIDEN**<br>Se intenta eliminar una artesanía que no le pertenece al artesano o no existe|Mensaje de Error|
 