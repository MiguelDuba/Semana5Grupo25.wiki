## Pros y contras de las herramientas Cypress y Kraken


### Cypress
| Pros | Contras |
|------|-------|
| Los pasos son más fáciles de crear en el código | Más lenta la ejecución ya que ejecuta escenarios secuencialmente |
| Existe documentación y ejemplos que permiten ser guía para pruebas |  |
| Permite una validacion de los elementos presentes de la pagina de manera especifica, no solo con el hecho de que este una tabla sino que ademas cuantos elementos tiene esta | En ocaciones al necesitar tanta especificacion puede ser bastante dificil formar una prueba |
|  |  |

### Kraken
| Pros | Contras |
|------|-------|
| Mayor facilidad para reutilizar código por medio de lenguajes de especificación | Dificultad para conseguir documentación y soporte si hay errores de ejecución |
| Más rápida la ejecución ya que puede ejecutar escenarios en paralelo | Puede haber conflictos entre escenarios si se ejecutan en paralelo |
| Durante la ejecución se puede dar tiempo de espera largo para inspeccionar la página y referenciar el elemento buscado | Si se tiene una página que actualiza los campos dinámicamente no se puede referenciar el campo con el id |
| Al ejecutar escenarios en paralelo estos se pueden conectar entre si y esperar la respuesta del otro para evitar errores |  |
| Permite una especificacion desacoplada del lenguaje o navegador que se use | La documentacion no especifica mas ecsenarios de uso ademas de que no hay ejemplos que permitan absorver la herramienta mas facilmente |
|  |  |

