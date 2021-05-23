# Generación de escenarios con Cucumber-WebDriverIo

## Descripción de la herramienta

Para esta semana incluimos el uso de la herramienta de BDD Cucumber y a su vez para el respaldo de las instrucciones en lenguaje natural hicimos uso de WebDriverIo disponible para Node Js, que invoca la funcionalidad `selenium-webdriver` para el manejo del browser definido para las pruebas

## Generación de datos con la herramienta

### Uso de la herramienta

Para Cucumber utilizamos el apilado de datos proporcionado por los `Scenario Outline` que permiten utilizar tablas de datos definidas en los `Examples:` y definir en estas tablas tantas columnas como variables de entrada sobre la cantidad de escenarios definida por las filas se tenga; en esta sintaxis podemos utilizar el nombre de las columnas invocadas como variables así: `<SLUG>`

### Datos a priori

Los datos a priori dentro de la herramienta podemos definirlos en la tabla proporcionada en `Examples:`, para los diferentes escenarios desarrollados podremos ver data generada a priori de la siguiente manera: 

