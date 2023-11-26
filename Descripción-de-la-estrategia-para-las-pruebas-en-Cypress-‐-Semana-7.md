## Descripción de la estrategia para las pruebas en Cypress - Semana 7

### Introducción

En este informe, se analizará detalladamente la suite de pruebas implementada en Cypress para la implementación de pruebas en 120 escenarios (40 escenarios por 3 estrategias de prueba) en el CMS Ghost. El objetivo principal de estas pruebas es evaluar las funcionalidades de Iniciar sesión, crear miembro, crear página, crear post, manejo de staff y crear y editar tags, a través de la interfaz de usuario. Además, conservando las decisiones de diseño de pruebas para la semana anterior, se monta en la nube una versión de Ghost para este sprint. Para realizar este análisis, se abordarán aspectos como los tipos de datos utilizados, la arquitectura, los oráculos de las pruebas, el uso de patrones de diseño y la diversidad de datos en las pruebas.

### Arquitectura del Proyecto

La arquitectura de esta suite de pruebas en Cypress está basada en los resultados y en los diseños de las pruebas para los sprints de las semans 5 y 6, y está organizada en carpetas que reflejan la estructura de las funcionalidades a probar, como iniciar sesión, manejar tags, entre otras. Se emplea el patrón Given When Then con lenguaje Gherkin, facilitando la comprensión y la colaboración entre desarrolladores. Además, se implementa un patrón de diseño Page Object para organizar las interacciones con la interfaz de usuario y fomentar la reutilización del código.

### Tipo de datos utilizados

#### Pool de datos "A Priori"

Se utiliza un conjunto de datos a priori, definido manualmente en archivos JSON generados mediante Mockaroo. Estos datos representan casos de prueba específicos que se espera cubran los diversos escenarios de uso. El oráculo de estas pruebas se basa en la comparación de resultados con los valores predeterminados.

#### Pool de datos (pseudo) aleatorio - dinámico

Se implementa un pool de datos dinámico mediante el uso de una API generada en Mockaroo. En tiempo de ejecución, la prueba consulta esta API para obtener datos pseudo aleatorios. El oráculo se establece comparando los resultados obtenidos con los valores esperados.

#### Pool de Datos Aleatorio

Se utiliza el paquete Faker para generar datos de manera aleatoria durante la ejecución de las pruebas. Este enfoque proporciona variedad en los datos de entrada y evalúa cómo la aplicación maneja diferentes situaciones, como los límites de datos que se pueden ingresar en un campo (pruebas de carga). El oráculo se basa en la consistencia de las respuestas ante datos aleatorios.

### Patrón Given-When-Then y Page Object

Como consecuencia de las pruebas diseñadas para la semana 5 y 6, el patrón Given-When-Then se implementa de manera clara y estructurada en los escenarios de prueba escritos en Gherkin que corresponden al sprint de esta semana. Igualmente, el patrón de diseño Page Object se emplea en la implementación del código Cypress. Para las diferentes funcionalidades, la clase encapsula las interacciones, proporcionando métodos para acciones específicas, como llenar campos, hacer clic en botones y validar resultados. Este enfoque mejora la modularidad y facilita el mantenimiento del código al centralizar las interacciones con la interfaz de usuario. El lenguaje Gherkin se utiliza para escribir escenarios de prueba de forma clara y comprensible. Los escenarios están estructurados en pasos Given-When-Then, lo que permite una fácil interpretación de las acciones y expectativas de cada prueba. El uso de Gherkin fomenta la colaboración entre los miembros del equipo al proporcionar una sintaxis común que puede ser entendida tanto por desarrolladores como por profesionales de pruebas.

### Pools de datos

La diversidad de datos se logra mediante la implementación de tres pools de datos distintos: a priori, pseudo aleatorio dinámico y aleatorio. Cada pool aborda escenarios específicos, como datos válidos, datos inválidos y datos en los límites. Se espera que esta diversidad garantice una cobertura exhaustiva de casos de prueba, identificando posibles problemas en la manipulación y validación de datos por parte de la aplicación. El pool de datos a priori se agregó mediante un archivo JSON generado en Mockaroo, y representa a los datos genrados manualmente desde la semana 5; el pool de datos dinámico se generó mediante la implementación de una API, también en Mockaroo, el cual fue útil para poder generar textos más acordes con las pruebas, espcíficamente para las funcionalidades de crear página y crear post, en los cuales se agregan párrafos más largos de manera automática, lo cual a su vez permite comprobar las funcionalidades de la aplicación. Por su parte, el pool de datos aleatorios se implemetó con la librería Faker. Con el pool de datos aleatorios, se consiguieron hacer pruebas de límites al ingresar datos en los campos correspondientes a correos electrónicos y URLs.

### Oráculos de las Pruebas

#### Pruebas con Pool de Datos A Priori

Los oráculos se basan en la comparación de resultados con los valores predeterminados establecidos manualmente. Se espera que la aplicación genere resultados coherentes y consistentes con los datos a priori definidos.

#### Pruebas con Pool de Datos Pseudo Aleatorio Dinámico

Los oráculos se centran en la consistencia de las respuestas obtenidas de la API Mockaroo. Se espera que la aplicación maneje de manera efectiva los datos generados dinámicamente durante la ejecución de las pruebas.

#### Pruebas con Pool de Datos Aleatorio

Los oráculos se basan en la coherencia de las respuestas ante datos aleatorios generados por el paquete Faker. Se busca evaluar cómo la aplicación gestiona la variabilidad en los datos de entrada y si produce resultados esperados de manera consistente.

### Conclusiones

En conclusión, la suite de pruebas implementada con Cypress sobre el CMS Ghost para esta semana demuestra una estrategia completa y diversificada. La combinación de pools de datos a priori, pseudo aleatorio dinámico y aleatorio proporciona una cobertura integral de escenarios de prueba. La arquitectura del proyecto, el uso de patrones Given-When-Then y Page Object, así como el lenguaje Gherkin, contribuyen a la legibilidad, mantenibilidad y colaboración efectiva entre los miembros del equipo. De igual modo, la diversidad de datos en las pruebas permite identificar posibles problemas en la aplicación relacionados con la manipulación y validación de datos. Igualmente, los oráculos establecidos para cada pool se centran en la coherencia y consistencia de las respuestas, brindando confianza en la robustez y confiabilidad de la funcionalidad probada.

En resumen, la estrategia de pruebas implementada sigue las mejores prácticas, aborda una variedad de escenarios y ofrece una sólida base para garantizar la calidad y el rendimiento del manejo de las funcionalidades consideradas en los 120 escenarios del CMS Ghost que se probaron durante el sprint de pruebas de la semana 7.