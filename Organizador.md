* [Representaciones](#representaciones)
* [Acciones](#acciones)
* [Respuestas](#respuestas)

## Representaciones

## Representación JSON Minimum
```javascript
{
correo: /*Tipo String*/,
foto: /*Tipo String*/,
identificacion: /*Tipo String*/,
contraseña: /*Tipo String*/,
}
```
###Representación JSON Detail
```javascript
{
correo: /*Tipo String*/,
foto: /*Tipo String*/,
identificacion: /*Tipo String*/,
contraseña: /*Tipo String*/,
Ferias: { [
                 { /*Feria 1 en la forma JSON Minimum*/ },
                                    ...                   
                 { /*Feria n en la forma JSON Minimum*/ }
              ]
       }
}
```

## acciones
|Método           |REST    |URL             |Descripción                         |Parámetros              |
|-----------------|:------:|----------------|------------------------------------|:----------------------:|
|createOrganizador()    |POST    |     /organizadores/id}           |     crea objeto organizador                               |                 id       |
|getOrganizador()       |GET     |     /organizadores/{id}            |   consulta un organizador con un id dado                                 |                id        |
|getOrganizador()      |GET     |      /organizadores           |        obtiene todos los organizadores                            |              NA          |
|updateOrganizador()    |PUT     |     /organizadores/{id}            |   actualiza un organizador                                 |              id          |
|deleteOrganizador()    |DELETE  |     /organizadores /{id}           |    elimina un organizador                                |              id          |


## Respuestas
|Acción|Código|Descripción|Cuerpo|
|------|:------:|-----------|------|
|createOrganizador()|200|**OK**|Organizador en la forma [Representación JSON Minimum](#representaci%C3%B3n-JSON-Minimum)|
|createOrganizador()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|getOrganizador()|200|**OK**|Organizador en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|getOrganizador()|404|**NOT FOUND**<br>No se encuentra un organizador con el id dado|Mensaje de Error|
|updateOrganizador()|200|**OK**|Organizador actualizado en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|updateOrganizado()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|deleteOrganizador()|200|**OK**| |