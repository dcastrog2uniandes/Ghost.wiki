# Monkeys-Cypress

El proyecto "monkey-cypress" fue desarrollado con el lenguaje de programación JavaScript. En particular, se usó la librería Cypress para poder ejecutar las pruebas E2E sobre un sitio web. Esta librería ofrece reportes del tipo "record & replay" por medio de videos que muestran el comportamiento en tiempo real de la aplicación web ante el listado de eventos que se ejecutan

Para ejecutar las pruebas exploratorias utilizando pruebas aleatorias automatizadas con Monkeys-Cypress ejecute los siguientes pasos:

* Descargue el repositorio de esta pagina ( [https://github.com/dcastrog2uniandes/Ghost.git](https://github.com/dcastrog2uniandes/Ghost.git) )
* Desde la consola de comandos ubíquese en la carpeta del repositorio dentro de la carpeta ```Monkeys/monkeys-cypress```
* Ejecutar los siguientes comandos:

### Instalar dependecias:
```
 npm install
```
### Ejecutar prueba 1
```
 cypress run -C monkey-config.json
```
### Ejecutar prueba 3
```
 cypress run -C smart-monkey-config.json
```
Una vez finalice la prueba en la carpeta ```Monkeys/monkeys-cypress/results```  quedará el reporte y el video del Monkey
 