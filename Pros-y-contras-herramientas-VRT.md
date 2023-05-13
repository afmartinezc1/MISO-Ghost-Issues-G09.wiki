## Pros y contras generales de automatización de pruebas E2E (ya sea con Cypress o con Kraken)

| Pros | Contras |
| --- | --- |
| Permiten comparar de forma automática, las diferencias que pueden existir a raíz de un cambio en la GUI  | Un porcentaje muy alto de missmatch, no necesariamente significa que exista una incidencia, por lo cual de todas formas es necesario el trabajo humano para determinar si existe un error o no.  |

### Pros y contras específicos de resemble

| Pros | Contras |
| --- | --- |
| Tiene más posibilidades para modificar el reporte final, ya que este se genera de forma custom, mediante scripting dentro de la herramienta. Además gracias a esto, el reporte puede tener el alcance que el programador determine | La herramienta no genera el reporte automáticamente por lo cual, siempre es necesario programar manualmente desde 0 la salida. |
| Se puede hacer uso de varios navegadores para verificar las pruebas en distintos entornos |   |

### Pros y contras específicos de Backstop

| Pros | Contras |
| --- | --- |
| Genera automáticamente el reporte, y nos da métricas o asserts (Cumple/No cumple) cuando las capturas a comparar no sobrepasan el TreshHold qué este configurado. | Se basa en puppetier, lo que significa que solo se puede automatizar la prueba en el navegador chrome. |
|   | No permite modificar o customizar el reporte de manera simple, atando al desarrollador a las modificaciones preestablecidas por la librería.  |