## Descripción de la estrategia para las pruebas en Cypress - Semana 7

### Introducción

En este informe, se analizará detalladamente la suite de pruebas implementada en Cypress para la implementación de pruebas en 120 escenarios (40 escenarios por 3 estrategias de prueba) en el CMS Ghost. El objetivo principal de estas pruebas es evaluar las funcionalidades de Iniciar sesión, crear miembro, crear página, crear post, manejo de staff y crear y editar tags, a través de la interfaz de usuario. Además, conservando las decisiones de diseño de pruebas para la semana anterior, se monta en la nube una versión de Ghost para este sprint. Para realizar este análisis, se abordarán aspectos como los tipos de datos utilizados, la arquitectura, los oráculos de las pruebas, el uso de patrones de diseño y la diversidad de datos en las pruebas.

### Arquitectura del Proyecto

La arquitectura de esta suite de pruebas en Cypress está basada en los resultados y en los diseños de las pruebas para los sprints de las semans 5 y 6, y está organizada en carpetas que reflejan la estructura de las funcionalidades a probar, como iniciar sesión, crear miembro, crear página, crear post, manejar staff y manejar tags. Se emplea el patrón Given When Then con lenguaje Gherkin, facilitando la comprensión y la colaboración entre desarrolladores. Además, se implementa un patrón de diseño Page Object para organizar las interacciones con la interfaz de usuario y fomentar la reutilización del código. Finalmente, se agregan las estrategias de generación de pool de datos a priori, pool de datos pseudo aleatorio dinámico y pool de datos aleatorio.

### Patrón Given-When-Then y Page Object

Como consecuencia de las pruebas diseñadas para la semana 5 y 6, el patrón Given-When-Then se implementa de manera clara y estructurada en los escenarios de prueba escritos en Gherkin que corresponden al sprint de esta semana. Igualmente, el patrón de diseño Page Object se emplea en la implementación del código Cypress. Para las diferentes funcionalidades, la clase encapsula las interacciones, proporcionando métodos para acciones específicas, como llenar campos, hacer clic en botones y validar resultados. Este enfoque mejora la modularidad y facilita el mantenimiento del código al centralizar las interacciones con la interfaz de usuario. El lenguaje Gherkin se utiliza para escribir escenarios de prueba de forma clara y comprensible. Los escenarios están estructurados en pasos Given-When-Then, lo que permite una fácil interpretación de las acciones y expectativas de cada prueba. El uso de Gherkin fomenta la colaboración entre los miembros del equipo al proporcionar una sintaxis común que puede ser entendida tanto por desarrolladores como por profesionales de pruebas.

### Tipo de datos utilizados - Pools de datos

#### Pool de datos "A Priori"

Se utiliza un conjunto de datos a priori, definido manualmente en archivos JSON generados mediante Mockaroo. Estos datos representan casos de prueba específicos que se espera cubran los diversos escenarios de uso. El oráculo de estas pruebas se basa en la comparación de resultados con los valores predeterminados.

#### Pool de datos (pseudo) aleatorio - dinámico

Se implementa un pool de datos dinámico mediante el uso de una API generada en Mockaroo. En tiempo de ejecución, la prueba consulta esta API para obtener datos pseudo aleatorios. El oráculo se establece comparando los resultados obtenidos con los valores esperados.

#### Pool de Datos Aleatorio

Se utiliza el paquete Faker para generar datos de manera aleatoria durante la ejecución de las pruebas. Este enfoque proporciona variedad en los datos de entrada y evalúa cómo la aplicación maneja diferentes situaciones, como los límites de datos que se pueden ingresar en un campo (pruebas de carga) o el tipo de datos que se ingresan en un campo (pruebas de robustez). El oráculo se basa en la consistencia de las respuestas ante datos aleatorios.

La diversidad de datos se logra mediante la implementación de tres pools de datos distintos: a priori, pseudo aleatorio dinámico y aleatorio. Cada pool aborda escenarios específicos, como datos válidos, datos inválidos y datos en los límites. Se espera que esta diversidad garantice una cobertura exhaustiva de casos de prueba, identificando posibles problemas en la manipulación y validación de datos por parte de la aplicación. El pool de datos a priori se agregó mediante un archivo JSON generado en Mockaroo, y representa a los datos genrados manualmente desde la semana 5; el pool de datos dinámico se generó mediante la implementación de una API, también en Mockaroo, el cual fue útil para poder generar textos más acordes con las pruebas, espcíficamente para las funcionalidades de crear página y crear post, en los cuales se agregan párrafos más largos de manera automática, lo cual a su vez permite comprobar las funcionalidades de la aplicación. Por su parte, el pool de datos aleatorios se implemetó con la librería Faker. Con el pool de datos aleatorios, se consiguieron hacer pruebas de límites al ingresar datos en los campos correspondientes a correos electrónicos y URLs.

