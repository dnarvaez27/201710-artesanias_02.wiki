|Item|Descripción|
|-------------------------------|-----------|
|Id caso de uso:                |CU4|
|Nombre caso de uso:            |Agregar artesanía|
|Autor:                         |David Narvaez|
|Actor:                         |Artesano|
|Resumen:                       |Se agrega una artesanía al artesano autor de ella|
|Pre-condición:                 |El artesano se encuentra registrado|
|Curso básico de eventos:       |   |
|                               |1. El artesano solicita agregar una artesanía de su autoría a la base de datos |
|                               |2. El sistema despliega un formulario captador de la información de la artesanía |
|                               |3. El artesano ingresa la información requerida |
|                               |4. El sistema agrega la artesanía como obra del Artesano en la base de datos |
|Flujo de eventos de excepción: |   |
|                               |En el paso 3, si ya existe una artesanía autoría del artesano con el nombre dado, se informa del error al Artesano |
||...|