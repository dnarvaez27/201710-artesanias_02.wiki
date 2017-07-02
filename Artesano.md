* [Representaciones](#representaciones)
* [Acciones](#acciones)
* [Respuestas](#respuestas)

## Representaciones

#### Representación JSON Minimum

```javascript
{
  id: /*Tipo Long*/,
  nombre: /*Tipo String*/,
  identificación: /*Tipo String*/,
  telefono: /*Tipo Integer*/
}
```

#### Representación JSON Detail

```javascript
{
  id: /*Tipo Long*/,
  nombre: /*Tipo String*/,
  identificación: /*Tipo String*/,
  telefono: /*Tipo Integer*/,
  artesanias: [
                 { /*Artesanía 1 en la forma JSON Minimum*/ },
                                    ...                   
                 { /*Artesanía n en la forma JSON Minimum*/ }
              ]
}
```
## Acciones

|Método|REST|URL|Descripción|Parámetros|
|---|:---:|---|---|---|
|crearArtesano()|POST|/artesanos|Crea objeto Artesano|_nombre\*, identificacion\*, telefono_|
|getArtesano()|GET|/artesanos/{id}|Consulta un artesano cuyo id es dado por parámetro|_id\*_|
|getArtesanos()|GET|/artesanos|Consulta todos los artesanos| |
|updateArtesano()|PUT|/artesanos/{id}|Actualiza un artesano con la información suministrada|_id\*, nombre\*, identificacion\*, telefono_|
|deleteArtesano()|DELETE|/artesanos/{id}|Elimina un artesano cuyo id es dado por parámetro|_id\*_|
> _Los parámetros con * son obligatorios_

## Respuestas
|Acción|Código|Descripción|Cuerpo|
|------|:------:|-----------|------|
|crearArtesano()|200|**OK**|Artesano en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|crearArtesano()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|getArtesano()|200|**OK**|Artesano en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|getArtesano()|404|**NOT FOUND**<br>No se encuentra un artesano con el id dado|Mensaje de Error|
|actualizarDatos()|200|**OK**|Artesano actualizado en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|actualizarDatos()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|deleteArtesano()|200|**OK**| |