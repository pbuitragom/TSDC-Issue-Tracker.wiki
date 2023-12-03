# Análisis de Resultados de Semana 1 Pros y Contras Pruebas con Kraken y Cypress

# Índice

- [Resultados de Refactorización y Modularización de Pruebas con Kraken y Cypress - Pruebas Semana 1](#resultados-de-refactorizaci%C3%B3n-y-modularizaci%C3%B3n-de-pruebas-con-kraken-y-cypress---pruebas-semana-1)
  - [Pruebas con Kraken](#pruebas-con-kraken)
  - [Pruebas con Cypress](#pruebas-con-cypress)

- [Análisis de Pros y Contras de Refactorización y Modularización de Pruebas con Kraken - Pruebas Semana 1](#an%C3%A1lisis-de-pros-y-contras-de-refactorizaci%C3%B3n-y-modularizaci%C3%B3n-de-pruebas-con-kraken---pruebas-semana-1)
    - [Pros](#pros)
    - [Contras](#contras)

- [Análisis de Pros y Contras de Refactorización y Modularización de Pruebas con Kraken - Pruebas Semana 1](#an%C3%A1lisis-de-pros-y-contras-de-refactorizaci%C3%B3n-y-modularizaci%C3%B3n-de-pruebas-con-kraken---pruebas-semana-1-1)
    - [Pros](#pros-1)
    - [Contras](#contras-1)

- [Ventajas y Desventajas de la Refactorización de Pruebas en la semana 1 con Kraken y Cypress](#ventajas-y-desventajas-de-la-refactorizaci%C3%B3n-de-pruebas-en-la-semana-1-con-kraken-y-cypress)
    - [Ventajas](#ventajas)
    - [Desventajas](#desventajas)

- [Limitaciones y Costos Adicionales](#limitaciones-y-costos-adicionales)


------
## Resultados de Refactorización y Modularización de Pruebas con Kraken y Cypress Pruebas Semana 1 

- **Pruebas con Kraken** 
* -  [Código Semana 1-Steps](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/kraken/features/web/step_definitions)
* -  [Código Semana 1-Pages](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/kraken/features/web/pageobjects)
* -  [Pruebas Semana 1 Video](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/EaKowp1KHHVLhbfOBqRJrHYBWD6qWm-Fbm78B3_ZXMrUHQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=m06ca1github)

- **Pruebas con Cypress** 
* -  [Código Semana 1-1](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/cypress/cypress/e2e/S8-cypress-1)
* -  [Código Semana 1-2](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/cypress/cypress/e2e/S8%20cypress%202)
* -  [Pruebas Semana 1 Video](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/EffCM5QgQvNPrGt8Owt_CQMB0XjdDsX1M7LrGXS6iLuSig?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=rVHUj9)
* -  [Pruebas Semana 1 Video-2 Cypress](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/EcsFhmyyIytEp1ZTEjvM6wgBEottO9acDNEHLEYO5AFlsg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=rtSQk4)

------
## Análisis de Pros y Contras de Refactorización y Modularización de Pruebas con Kraken - Pruebas Semana 1 

## Pros:

- **Mejora en la Modularidad:** La refactorización y modularización de las pruebas con Kraken y Cypress permiten evolucionar las pruebas de manera que sean más fácilmente extensibles. La adopción de Page Objects como práctica recomendada mejora la modularidad de los scripts de prueba.

- **Facilita el Mantenimiento:** Al encapsular la lógica y la interacción con los elementos de la página en objetos separados (Page Objects), se facilita la gestión de cambios en la interfaz de usuario. Esto significa que cuando la interfaz cambie, solo necesitarás hacer ajustes en un lugar (el Page Object) en lugar de buscar y modificar múltiples scripts.

- **Avance en Casos Pendientes:** Esta refactorización también permite avanzar en la brecha de los casos de prueba de Kraken que quedaron pendientes de las semanas anteriores. Al hacer las pruebas más modulares y mantenibles, es más eficiente trabajar en la liquidación de casos pendientes.

## Contras:

- **Ninguno:** En realidad, no se identifican contras en la refactorización y modularización de pruebas con Kraken en la semana 1. De hecho, la razón principal para llevar a cabo esta actividad es precisamente facilitar la evolución y el mantenimiento de la suite de pruebas, lo cual no presenta desventajas evidentes.



---------
# Análisis de Pros y Contras de Refactorización y Modularización de Pruebas con Cypress - Pruebas Semana 1 

## Pros:

- **Rápido y confiable:** Cypress está diseñado para ser rápido y confiable. Ofrece tiempos de ejecución rápidos y es eficiente en la detección de fallas.

- **Sintaxis fácil de usar:** Cypress utiliza una sintaxis simple y fácil de usar, lo que facilita la creación y mantenimiento de pruebas.

- **Visibilidad durante la ejecución:** Cypress proporciona una interfaz visual durante la ejecución de las pruebas, lo que facilita la identificación de los elementos que están siendo seleccionados y las acciones que se están realizando.

- **Tiempo real de recarga:** Con la función de recarga en tiempo real, Cypress muestra los cambios en tiempo real a medida que se realizan modificaciones en las pruebas o en el código de la aplicación.

- **Depuración sencilla:** Cypress facilita la depuración de las pruebas mediante la ejecución paso a paso y la inspección de elementos en cada paso.

- **Amplio conjunto de funciones:** Cypress ofrece un conjunto de funciones extenso para interactuar con la aplicación web, como hacer clic, escribir texto, esperar y realizar aserciones.

- **Capturas de pantalla y grabación de videos:** Cypress permite capturar instantáneas y grabar videos durante la ejecución de las pruebas, lo que facilita la revisión de los resultados.

## Contras:

- **Solo para aplicaciones web:** Cypress está diseñado específicamente para probar aplicaciones web y no es adecuado para probar aplicaciones móviles o aplicaciones de escritorio.

- **Soporte limitado para navegadores:** Aunque Cypress es compatible con varios navegadores, no es tan amplio como otros marcos de prueba, como Selenium. Algunos navegadores pueden no ser totalmente compatibles.

- **No es compatible con ventanas emergentes entre dominios:** Cypress no es compatible con ventanas emergentes entre dominios, lo que puede ser un inconveniente en ciertos casos de prueba.

- **JavaScript obligatorio:** Cypress utiliza JavaScript como lenguaje de programación, lo que puede ser una desventaja para aquellos que prefieren otros lenguajes.

- **Requiere acceso al código fuente:** Para trabajar eficazmente, Cypress puede requerir acceso al código fuente de la aplicación, lo que puede ser un problema en proyectos donde la seguridad es una preocupación.

Durante la semana 1 la refactorización y modularización de las pruebas con Kraken  y Crypress fue una experiencia exitosa en la mejora de la comprensión de las funcionalidades, como la mejora en la modularidad, la facilitación del mantenimiento y la posibilidad de avanzar en casos pendientes, sin presentar desventajas conocidas. Esto demuestra que es una actividad beneficiosa para el proyecto de pruebas automatizadas y la profundización en algunas herramientas.


--------
## Ventajas y Desventajas de la Refactorización de Pruebas en la semana 1 con Kraken y Cypress 

#### **Ventajas**

- Mejora en la Modularidad: La modularización de las pruebas proporciona flexibilidad y mantenibilidad, facilitando la evolución del proceso de prueba y la incorporación de nuevas funcionalidades.

- Eficiencia en el Mantenimiento: La encapsulación de la lógica de prueba en objetos separados (Page Objects) simplifica el mantenimiento, reduciendo el tiempo y los recursos necesarios para gestionar cambios en la interfaz de usuario.

- Avance en Casos Pendientes: La refactorización permite avanzar en la resolución de casos pendientes de Kraken, contribuyendo al progreso del proyecto.

#### **Desventajas**

- Posible Aumento del Tiempo de Implementación: Aunque beneficia a largo plazo, la refactorización puede aumentar el tiempo requerido para completar las pruebas en la semana 1, lo que podría afectar la programación general del proyecto.

- Recursos Adicionales: Es posible que se necesiten recursos humanos adicionales para llevar a cabo la refactorización, lo que podría resultar en mayores costos operativos.

- Posibles Errores: Existe el riesgo de introducir errores durante la refactorización, lo que podría dar lugar a problemas adicionales que requerirían corrección.

- Necesidad de Formación: Si el equipo no está familiarizado con Page Objects, Kraken y Cypress, puede requerirse tiempo adicional para la formación y adaptación a estas herramientas.


# **Limitaciones y Costos Adicionales**

La implementación de una semana de pruebas en refactorización y modularización de pruebas con Kraken y cypress genera retos en la implementación de algunos escenarios, a su vez un aprendizaje y gran optimización del tiempo. Algunas consideraciones a tener en cuenta durante el periodo desarrollado: 

- Tiempo Adicional: Aunque la refactorización y modularización de pruebas tienen ventajas claras, es posible que esta actividad tome más tiempo del inicialmente estimado. El tiempo adicional requerido para llevar a cabo la refactorización puede impactar en la planificación general del proyecto.

- Recursos Humanos: Se requirió de recursos y horas adicionales para completar la refactorización y modularización de pruebas en el plazo previsto.

- Formación y Capacitación: Se presentaron desafíos con Page Objects adaptadas a la herramientas Kraken y Cypress, se lograron identificar y corregir a tiempo. 

- Posibles Errores: Durante la refactorización, se presento el reto de posibilidad de errores o problemas en los scripts de prueba existentes. La corrección de estos errores requirió de tiempo y recursos adicionales.

- Integración de Herramientas: Se tuvieron que abordar problemas de compatibilidad o integración con las herramientas existentes.