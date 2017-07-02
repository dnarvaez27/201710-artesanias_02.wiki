* [Representaciones](#representaciones)
* [Acciones](#acciones)
* [Respuestas](#respuestas)

## Representaciones
#### Representación JSON Minimum

```javascript
{
  id: /*Tipo Long*/,
  nombre: /*Tipo String*/,
  direccion: /*Tipo String*/,
  telefono: /*Tipo String*/,
  capacidad: /*Tipo Integer*/
}
```
#### Representación JSON Detail

```javascript
{
  id: /*Tipo Long*/,
  nombre: /*Tipo String*/,
  direccion: /*Tipo String*/,
  telefono: /*Tipo String*/,
  capacidad: /*Tipo Integer*/,
  ciudad: { /*Ciudad en su Representación JSON Minimum*/ },
  ferias: [
    { /*feria 1 en su Representación JSON Minimum*/ },
    ...
    { /*feria n en su Representación JSON Minimum*/ }
  ]
}
```

## Acciones
|Método|REST|URL|Descripción|Parámetros|
|---|:---:|---|---|---|
|crearEspacio()|POST|/espacios|Crea  objeto Espacio|_id\*, nombre\*, direccion\*, telefono\*, capacidad\*_|
|getEspacio()|GET|/espacios/{id}|Consulta el espacio con el id dado por parámetro|_id\*_|
|getEspacios()|GET|/espacios|Consulta todas los espacios|_No requiere_|
|actualizarDatos()|PUT|/espacios/{id}|Se actualizan los datos de un espacio dado su id|_id\*, nombre, direccion, telefono, capacidad_|
|deleteEspacio()|DELETE|/espacios/{id}|Elimina un espacio dado su id|_id\*_|
>_Los parámetros con * son obligatorios_

## Respuestas
|Acción|Código|Descripción|Cuerpo|
|------|:------:|-----------|------|
|crearEspacio()|200|**OK**|Espacio en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|crearEspacio()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|getEspacio()|200|**OK**|Espacio en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|getEspacio()|404|**NOT FOUND**<br>No existe el espacio con el id dado|Mensaje de Error|
|actualizarDatos()|200|**OK**|Espacio actualizada en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|actualizarDatos()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|deleteEspacio()|200|**OK**||
|deleteEspacio()|403|**FORBIDEN**<br>Se intenta eliminar un espacio que no existe|Mensaje de Error|
 