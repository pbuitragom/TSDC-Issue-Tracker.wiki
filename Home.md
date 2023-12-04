# Proyecto ABP - GHOST

## Semana 5 Proyecto ABP - Pruebas E2E 

### Enlace al Repositorio
El enlace al repositorio público en GitHub se encuentra aquí: [TSDC-Issue-Tracker](https://github.com/pbuitragom/TSDC-Issue-Tracker).

### Release
El último release, conteniene los códigos de prueba, se puede encontrar aquí: [Enlace al Release](https://github.com/pbuitragom/TSDC-Issue-Tracker/releases/tag/semana-5).

### README del Release
El [README](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/README.md)incluye:
- Nombres y correos Uniandes de los estudiantes participantes.
- Instrucciones paso a paso para la instalación y ejecución de pruebas con Kraken.
- Instrucciones paso a paso para la instalación y ejecución de pruebas con Cypress. 


## [Wiki del Repositorio](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki)

### Listado de Funcionalidades de GHOST Bajo Prueba
Se detallan las 5 funcionalidades principales bajo prueba en la Wiki del repo. Para más detalles, visite: [Funcionalidades Probadas en GHOST](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki/Funcionalidades-Probadas-en-GHOST).

### Escenarios de Pruebas
Se describen los escenarios de pruebas. 

-**Pruebas Kraken**
[Escenarios de Pruebas](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki/Escenarios-de-Pruebas-con-Kraken).

-**Pruebas Cypress**
[Escenarios de Pruebas](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki/Escenarios-de-Prueba-Cypress).

### Análisis de Pros y Contras de Herramientas
En la Wiki del repo se analizan los pros y contras de las dos herramientas utilizadas. Para más detalles, visite:

-**Kraken**
[Análisis de Herramienta](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki/Pros-y-Contras-Kraken).

-**Cypress**
[Análisis de Herramienta](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki/An%C3%A1lisis-de-Pros-y-Contras-de-Herramientas-Cypress).


## Issues Identificados
[Issue](https://github.com/pbuitragom/TSDC-Issue-Tracker/issues/27).

## Resumen de Actividades

### **Pruebas con Kraken**
- Código para ejecutar los escenarios con Kraken: [Kraken](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/kraken).
- Instrucciones de ejecución en el README: [README]( https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/README.md).
- [Ejemplo de pruebas](https://uniandes-my.sharepoint.com/personal/p_buitragom_uniandes_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Fp%5Fbuitragom%5Funiandes%5Fedu%5Fco%2FDocuments%2FPruebasAutomatizadas%20%2D%20TrabajoEnGrupo%2FEntrega5%2FGrabacio%CC%81n%20de%20pantalla%202023%2D11%2D12%20a%20la%28s%29%2011%2E19%2E31%20a%2Em%2E%2Emov&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&ga=1)

### **Pruebas con Cypress**
- Código de los escenarios con Cypress: [Cypress](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/cypress/cypress/e2e).
- Instrucciones de ejecución en el README: [README](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/cypress/README.md).
- [Ejemplo de pruebas](https://www.youtube.com/watch?v=Z-NdfqEoYbM)


# [Semana 6 - Proyecto de Pruebas Automatizadas en GHOST con Kraken y Cypress modificados para tomar screenshots, resemble y backstop](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki/Semana-6-%E2%80%90-Proyecto-de-Pruebas-Automatizadas-en-GHOST-con-Kraken-y-Cypress-modificados-para-tomar-screenshots,-resemble-y-backstop)

Esta semana nos enfocamos en las pruebas de regresión visual comparando las versiones 5.72.2 y 4.44 de GHOST. El objetivo es analizar visualmente ambas versiones y generar un informe detallado de los hallazgos.

Para más detalles, consulta el [README del proyecto](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/README.md) y
[Wiki del Repositorio Semana 6](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki/Semana-6-%E2%80%90-Proyecto-de-Pruebas-Automatizadas-en-GHOST-con-Kraken-y-Cypress-modificados-para-tomar-screenshots,-resemble-y-backstop)

Se realiza la instalación de Ghost como se indica en la guía: Guía de Instalación de Ghost

Se utilizan dos versiones de ghots Ghost v5.72.2  y Ghost 4.44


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



4. **Análisis ResembleJS y BackstopJS con Kraken y Cypress**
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

------------------
# [Semana 7 - Proyecto de Pruebas Automatizadas en GHOST con Kraken y Cypress modificados para utilizar data pools apriori, y Puppeteer automatizados  dinámicos y aleatorios](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki/Estrategias-de-Generaci%C3%B3n-de-Datos-en-Pruebas-Automatizadas)

Durante la semana nuestro equipo se centró en la implementación de pruebas automatizadas con integración y adopción de estrategias para la generación de datos.


## Actividades Realizadas

### [README Semana 7](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/README.md)

### [Wiki Estrategias de Datos y Análisis](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki/Estrategias-de-Generaci%C3%B3n-de-Datos-en-Pruebas-Automatizadas)

### - [Listado Escenarios](https://uniandes-my.sharepoint.com/:x:/g/personal/p_buitragom_uniandes_edu_co/ETOxuBgdZuVJq8v1D5EW0gQBbxNuO-iJKiDRC1LRxTCJ3g?e=uMdnh7)


### - [Codigo Escenarios](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main)

- [Código Escenarios Kraken](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/kraken/features)
- [Código Escenarios Cypress](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/cypress/cypress/e2e)
- [Código Escenarios Puppeteer](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/puppeteer)

### - [Videos Explicativos](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki/Estrategias-de-Generaci%C3%B3n-de-Datos-en-Pruebas-Automatizadas)

#### Kraken

- [ Video Contexto General Kraken](https://uniandes-my.sharepoint.com/personal/p_buitragom_uniandes_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Fp%5Fbuitragom%5Funiandes%5Fedu%5Fco%2FDocuments%2FPruebasAutomatizadas%20%2D%20TrabajoEnGrupo%2FEntrega7%2FContextoGeneral%2Emov&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&ga=1&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview)

- [Video Escenarios de Pruebas Ejecución Kraken](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/EbXupyxiasVMkfsftprYQ7gBkHFpZCSeMPfqFMqzmAriew?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=ZHvIq3)

#### Cypress

- [Videos Pruebas Cypress](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/ERr2-hautqJOhUExJDqlSmABBT-tihLqs-kmX6uN7b5xsg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=gvrtvh)


#### Puppeteer

- [Video Pruebas Puppeteer](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/EZEu6t5RjvBFnNkPUpzucSMBKzd120RfQR0u1C4P5CjsuA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=fKhZgO)


### Reporte de Incidencias
- [TSDC-Issue-Tracker](https://github.com/pbuitragom/TSDC-Issue-Tracker/issues)


----------------------

# [Semana 8 - Proyecto de Pruebas Automatizadas en GHOST con Kraken y Cypress - Refactorización utilizando el patrón PageObject](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki/Semana-8:-Proyecto-de-Pruebas-Automatizadas-en-GHOST-con-Kraken-y-Cypress-%E2%80%90-Refactorizaci%C3%B3n-utilizando-el-patr%C3%B3n-PageObject-y-Versi%C3%B3n-final-de-la-estrategia-de-pruebas)

Se detalla a continuación la versión final de la estrategia de pruebas para la aplicación Ghost en la semana 8. El objetivo es proporcionar un compendio completo de las actividades, estrategias, documentación, y análisis realizados por el equipo de pruebas durante la semana 1 de la estrategia propuesta.

Para más detalles, consulta el [README del proyecto](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/README.md) y
[Wiki del Repositorio Semana 8](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki/Semana-8:-Proyecto-de-Pruebas-Automatizadas-en-GHOST-con-Kraken-y-Cypress-%E2%80%90-Refactorizaci%C3%B3n-utilizando-el-patr%C3%B3n-PageObject-y-Versi%C3%B3n-final-de-la-estrategia-de-pruebas)

Se realiza la instalación de Ghost como se indica en la guía: Guía de Instalación de Ghost

Se utilizan dos version de ghots Ghost v5.72.2  y herramientas de Kraken y Cypress


## Actividades Realizadas

1. **Plantilla de estrategias de Pruebas y Presupuesto**
*  Estrategia de Pruebas
* [Formato Word Completo de Estrategia de Pruebas Semana 8](https://uniandes-my.sharepoint.com/:w:/g/personal/p_buitragom_uniandes_edu_co/Ee-GwGkwJ8RMorTjUG6YVX4B1TViyRUyv_vqIQ4s9eUYMQ?e=sDOfDE)**
* [Pagina en la Wiki de Estrategia de Pruebas Semana 8](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki/Estrategia-de-Pruebas-para-Aplicaci%C3%B3n-GHOST)**


2. **Uso, Ejecución e implementación y código de soporte de pruebas en Ghost:**

- **Instrucciones de Ejecución de Pruebas:** 
- [README Semana 8](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/README.md)



3. - **Código de Soporte**

- Semana 1 **Pruebas E2E:** Validación del flujo completo de la aplicación.

- **Pruebas con Kraken** 
* [Código Semana 1-Kraken](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/kraken)
* [Código Semana 1-Steps](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/kraken)
* [Código Semana 1-Pages](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/kraken/features/web/pageobjects)

-  **Pruebas con Cypress** 
* [Código Semana 1-Cypress](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/cypress/cypress/e2e)
* [Código Semana 1-1](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/cypress/cypress/e2e/S8-cypress-1)
* [Código Semana 1-2](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/cypress/cypress/e2e/S8%20cypress%202)


4. **Análisis de Resultados de Semana 1 Pros y Contras Pruebas con Kraken y Cypress** [Ver](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki/An%C3%A1lisis-de-Resultados-de-Semana-1-Pros-y-Contras-Pruebas-con-Kraken-y-Cypress)
* [Análisis de Resultados](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki/An%C3%A1lisis-de-Resultados-de-Semana-1-Pros-y-Contras-Pruebas-con-Kraken-y-Cypress)



5. **Videos Explicativos**
*  **Videos de Soporte Estrategia de Pruebas**
*  [Videos de Soporte Estrategia de Pruebas](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/EUR7iJFSlvRLub_Q0YDCOxsBmZH9RNtubIuWPr6F1nnKEg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=5vg4sn)

*  **Videos de Códigos**
* [Pruebas Semana 1 Video Kraken](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/EaKowp1KHHVLhbfOBqRJrHYBWD6qWm-Fbm78B3_ZXMrUHQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=m06ca1github)
* [Pruebas Semana 1 Video Cypress](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/EffCM5QgQvNPrGt8Owt_CQMB0XjdDsX1M7LrGXS6iLuSig?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=rVHUj9)
* [Pruebas Semana 1 Video-2 Cypress](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/EcsFhmyyIytEp1ZTEjvM6wgBEottO9acDNEHLEYO5AFlsg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=rtSQk4)

6. **Registro de Incidencias**

* [Issues del Proyecto](https://github.com/pbuitragom/TSDC-Issue-Tracker/issues)

7. **Retroespectiva

* [Retrospectiva](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki/Retrospectiva-Semana-8)

