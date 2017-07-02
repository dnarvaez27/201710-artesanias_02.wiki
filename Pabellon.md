* [Representaciones](#representaciones)
* [Acciones](#acciones)
* [Respuestas](#respuestas)

## Representaciones
#### Representación Json Minimum

```
{
    id: ''/*Tipo Long*/,
    tipo: '' /*Tipo String*/,
    capacidad: '' /*Tipo Integer*/,
}
```
#### Representación JSON Detail

```javascript
{
  id: /*Tipo Long*/,
  tipo: /*Tipo String*/,
  capacidad: /*Tipo Integer*/,
  stands: [
  { /*Stand 1 en su representación JSON Minimum*/ },
  ...
  {/*Stand n en su representación JSON Minimum*/}
  ],
  salones: [
  { /*Salón 1 en su representación JSON Minimum*/ },
  ...
  {/*Salón n en su representación JSON Minimum*/}
  ]
}
```
## Acciones
parámetros con * requeridos NN.
parámetros con ** al menos 1.

|Método|REST|URL|Descripción|Parámetros|
|---|---|---|---|---|
|crearPabellon()|POST|/pabellones|Crea objeto pabellon|tipo**, capacidad**|
|getPabellon()|GET|/pabellones/{id}|Id del pabellon a consultar|id**|
|deletePabellon()|DELETE|pabellones/{id}|Id del pabellon a eliminar|id**|
|actualizarDatos()|PUT|pabellones/{id}|Id del pabellon a actualizar|id**, nuevo_tipo*, nueva_capacidad**|

## Respuestas
|Acción|Código|Descripción|Cuerpo|
|------|:------:|-----------|------|
|crearPabellon()|200|**OK**|Pabellón en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|crearPabellon()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|getPabellon()|200|**OK**|Pabellón en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|getPabellon()|404|**NOT FOUND**<br>No existe el pabellón con el id dado|Mensaje de Error|
|actualizarDatos()|200|**OK**|Pabellón actualizado en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|actualizarDatos()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|deletePabellon()|200|**OK**||
|deletePabellon()|403|**FORBIDEN**<br>Se intenta eliminar un pabellon que no existe|Mensaje de Error|