* [Representaciones](#representaciones)
* [Acciones](#acciones)
* [Respuestas](#respuestas)

## Representaciones
#### Representación JSON Minimum

```javascript
{
  id: /*Tipo Long*/,
  nombre: /*Tipo String*/,
  inicio: /*Tipo Date*/,
  fin: /*Tipo Date*/ 
}
```
#### Representación JSON Detail

```javascript
{
  id: /*Tipo Long*/,
  nombre: /*Tipo String*/,
  inicio: /*Tipo Date*/,
  fin: /*Tipo Date*/,
  espacio: { /*Espacio en su Representación JSON Minimum*/ },
  artesanos: [
    { /*Artesano 1 en su Representación JSON Minimum*/ },
    ...
    { /*Artesano n en su Representación JSON Minimum*/ }
  ],
  boletas: [
    { /*Boleta 1 en su Representación JSON Minimum*/ },
    ...
    { /*Boleta n en su Representación JSON Minimum*/ }
  ],
  conferencias: [
    { /*Conferencia 1 en su Representación JSON Minimum*/ },
    ...
    { /*Conferencia n en su Representación JSON Minimum*/ }
  ]
}
```

## Acciones
|Método|REST|URL|Descripción|Parámetros|
|---|:---:|---|---|---|
|crearFeria()|POST|/ferias|Crea  objeto Feria|_id\*, nombre\*, inicio\*, fin\*_|
|getFeria()|GET|/ferias/{id}|Consulta la feria con el id dado por parámetro|_id\*_|
|getFerias()|GET|/ferias|Consulta todas las ferias|_No requiere_|
|actualizarDatos()|PUT|/ferias/{id}|Se actualizan los datos de una feria dado su id|_id*, nombre, inicio, fin_|
|deleteFeria()|DELETE|/ferias/{id}|Elimina una feria dado su id|_id\*_|
>_Los parámetros con * son obligatorios_

## Respuestas
|Acción|Código|Descripción|Cuerpo|
|------|:------:|-----------|------|
|crearFeria()|200|**OK**|Feria en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|crearFeria()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|getFeria()|200|**OK**|Feria en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|getFeria()|404|**NOT FOUND**<br>No existe la feria con el id dado|Mensaje de Error|
|actualizarDatos()|200|**OK**|Feria actualizada en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|actualizarDatos()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|deleteFeria()|200|**OK**||
|deleteFeria()|403|**FORBIDEN**<br>Se intenta eliminar una feria que no le pertenece al organizador o no existe|Mensaje de Error|
 