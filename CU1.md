|Item|Descripción|
|---|---|
|Id caso de uso:|CU1|
|Nombre caso de uso:|Crear una Feria|
|Autor:|Miller Andrés Trujillo|
|Actor:|Organizador|
|Resumen:|El organizador crea una nueva feria en el sistema definiendo el lugar donde se dará.|
|Precondición:|El organizador y el lugar donde se dará la fería deben existir|
|Curso básico de eventos:||
||1. El organizador ingresa a la plataforma.|
||2. El sistema lo lleva al panel principal.|
||3. El organizador solicita registrar una nueva feria.|
||4. El sistema despliega un formulario para registrar una nueva feria.|
||5. El organizador completa el formulario.|
||6. El sistema verifica la integridad de la información.|
||7. El sistema registra en la base de datos la nueva feria.|
|Flujo de eventos de excepción:||
||En el paso 6 si el usuario ingreso un espacio que no existe para realizar la feria, se informa que no existe un espacio registrado con tal nombre e información.|