### Relación entre los oráculos de las pruebas y los pools de datos

#### Pruebas con pool de datos A Priori

El or+aculo para este pool de datos es un oráculo especificado, pues se basa en la comparación de resultados con los valores predeterminados establecidos manualmente. Se espera que la aplicación genere resultados coherentes y consistentes con los datos definidos a priori.

#### Pruebas con pool de datos Pseudo Aleatorio Dinámico

El oráculo para este pool de datos es un oráculo derivado, ya que se infieren a partir de las respuestas obtenidas dinámicamente de la API Mockaroo y se centran en la consistencia de las respuestas obtenidas durante la ejecución de las pruebas. No necesariamente se derivan de manera directa de una especificación, pero se infieren a partir del comportamiento del sistema en respuesta a los datos generados dinámicamente.

#### Pruebas con Pool de Datos Aleatorio

El oráculo para este pool de datos es un oráculo implícito, pues se basa en la coherencia de las respuestas ante datos aleatorios generados por la librería Faker. No obedecen a una especificación o modelo predefinido, sino que se infieren a partir del conocimiento general sobre cómo debería comportarse el sistema frente a datos aleatorios y pruebas de carga y estrés.

### Conclusiones

La incorporación de pools de datos en la estrategia de pruebas durante el sprint de esta semana implicó incorporar una diversificación de datos para nuestras pruebas a través de los pools a priori, pseudo aleatorio dinámico y aleatorio, lo cual ha enriquecido significativamente la cobertura de escenarios de prueba y ha proporcionado también ventajas clave para evaluar la robustez y confiabilidad del sistema. El uso de pools de datos ha permitido abordar una amplia gama de situaciones, desde casos de prueba específicos definidos a priori hasta datos generados dinámicamente y aleatorios. Esta diversidad asegura que las pruebas evalúen de manera completa las capacidades de la aplicación y detecten posibles problemas en diferentes contextos.

También encontramos que el pool de datos aleatorio, generado con herramientas como Faker, facilita la realización de pruebas de límites. Particularmente, con la librería Faker, se pudieron hacer pruebas de límites y de robustez, con las cuales se encontraron errores en los formularios de crear miembro y crear post, al ingresar datos inválidos o largos en diferentes campos. Igualmente, al evaluar cómo la aplicación maneja datos aleatorios, como direcciones de correo electrónico y URLs, proporciona información valiosa sobre la capacidad del sistema para procesar entradas extremas. Además, la generación dinámica de datos pseudo aleatorios ha sido útil para simular cargas de información realista en casos como la creación de páginas y publicaciones. De igual manera, los monkeys y los rippers podrían completar muy bien este tipo de pruebas.

En cuanto a Mockaroo, hemos encontrado que la capacidad de generar datos dinámicos mediante una API ha demostrado ser especialmente valiosa de la mano con los patrones Page Object y Given When then, que permiten mantener el código de las pruebas de una manera práctica. En entornos ágiles donde los requisitos pueden cambiar rápidamente, esta flexibilidad para adaptarse a escenarios de prueba modificados sin redefinir manualmente conjuntos de datos es esencial. Esto agiliza el proceso de prueba y garantiza que las pruebas sean siempre relevantes. De igual modo, la separación de datos de prueba del código de prueba a través de pools facilita el mantenimiento del conjunto de pruebas. Actualizar o agregar nuevos escenarios de prueba se vuelve más sencillo, ya que los datos están centralizados y no entrelazados directamente con la lógica de las pruebas.

Finalmente, podemos resaltar que el uso estratégico de pools de datos ha mejorado la calidad y la efectividad de las pruebas en la suite de Cypress para el CMS Ghost que hemos diseñado durante los sprints pasados porque proporciona una visión más completa del comportamiento de la aplicación bajo diversas condiciones y asegura también que el sistema esté preparado para enfrentar escenarios del mundo real de manera confiable. Esta estrategia demuestra ser esencial para garantizar la calidad y la integridad del software en un entorno dinámico de desarrollo.


### Nota:

Con base en el diseño de las pruebas para este sprint, y al tratarse de unas pruebas de carga en las que se exige a la apliacación para encontrar fallas, se espera que fallen 8 escenarios de prueba, 3 en la funcionalidad Crear Miembro y 5 en la funcionalidad Crear Post. Adjuntamos las fallas en dichas funcionalidades al ejecutar las pruebas, **las cuales fueron reportadas consecuentemente en el sistema de registro de incidencias de este repositorio**:

![image](https://github.com/CamiloCastro-MISO/GHOST_ABP_Grupo14_Semana7/assets/142316799/47adb016-0e3e-42ea-86b4-b973b0993cb6)
