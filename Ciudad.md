* [Representaciones](#representaciones)
* [Acciones](#acciones)
* [Respuestas](#respuestas)

## Representaciones
#### Representación JSON Minimum

```javascript
{
  id: /*Tipo Long*/,
  nombre: /*Tipo String*/,
  pais: /*Tipo String*/
}
```
#### Representación JSON Detail

```javascript
{
  id: /*Tipo Long*/,
  nombre: /*Tipo String*/,
  pais: /*Tipo String*/,
  artesanos: [
    { /*Artesano 1 en su Representación JSON Minimum*/ },
    ...
    { /*Artesano n en su Representación JSON Minimum*/ }
  ],
  espacios: [
    { /*Espacio 1 en su Representación JSON Minimum*/ },
    ...
    { /*Espacio n en su Representación JSON Minimum*/ }
  ]
}
```

## Acciones
|Método|REST|URL|Descripción|Parámetros|
|---|:---:|---|---|---|
|crearCiudad()|POST|/ciudades|Crea  objeto Ciudad|_id\*, nombre\*, pais\*_|
|getCiudad()|GET|/ciudades/{id}|Consulta la ciudad con el id dado por parámetro|_id\*_|
|getCiudades()|GET|/ciudades|Consulta todas las ciudades||
|actualizarDatos()|PUT|/ciudades/{id}|Se actualizan los datos de una ciudad dado su id|_id*, nombre, pais_|
|deleteArtesania()|DELETE|/ciudades/{id}|Elimina una ciudad dado su id|_id\*_|
>_Los parámetros con * son obligatorios_

## Respuestas
|Acción|Código|Descripción|Cuerpo|
|------|:------:|-----------|------|
|crearCiudad()|200|**OK**|Ciudad en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|crearCiudad()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|getCiudad()|200|**OK**|Ciudad en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|getCiudad()|404|**NOT FOUND**<br>No existe la ciudad con el id dado|Mensaje de Error|
|actualizarDatos()|200|**OK**|Ciudad actualizada en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|actualizarDatos()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|deleteCiudad()|200|**OK**||
|deleteCiudad()|403|**FORBIDEN**<br>Se intenta eliminar una ciudad que no existe|Mensaje de Error|
 