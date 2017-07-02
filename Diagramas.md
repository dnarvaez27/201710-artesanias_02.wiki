# Diagramas
* [Diagrama UML Inicial](#diagrama-uml-inicial)
* [Diagrama DTO](#diagrama-dto)  

### Diagrama UML Inicial
![Diagrama Inicial](https://github.com/Uniandes-isis2603/artesanias_02/blob/master/Documentacion/Artesanias-UML.jpeg)

***

|Status|Elemento|Comentario|
|----|--------|----------|
|:heavy_check_mark:|Feria tiene un conjunto de Espacio(s) y un Espacio puede ser parte de más de una Feria.| Sobra el Rombo de Espacio a Feria. Es una relación muchos a muchos|
|:heavy_check_mark:|Feria tiene un conjunto de Conferencias y una Conferencia solo es parte de una Feria.|Con el Rombo Negro significa que para crear una conferencia debo seleccionar primero una feria.|
|:heavy_check_mark:|Espacio | Se refiere a un sitio dentro de una ciudad? Por ejemplo, corferias? |
|:heavy_check_mark:|Pabellón| Stand y Salón deberían tener una relación hacia el pabellón donde está pero no debería ser pabellón el dueño con los rombos negros.|
|:heavy_check_mark:|Boleta | Está definido como una enumeración. No se entiende. Se refiere a qué? Cómo se puede saber para que día es la boleta y de qué tipo es? |
| | Artesano-Stand| Por qué la relación entre artesano y stand es 0..1?| |

### Diagrama DTO
![Diagrama DTO](https://github.com/Uniandes-isis2603/artesanias_02/blob/master/Documentacion/Artesanias-UML-DTO.jpeg)

***

# Glosario de Términos
|Elemento|Descripción|Comentario|
|---|---|---|
|Artesano|Creador de una o varias artesanías||
|Feria|evento en el que se presentan uno o varios artesanos||
|Conferencia|Evento en el que se presentan uno o más conferencistas||