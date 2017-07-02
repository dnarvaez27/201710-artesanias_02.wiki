* [Representaciones](#Representaciones)
* [Acciones](#acciones)
* [Respuestas](#respuestas)

## Representaciones

###Representación JSON Minimum
```javascript
{
   numero: /*Tipo Integer*/,
   capacidad: /*Tipo Integer*/,
}
```
###Representación JSON 
```javascript
{
   numero: /*Tipo Integer*/,
   capacidad: /*Tipo Integer*/,
  pabellon: 
           { 
                 { /*Pabellon 1 en la forma JSON Minimum*/ },
         
       }
conferencia  { [
                 { /*Conferencia 1 en la forma JSON Minimum*/ },
                                    ...                   
                 { /*Conferencia n en la forma JSON Minimum*/ }
              ]
       }
}
```

## acciones
|Método         |REST    |URL             |Descripción                         |Parámetros              |
|---------------|:------:|----------------|------------------------------------|:----------------------:|
|createSalon()  |POST    |/Salones        |Crea objeto Salón                   |_numero, capacidad_     |
|getSalon()     |GET     |/Salones/{id}   |Consulta un Salón con un ID dado    |_id_                    |
|getSalones()   |GET     |/Salones/       |Consulta todos los Salones          |                        |
|updateSalon()  |PUT     |/Salones/{id}   |Actualiza un Salón con un ID dado   |_id, número, capacidad_ |
|deleteSalon()  |DELETE  |/Salones/{id}   |Elimina un Salón con un ID dado     |_id_                    |

## Respuestas
|Acción|Código|Descripción|Cuerpo|
|------|:------:|-----------|------|
|createSalon()|200|**OK**|Salon en la forma [Representación JSON Minimum](#representaci%C3%B3n-JSON-Minimum)|
|createSalon()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|getSalon()|200|**OK**|Salon en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|getSalon()|404|**NOT FOUND**<br>No se encuentra un organizador con el id dado|Mensaje de Error|
|updatSalon()|200|**OK**|Salon actualizado en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|updateSalon()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|deleteSalon()|200|**OK**| |