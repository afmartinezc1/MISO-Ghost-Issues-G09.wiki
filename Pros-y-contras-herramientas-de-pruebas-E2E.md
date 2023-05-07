## Pros y contras generales de automatización de pruebas E2E (ya sea con Cypress o con Kraken)

| Pros | Contras |
| --- | --- |
| Aprovechan los tiempos muertos de las máquinas. Permite ejecutar una prueba de un flujo muy extenso ante un cambio en la aplicación (que no involucre mucho la interfaz) y poder revisar los resultados sin necesidad de hacer dicha prueba manualmente. | Muy acoplado a la interfaz de usuario: cualquier cambio en alguna clase o id del html puede hacer que se rompan las pruebas. Esto se mitiga un poco utilizando el patrón de pageObject; pero, de todos modos el pageObject sigue acoplado a la interfaz. |
| Promueven la calidad del código del lado del front end, ya que la prueba misma pueda obligar a que los selectores de los elementos de la interfaz estén bien definidos y estructurados. | La introducción de tiempos manuales puede hacer que las pruebas se vuelvan “flaky” |
| Estas herramientas permiten revisar screenshots de los pasos de las pruebas de manera fácil  | La construcción de la prueba demanda mucho tiempo, ya que hay que ir recorriendo las vistas e ir ubicando los selectores manualmente. |
|  | La curva de aprendizaje de estas herramientas puede ser alta |

### Pros y contras específicos de Cypress
| Pros | Contras |
| --- | --- |
| La interfaz de Cypress permite correr los tests de manera muy amigable y rápida | No tiene integración con Gherkin que facilita las prácticas BDD (behavioral driven development) |
|   | Errores no controlados en la aplicación hacen que la prueba se pare aún cuando el error no es bloqueante |

### Pros y contras específicos de Kraken
| Pros | Contras |
| --- | --- |
| Tiene integración con Gherkin que facilita las prácticas BDD (behavioral driven development) | Requiere de un módulo como “chai” para la validación del oráculo de pruebas. (const { expect } = require("chai")) |
| Permite involucrar a personas del negocio en la construcción de las pruebas y de la misma aplicación si utilizamos BDD | Solo se puede correr una prueba a la vez y requiere que si se tienen varias pruebas se tengan que colocar en la carpeta "features" una a la vez.  |
| Permite reutilizar los mismos pasos para la ejecución de diferentes pruebas con lo cual reducimos la duplicidad del código | La instalación de la herramienta puede en algunos casos no ser tan trivial (requiere instalar Android Studio aún cuando lo que se va a probar sea unicamente una aplicación web) |
| Al aprovechar BDD podemos asegurarnos de tener siempre documentación actualizada de nuestra aplicación |   |