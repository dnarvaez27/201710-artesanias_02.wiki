|Item|Descripción|
|---|---|
|Id caso de uso:|CU5|
|Nombre caso de uso:|Comprar una boleta ( Cliente )|
|Autor:|Miller Andrés Trujillo|
|Actor:|Usuario cliente|
|Resumen:|Se realiza la compra de una boleta para una feria especificada, se registra la información en la base de datos y se otorga la información de la boleta al cliente.|
|Precondición:|El cliente y la feria a la que desea asistir deben existir y estar vigentes|
|Curso básico de eventos:||
||1. El cliente ingresa en la plataforma.|
||2. El sistema lo lleva al panel principal del cliente.|
||3. El cliente selecciona la opción de comprar una boleta.|
||4. El sistema despliega un formulario para recopilar la información acerca de la compra.|
||5. El cliente rellena el formulario y lo envía.|
||6. El sistema verifica la validez de la información.|
||7. El sistema persiste la información dada.|
||8. El sistema muestra la información al cliente de su boleta.|
|Flujo de eventos de excepción:||
||En el paso 6, si se ingreso una feria que no existe o que ya terminó, el sistema deberá informar al usuario y no hará la compra de la boleta.|
||En el paso 1, si el cliente ingreso mal el nombre de usuario o la contraseña, no se dará el ingreso a la plataforma y el sistema debe informar que ingreso un dato no existente.|