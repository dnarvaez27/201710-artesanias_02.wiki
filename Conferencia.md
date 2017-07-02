* [Representaciones](#Representaciones)
* [Acciones](#acciones)
* [Respuestas](#respuestas)

## Representaciones

###Representación JSON Minimum
```javascript
{
   conferencista:  /*Tipo String*/,
   tema: /*Tipo String*/,
   fechaInicio: /*Tipo Date*/,
   fechaFin: /*Tipo Date*/,
   horaInicio: /*Tipo Time*/,
   horaFin: /*Tipo Time*/
}
```
### JSON
```javascript
{
   conferencista:  /*Tipo String*/,
   tema: /*Tipo String*/,
   fechaInicio: /*Tipo Date*/,
   fechaFin: /*Tipo Date*/,
   horaInicio: /*Tipo Time*/,
   horaFin: /*Tipo Time*/
   Feria: { [
                 { /*Feria 1 en la forma JSON Minimum*/ },
                                    ...                   
                 { /*Feria n en la forma JSON Minimum*/ }
              ]
       }
   Salon:    {
                /*Salon en la forma JSON Minimum*/
             }
              
}
```

### Acciones
|Método               |REST    |URL                             |Descripción                         |Parámetros              |
|---------------------|:------:|--------------------------------|------------------------------|:----------------------:|
|createConferencia()  |POST    |/Ferias/{id_f}/ Conferencias     |Crea objeto Conferencia       |_conferencista, tema, fechaInicio, fechaFin, horaInicio, horaFin_     |
|getConferencia()     |GET     |/Ferias/{id_f}/ Conferencias/{id} |Consulta una conferencia con un ID dado de una feria con un id_f dado    |_id_f, id_         |
|getConferencias()     |GET     |/Ferias/{id_f}/ Conferencias      |Consulta todos las Conferencias de una feria con un id_f dado            |_id_f_                        |
|updateConferencia()  |PUT     |/Ferias/{id_f}/ Conferencias/{id} |Actualiza una conferencia con un ID dado de una feria con und id_f dado   |_id_f, id, conferencista, tema, fechaInicio, fechaFin, horaInicio, horaFin_ |
|deleteConferencia()  |DELETE  |/Ferias/{id_f}/ Conferencias/{id}  |Elimina una conferencia un ID dado de una feria con un id_f dado     |_id_f, id_                    |


## Respuestas
|Acción|Código|Descripción|Cuerpo|
|------|:------:|-----------|------|
|createOConferencia()|200|**OK**|Conferencia en la forma [Representación JSON Minimum](#representaci%C3%B3n-JSON-Minimum)|
|createConferencia()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|getConferencia()|200|**OK**|Conferencia en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|getConferencia()|404|**NOT FOUND**<br>No se encuentra un organizador con el id dado|Mensaje de Error|
|updatConferencia()|200|**OK**|Conferencia actualizado en la forma [Representación JSON Minimum](#representaci%C3%B3n-json-minimum)|
|updateConferencia()|400|**BAD REQUEST**<br>No se proporcionan los parámetros correctamente|Mensaje de Error|
|deleteConferencia()|200|**OK**| |