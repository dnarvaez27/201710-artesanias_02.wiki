|Item|Descripción|
|-------------------------------|-----------|
|Id caso de uso:                |CU0|
|Nombre caso de uso:            |Registro de Usuarios|
|Autor:                         |David Narvaez|
|Actor:                         |Usuario: {Cliente, Organizador, Artesano}|
|Resumen:                       |Se realiza un registro de un usuario ( Cliente, Organizador, Artesano ) en la base de datos, con diferentes permisos y roles, dependiendo del tipo de usuario|
|Pre-condición:                 | Ninguna |
|Curso básico de eventos:       |   |
|                               |1. El usuario solicita registrarse en la base de datos|
|                               |2. El sistema despliega las opciones del tipo de usuarios|
|                               |3. El usuario elige un tipo de usuario, el cual desempeñará|
|                               |4. El sistema continua con el registro, desplegando un formulario para la captación de la información|
|                               |5. El usuario ingresa la información solicitada|
|                               |7. Se registra el usuario en la base de datos|
|Flujo de eventos de excepción: |   |
|                               |En el paso 5, si ya existe un usuario registrado ( correo/login ) con ese rol, se informa que ya existe un usuario registrado con esas credenciales |
|                               |En el paso 5, si la información no cumple con los criterios básicos (Cumplir con la edad de registro, Formulario completo, etc ), se informa al usuario y se pide que rectifique la información|