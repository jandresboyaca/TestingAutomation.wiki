# Generación de escenarios con Cucumber-WebDriverIo

## Descripción de la herramienta

Para esta semana incluimos el uso de la herramienta de BDD Cucumber y a su vez para el respaldo de las instrucciones en lenguaje natural hicimos uso de WebDriverIo disponible para Node Js, que invoca la funcionalidad `selenium-webdriver` para el manejo del browser definido para las pruebas

## Generación de datos con la herramienta

### Uso de la herramienta

Para Cucumber utilizamos el apilado de datos proporcionado por los `Scenario Outline` que permiten utilizar tablas de datos definidas en los `Examples:` y definir en estas tablas tantas columnas como variables de entrada sobre la cantidad de escenarios definida por las filas se tenga; en esta sintaxis podemos utilizar el nombre de las columnas invocadas como variables así: `<SLUG>`

### Datos a priori

Los datos a priori dentro de la herramienta podemos definirlos en la tabla proporcionada en `Examples:`, para los diferentes escenarios desarrollados podremos ver data generada a priori de la siguiente manera: 

```bash
    Examples:
      | SLUG  |
      | slug1 |

    Examples:
      | NAME  |
      | Prueba1 |
```
### Datos aleatorios

Para la generación de los datos aleatorios en Cucumber hicimos uso de la librería ` "faker": "^5.5.3" ` , ya que esta nos permite generar cadenas de texto de forma aleatoria y por medio de ellas construir (nombres, tags y correos), también esta herramienta puede proporcionar generación de fechas aleatorias, números entre otras; debido a que la cantidad de filas que tengamos en las tablas `Examples:` define la cantidad de veces que será ejecutado nuestra funcionalidad incluimos en las tablas data con el numero de veces que queremos que se ejecute la funcionalidad así:

```bash
    Examples:
      | ID |
      | 1 |
      | 2 |
```

Y dentro del step definitions hacemos uso del método aleatorio de faker:

```bash
function generateFaker(ids) {
    return faker.name.firstName().toLowerCase() + faker.name.lastName().toLowerCase() + ids + "@test.com";
}
```

### Datos Dinamicos

Para poder crear el pool de datos (pseudo) aleatorio dinámico hacemos uso de las dos funcionalidades definidas anteriormente ya que indexamos datos aleatorios en escenarios definidos a priori de la siguiente forma: 

```bash
    Examples:
      | EMAIL  | ID |
      | prueba11@test.com | 1 |
```
