
# Generación de escenarios con Faker

## Descripción de la herramienta

Faker es una de las herramientas más conocidas entre las opciones que existen para generar datos falsos de forma automática dentro de una aplicación.

### Uso de la herramienta

Para cypress se realizo la utilización de los datos que genera faker dentro de su API de opciones.
Para los escenarios se generaron los siguientes datos
* Tags -> 30 estrategias por 3 escenarios cada uno con los 10 tipos de cada estrategia entrategias (90 total)
* Pages -> 30 estrategias por 2 escenarios cada uno con los 10 tipos de cada estrategia entrategias (60 total)


### Datos a priori

#### Tags
Dentro de la suit de tags se encuentra el path data en el cual se encuentran 2 elementos uno para data valida y el siguiente para data invalida. El cual es un scrip el cual genera la data usando una pila como contador y funciones de faker previamente definidas.

![image](https://user-images.githubusercontent.com/31944043/119270931-c7807200-bbc4-11eb-8ac2-212fb4aebb34.png)

_Para mas informacion de como ejecutar revisar el readme de tags._ [tags read.me](https://github.com/jandresboyaca/TestingAutomation/blob/main/cypress/integration/tags/README.md)


#### Pages
Dentro de la suit de pages se encuentra el path data-pool en el cual se encuentra el archivo "data-pool.js", el cual genera la data usando las funciones de faker previamente definidas.

_Para mas informacion de como ejecutar revisar el readme de pages._ [pages read.me](https://github.com/jandresboyaca/TestingAutomation/blob/main/cypress/integration/pages/README.md)

### Datos pseudo aleatorios
#### Tags
Dentro de los scripts de datos se hace uso de la misma funcion mostrada previamente pero en este caso , la data se genera una vez el escenario se va ejecutar.
<br>
![image](https://user-images.githubusercontent.com/31944043/119271004-1f1edd80-bbc5-11eb-9e95-93e978539484.png)

Antes de realizar el export de la data se llena un arreglo de datos con los datos generados en el momento antes de ejecutar la prueba.


### Datos aleatorios
#### Tags
Dentro de los scrips de datos esta vez la iteracion de la pila se genera con faker pero esta vez no se retorna el valor si no la funcion misma, de esta manera cuando sean aleatorios no se llamaran el valor si no la funcion.
<br>
![image](https://user-images.githubusercontent.com/31944043/119271116-b5eb9a00-bbc5-11eb-9cd2-04af63fa53ad.png)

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
