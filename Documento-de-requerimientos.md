# Documento de especificación de Requerimientos

|  Elemento  |   Descripción   |
|------------|-----------------|
|Versión 1.0 |Inicial básica   |
|Fecha       |Marzo 2 del 2017 |
|Autor       |Seneca Kernel    |

* [Requerimientos](Requerimientos)  
* [Lista de Chequeo](Lista_de_Chequeo)
* [Contexto](#contexto)  
* [Alcance](#alcance)  
* [Reglas de Negocio](#reglas-de-negocio)  
* [Otras Restricciones](#otras-restricciones)  
* [Glosario de términos](Diagramas)  

## Contexto  
El Ministerio de la Cultura de Colombia organiza ferias artesanales o de artesanías en distintas ciudades del país y en ciudades alrededor del mundo donde el país tiene embajadas importantes. El Propósito es apoyar a los artesanos nacionales, mostrar la cultura y calidad de las artesanías que se realizan. Estas ferias son una ventana para el comercio y el intercambio de saberes artesanales. Quizás la feria más importante es la que se realiza a fin de año en Bogotá en donde participan artesanos de todas las regiones del país (alrededor de 1500) y también de otros países que se presentan en el pabellón internacional. La feria que se hace en Berlín es muy concurrida. Allí se presentan más o menos 150 artesanos de distintas regiones de Colombia. La organización de una feria artesanal es un proceso complejo y por esta razón el ministerio de Cultura quiere contar con una aplicación que le ayuda en la organización de los ferias y en su ejecución.

## Alcance  
El ideal es atrapar a todas las personas con la belleza de las artesanías. Por tanto, se diseñará un medio a través del cual se logra difundir la cultura material de las artesanías. El portal, permitirá a Organizadores promover sus ferias artesanales con el mayor detalle posible. Además se apoyará en la logística del evento a través de la venta de boletas para dichos eventos, del cual se obtendrá un porcentaje de la venta como retribución.  
Los artesanos toman un papel importante en la realización de estas ferias, de tal manera que también tienen una vitrina en el portal para mostrar su trabajo y sus obras.  
El cliente final, el espectador, a través del portal, podrá consultar ferias anteriores, actuales y futuras. El cliente podrá registrarse para recibir información de eventos y para comprar boletas para una feria en especifico.

## Reglas de negocio
* Para promocionar una feria a través del portal, el organizador debe pasar por un registro básico
* Durante la creación de una feria en el portal, las fechas de inicio de dicho evento deben ser por lo menos una ( 1 ) semana después de la creación de este.
* El porcentaje de retribución por los servicios prestados a través del portal, se obtiene por medio de la venta de boletas. El porcentaje será del 10% por cada boleta vendida. _En caso que el festival no maneje boletería, se acordará un pago con el organizador por los servicios prestados_
* Para la compra de boletas por parte de los espectadores, estos deberán registrarse en el portal y cumplir con los requisitos mínimos para realizar compras por Internet ( i.e: Tener edad legal, contar con medios de pago electrónico, etc ). _En caso que el evento no maneje boletería, se realizará un registro con el fin de calcular la cota máxima del evento_
* En caso de cancelación de una Boleta por parte de un espectador, se procede a devolver el dinero correspondiente menos el porcentaje especificado anteriormente.
* En caso de cancelación de un evento por parte de un organizador, se cobrará una multa que se evalúa dependiendo el caso
  
## Otras Restricciones
* Los espectadores registrados, no podrán comprar más boletas de las que se encuentran en _Stock_
* Para que una feria sea validada, deberá llenar a totalidad el contenido de esta:
  * Nombre
  * Lugar
  * Descripción
  * Al menos un artesano o conferencista
  * ...