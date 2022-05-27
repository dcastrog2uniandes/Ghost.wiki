# Cypress

## Instalar Cypress
Dado que la instalación de Cypress tiene un tamaño significativo, se recomienda que, por lo general, quien vaya a utilizar un proyecto de Cypress cuente con las herramientas de forma global en su máquina. 
1. Ejecute el siguiente comando para instalar Cypress de manera global: <br>
```
npm install -g cypress
```

## Ejecutar pruebas E2E con Cypress

### Para ejecutar las pruebas tiene las siguientes dos opciones:<br>
1. Modo headless: ingrese a la carpeta ```Ghost/Cypress/cypress``` y ejecute el siguiente comando: <br>
    ```
    cypress run --headless
    ```
1. Modo aplicación: ejecute el siguiente comando desde cualquier ubicación:<br>
    ```
    cypress open
    ```
    Seleccione la carpeta ```Ghost/Cypress/cypress/integration/``` y vera que se listan todos los escenarios definidos para las pruebas, seleccione el que desea ejecutar