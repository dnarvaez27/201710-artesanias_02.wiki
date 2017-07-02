* [Representaciones](#representaciones)
* [Acciones](#acciones)
* [Respuestas](#respuestas)

## Representaciones
#### Representación JSON Minimum

```javascript
{
  id: /*Tipo Long*/,
  tipo: /*Tipo Double*/,
  inicio: /*Tipo Date*/,
  fin: /*Tipo Date*/,
  precio: /*Tipo Double*/
}
```
#### Representación JSON Detail

```javascript
{
  id: /*Tipo Long*/,
  tipo: /*Tipo Double*/,
  inicio: /*Tipo Date*/,
  fin: /*Tipo Date*/,
  precio: /*Tipo Double*/,
  feria: { /*Feria en su Representación JSON Minimum*/ }
}
```

## Acciones
|Método|REST|URL|Descripción|Parámetros|
|---|:---:|---|---|---|
|crearBoleta()|POST|/ferias/{id}/boletas|Crea  objeto Boleta|_id\*, tipo\*, inicio\*, fin\*, precio\*_|
|getBoleta()|GET|/ferias/{id}/boletas/{id_boleta}|Consulta una boleta de un feria, con un id dado por parámetro|_id\*, id_boleta\*_|
|getBoletas()|GET|/ferias/{id}/boletas|Consulta todas las boletas de una feria|_id\*_|
|actualizarDatos()|PUT|/ferias/{id}/boletas/{id_boleta}|Se actualizan los datos de una boleta dado su id|_id*, id_boleta\*, tipo, inicio, fin, precio_|
|deleteBoleta()|DELETE|/ferias/{id}/boletas/{id_boleta}|Elimina una boleta dado su id|_id\*, id_boleta\*_|
>_Los parámetros con * son obligatorios_

## Respuestas
|Acción|Código|Descripción|Cuerpo|
|------|:------:|-----------|------|
|crearBoleta()|200|**OK**|Boleta en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|crearBoleta()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|getBoleta()|200|**OK**|Boleta en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|getBoleta()|404|**NOT FOUND**<br>No existe la boleta con el id dado|Mensaje de Error|
|actualizarDatos()|200|**OK**|Boleta actualizada en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|actualizarDatos()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|deleteBoleta()|200|**OK**||
|deleteBoleta()|403|**FORBIDEN**<br>Se intenta eliminar una boleta que no le pertenece a la feria o no existe|Mensaje de Error|
 