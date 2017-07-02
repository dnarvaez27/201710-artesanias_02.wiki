|Item|Descripción|
|---|---|
|Id caso de uso:|CU9|
|Nombre caso de uso:|Consultar Artesanías|
|Autor:|Miller Andrés Trujillo|
|Actor:|Usuario: Cliente, Artesano u organizador|
|Resumen:|Un Usuario consulta el conjunto de artesanias y/o obras de un artesano especifico.|
|Precondición:|El usuario, el artesano y las respectivas artesanias existen.|
|Escenario:|El usuario desconoce el artesano que desea ver|
|Curso básico de eventos:||
||1. El usuario ingresa a la plataforma.|
||2. El sistema redirecciona a el usuario al panel principal.|
||3. El usuario solicita la lista de artesanos.|
||4. El sistema le muestra la lista de artesanos.|
||5. El usuario selecciona un artesano.|
||6. El sistema direcciona al usuario al perfil del artesano.|
||7. El usuario selecciona el conjunto de artesanias.|
||8. El sistema muestra la lista de artesanias del artesano dado.|
|Escenario 2:|El usuario conoce el artesano que desea ver.|
||1. El usuario ingresa a la plataforma.|
||2. El sistema redirecciona a el usuario al panel principal.|
||3. El usuario solicita un artesano.|
||4. El sistema despliega un formulario para la busqueda.|
||5. El usuario rellena el formulario con los datos del artesano.|
||6. El sistema direcciona al usuario al perfil del artesano.|
||7. El usuario selecciona el conjunto de artesanias.|
||8. El sistema muestra la lista de artesanias del artesano dado.|
|Flujo de eventos de excepción:||
||En el paso 1 de ambos escenarios, si el cliente ingreso mal el nombre de usuario o la contraseña, no se dará el ingreso a la plataforma y el sistema debe informar que ingreso un dato no existente.|
||En el escenario 2, si no existe el artesano, el sistema debe informar al cliente que no existe tal artesano.|