# Semana 6: Pruebas de Regresión Visual en GHOST

Esta semana nos enfocamos en las pruebas de regresión visual comparando las versiones 5.72.2 y 4.44 de GHOST. El objetivo es analizar visualmente ambas versiones y generar un informe detallado de los hallazgos. Se decide utilizar las mismas funcionalidades, con enfoque en los pasos estratégicos de los mismos escenarios para la screenshots para las pruebas. Ver aquí las [funcionalidades](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki/Funcionalidades-Probadas-en-GHOST)

Para más detalles, consulta el [README del proyecto](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/README.md).

## Actividades Realizadas

1. **Modificación de scripts para la captura de pantallas:**
* [Kraken](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/kraken)
   - [Código de Escenarios](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/kraken/features)
* [Cypress](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/kraken)
   - [Código de Escenarios](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/cypress/cypress/e2e)


2. **Ejecución e implementación de pruebas en la nueva versión de Ghost:**
* [Kraken-2](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/kraken-2)
   - [Código de Escenarios](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/kraken-2/features)
* [Cypress 4.44](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/cypress-ghost-4.44)
   - [Código de Escenarios](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/cypress-ghost-4.44/cypress/e2e)

* [Kraken video](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/EbyUksKM_e9DtZHDtbCckUABJOLopTZDSI5bZG5P1bsIfA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=ggIbsm) 
* [Cypress Video](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/Ed2ITDbbUA1KiL-dh29y60ABdprZo88WmNS6C7Inl6Ae6A?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=FvL7xm)


3. **Pruebas VRT utilizando ResembleJS y BackstopJS:**
* [Resemble](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/resemble)
   - [Archivo de ejecución](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/resemble/index.js)
   - [Resultados de Pruebas](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/resemble/results/prueba)
   - [Compare](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/resemble/results/prueba/compare-escenario1_step_7.png)
   - [Informe HTML](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/resemble/results/prueba/report.html)
* [backstop](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/backstop)
   - [Archivo de ejecución](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/backstop/Test/backstop.json)
   - [Resultados de Pruebas](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/backstop/Test/bitmaps_test)
   - [Informe HTML](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/backstop/Test/html_report/index.html)



4. **Análisis ResembleJS y BackstopJS con Kraken y Cypress:**
* [Análisis de Impacto](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki/An%C3%A1lisis-de-Impacto-en-Pruebas-de-Regresi%C3%B3n-Visual)
* [Análisis de Pros y Contras de ResembleJS](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki/Analisis-de--Pros-y-Contras-de-Herramienta-Resemble-Js)
* [Análisis de Pros y Contras de Backstop](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki/An%C3%A1lisis-de-BackstopJS:-Herramienta-de-Comparaci%C3%B3n-Visual-Pruebas-VRT)


##  Videos Explicativos
* [Configuraciones para kraken](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/EbyUksKM_e9DtZHDtbCckUABJOLopTZDSI5bZG5P1bsIfA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=ggIbsm)
* [Configuración Cypress](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/Ed2ITDbbUA1KiL-dh29y60ABdprZo88WmNS6C7Inl6Ae6A?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=FvL7xm)
* [Introducción a Resemble](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/EXcnu4wLTgROmponXoCe3aAB46111_vN5HGePolwxKwLfQ?e=Z0OlK1)
* [Ejecución y Generación de Reportes Resemble](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/EZf0JKl1d29NhJeouOYBrD8BupGmLeeJa-R2SGSFYDVmgQ?e=VLiGES)
* [Creación de referencias BackStop ](https://app.usebubbles.com/4EbGReqJj6Q3FJcTt1Q9jS/untitled?threadId=8Yq8cCK9MU1L3B7QtchgVx)
* [Creación Diferencias Backstop](https://app.usebubbles.com/fUPXpQEhnoW6tatuGdemvv/untitled)

## Registro de Incidencias

- [Issues del Proyecto](https://github.com/pbuitragom/TSDC-Issue-Tracker/issues)
