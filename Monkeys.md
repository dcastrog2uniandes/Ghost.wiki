Para ejecutar las pruebas exploratorias utilizando pruebas aleatorias automatizadas se utilizó el Monkey test de Cypress.

Para ejecutarlo siga los siguientes pasos:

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
 