* [Representaciones](#representaciones)
* [Acciones](#acciones)
* [Respuestas](#respuestas)

## Representaciones

#### Representación JSON Minimum

```javascript
{
   id: /*Tipo Long*/,
   correo: /*Tipo String*/,
   constrasena: /*Tipo String*/,
   foto: /*Tipo String*/,
   edad: /*Tipo Integer*
}
```

#### Representación JSON Detail
```javascript
{
   id: /*Tipo Long*/,
   correo: /*Tipo String*/,
   constrasena: /*Tipo String*/,
   foto: /*Tipo String*/,
   edad: /*Tipo Integer*,
   boletas: [
               { /*Boleta 1 en la forma JSON Minimum*/}
                             ...
               { /*Boleta n en la forma JSON Minimum*/}
            ]
}
```

###Métodos
|Método                |REST    |URL               |Descripción                         |Parámetros              |
|----------------------|:------:|------------------|------------------------------------|------------------------|
|createEspectador()    |POST    |/espectadores     |Crea un espectador a partir de la información suministrada| _correo\*, contrasena\*, foto, edad_|
|getEspectador()       |GET     |/espectadores/{id}|Consulta un espectador cuyo id es dado por parámetro|_id\*_|
|getEspectadores()     |GET     |/espectadores     |Consulta todos los espectadores|                        |
|updateEspectador()    |PUT     |/espectadores/{id}|Actualiza un espectador con la información suministrada|_id\*,correo\*, contrasena\*, foto, edad_|
|deleteEspectador()    |DELETE  |/espectadores/{id}|Elimina un espectador con un id dado|_id\*_|

## Respuestas
|Acción|Código|Descripción|Cuerpo|
|------|:------:|-----------|------|
|crearEspectador()|200|**OK**|Espectador en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|crearEspectador()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|getEspectador()|200|**OK**|Espectador en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|getEspectador()|404|**NOT FOUND**<br>No se encuentra un espectador con el id dado|Mensaje de Error|
|updateEspectador()|200|**OK**|Espectador actualizado en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|updateEspectador()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|deleteEspectador()|200|**OK**| |
 