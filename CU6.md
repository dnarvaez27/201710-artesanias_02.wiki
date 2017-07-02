|Item|Descripción|
|---|---|
|Id caso de uso:|CU6|
|Nombre caso de uso:|Consultar ferias|
|Autor:|Iván Salazar|
|Actor:|Cliente,Organizador,Artesano|
|Resumen:|Se permite consultar las ferias en la base de datos|
|Precondición:|Ninguna|
|Curso básico de eventos:|1-Un actor solicita información sobre las ferias que se están realizando|
||2-El sistema se encarga de buscar en la base de datos y dar todas las ferias que se encuentran en el sistema|
||3-El actor puede pedir información de una feria especifica de las ofrecidas en el paso 2 por el sistema.|
||4-El sistema se encarga de enviar el DTO al solicitante|
|Flujo de eventos de excepción:|205- información no contenida|
||400-Bad rquest|
||408-Request time out|
||409-Conflict|
