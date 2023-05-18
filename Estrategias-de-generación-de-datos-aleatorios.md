Para la generacion de datos aleatorios sobre los test de ghost, se implementaron las tres estrategias (Apriori, Pseudo aleatorio y aleatorio) sobre los escenarios de pruebas que ya habíamos planteado en la semana 5, y en ambas herramientas, tanto Cypress como Kaken.

A continuación se describe el proceso utilizado para implementar cada herramienta:

- A-priori: para la estrategia a-priori se hizo uso de los datos generados por la herramienta Mockaroo. Se definió una estructura que tuviera un conjunto completo de los datos usados en nuestros escenarios de prueba (Nombres, correos, contraseñas, colores.. etc). Esta base de datos se descargo en un archivo json, y al momento de generar la prueba hay una función que retorna uno de los registros de esa base de datos aleatoriamente, y basado en ese registro procede a diligenciar los campos de nuestros escenarios de prueba.

- Pseudo: para la estrategia de generacion pseudo aleatoria, también hicimos uso de mockaroo, solo que esta vez nos apoyamos de la facilidad que tiene para generar un api que retorne datos aleatoriamente en cada llamado. De igual forma, también creamos una función que realiza un fech al api de mockaroo y obtiene un conjunto de datos aleatorios en cada ejecución de nuestros test.

- Random: para el caso de la estrategia de generacion aleatoria, se hizo uso de la integración que tiene Kraken con la librería Faker, para generar dentro de las especificaciones de Gerkin, los datos que se diligencian en los formularios. En el caso de Cypress, se instalo la librería por aparte y en cada prueba se generan los datos al inicio y se asignan durante la ejecución de la prueba. 

