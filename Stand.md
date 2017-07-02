* [Representaciones](#representaciones)
* [Acciones](#acciones)
* [Respuestas](#respuestas)

## Representaciones
### Representación Json Minimum

```javascript
{
  id: ''/*Tipo Long*/,
  numero: '' /*Tipo Integer*/,
  dimensiones:''/*Tipo Dimension*/,
  descripción:''/*Tipo String*/,
  precio:''/*Tipo Double*/,
}
```
### Representación JSON Detail

```javascript
{
  id: /*Tipo Long*/,
  numero: /*Tipo Integer*/,
  dimensiones: /*Tipo Dimension*/,
  descripcion: /*Tipo String*/,
  precio: /*Tipo Double*/,
  pabellon: { /*Pabellon en su representación JSON Minimum*/,
  artesanos: [
    { /*Artesano 1 en su Representación JSON Minimum*/ },
    ...
    { /*Artesano n en su Representación JSON Minimum*/ }
  ]
}
```
## Acciones
Parámetros con * requeridos NN.  
Parámetros con ** al menos 1.

|Método|REST|URL(stand asignado)|Descripción|Parámetros|
|---|---|---|---|---|
|crearStand()|POST|/Stands|Crea  objeto Stand|número* ,dimensionaes*, descripcion, precio*|
|getStand()|GET|/Stands/{id}|Id del objeto a consultar|id,stand **|
|deleteStand()|DELETE|Stands/{id}|Id del Stand a eliminar|id,stand **|
|actualizarDatos()|PUT|Stands/{id}|Id del Stand a actualizar|id*|

## Respuestas
|Acción|Código|Descripción|Cuerpo|
|------|:------:|-----------|------|
|crearStand()|200|**OK**|Stand en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|crearStand()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|getStand()|200|**OK**|Stand en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|getStand()|404|**NOT FOUND**<br>No existe el stand con el id dado|Mensaje de Error|
|actualizarDatos()|200|**OK**|Stand actualizado en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|actualizarDatos()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|deleteStand()|200|**OK**||
|deleteStand()|403|**FORBIDEN**<br>Se intenta eliminar un Stand que no existe|Mensaje de Error|
