# Estrategias de Generación de Datos en Pruebas Automatizadas

Durante la semana nuestro equipo se centró en la implementación de pruebas automatizadas con integración y adopción de estrategias para la generación de datos.


## [README](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/README.md)

Semana 7 - Proyecto de Pruebas Automatizadas en GHOST con Kraken y Cypress modificados para utilizar data pools apriori, automatizados y dinámicos

## [Índice](#Índice)
- [Estrategias de Generación de Datos](#estrategias-de-generación-de-datos)
  - [Pool de Datos A-Priori](#pool-de-datos-a-priori)
  - [Pool de Datos (Pseudo) Aleatorio o Dinámico](#pool-de-datos-pseudo-aleatorio-o-dinámico)
  - [Generación de Datos Aleatoria](#generación-de-datos-aleatoria)
- [Integración en Escenarios de Pruebas](#integración-en-escenarios-de-pruebas)
  - [Kraken](#kraken)
  - [Cypress](#cypress)
  - [Puppeteer](#puppeteer)
- [Mejores Prácticas](#mejores-prácticas)
- [Herramientas](#herramientas)
- [Videos Explicativos de las Herramientas](#videos-explicativos-de-las-herramientas)
- [Recursos Adicionales de consulta](#recursos-adicionales-de-consulta)



## Estrategias de Generación de Datos 

### Pool de Datos A-Priori
Un conjunto predefinido y específicamente diseñado de datos de prueba usados para validar casos de prueba conocidos.

#### Implementación
- Preparación de conjuntos de datos basados en requisitos de prueba específicos.
- Almacenamiento en archivos, bases de datos, o directamente en scripts de prueba.

#### Ventajas y Desventajas del Pool de Datos A-Priori

#### Ventajas: Alta Reproducibilidad y Control

- **Consistencia en las Pruebas**: La utilización de un conjunto predefinido de datos asegura que cada ejecución de prueba sea consistente, permitiendo la comparación directa de resultados a lo largo del tiempo.
- **Facilidad de Depuración**: Los errores identificados pueden ser fácilmente reproducidos y analizados, ya que el conjunto de datos es conocido y controlado.
- **Precisión en la Configuración de Pruebas**: La definición anticipada de los datos permite una configuración precisa de los casos de prueba, asegurando que todos los escenarios planificados sean probados de manera exhaustiva.

#### Desventajas: Limitaciones en Pruebas Dinámicas y en Aplicaciones en Evolución

- **Falta de Flexibilidad**: Los datos estáticos pueden no ser adecuados para probar escenarios dinámicos o comportamientos emergentes en aplicaciones que están en constante evolución.
- **Posible Sesgo en las Pruebas**: Existe el riesgo de que los datos a-priori no reflejen la variedad de situaciones reales que la aplicación podría enfrentar, limitando así la efectividad de las pruebas en identificar problemas menos obvios.
- **Necesidad de Actualización Constante**: En aplicaciones que cambian con frecuencia, los datos a-priori pueden quedar rápidamente desactualizados, requiriendo un esfuerzo constante para mantenerlos relevantes y efectivos para las pruebas.

### Pool de Datos (Pseudo) Aleatorio o Dinámico
Generación de datos de prueba durante la ejecución, basada en algoritmos y adaptabilidad.

#### Generación Dinámica
- Creación de datos siguiendo parámetros o reglas predefinidas.
- Útil para simular comportamientos y entradas de usuario realistas.

#### Ventajas y Desventajas

#### Ventajas: Amplia Cobertura de Casos Inesperados

- **Exploración Exhaustiva**: La generación de datos aleatorios o dinámicos permite explorar una amplia gama de escenarios, incluyendo casos inesperados que podrían no ser considerados en un enfoque de prueba más convencional.
- **Identificación de Vulnerabilidades Ocultas**: Esta estrategia es especialmente útil para descubrir vulnerabilidades y fallos que sólo se hacen evidentes bajo condiciones inusuales o extremas.
- **Mejora en la Calidad del Software**: Al someter la aplicación a un conjunto diverso de datos, se pueden identificar y corregir problemas que mejorarán la calidad general del software.

#### Desventajas: Menor Previsibilidad y Desafíos en Tiempo de Ejecución

- **Inconsistencia en los Resultados de las Pruebas**: La aleatoriedad en la generación de datos puede llevar a resultados de prueba inconsistentes, lo que dificulta el seguimiento y la replicación de errores específicos.
- **Complejidad en la Gestión de Datos**: Manejar y mantener un conjunto de datos que cambia dinámicamente puede ser complejo y requerir esfuerzos adicionales en términos de gestión de datos y configuración de pruebas.
- **Riesgo de Datos Irrelevantes**: Existe el riesgo de generar datos que, aunque aleatorios, no son relevantes para el contexto de la aplicación, lo que podría llevar a una falsa sensación de seguridad en términos de cobertura de pruebas

### Generación de Datos Aleatoria
Datos generados completamente al azar, sin seguir patrones preestablecidos.

#### Métodos de Generación
- Uso de algoritmos de aleatoriedad.
- Generación de diversos tipos de datos como números, textos, fechas.

#### Ventajas y Desventajas de la Generación de Datos Aleatoria

#### Ventajas: Descubrimiento de Defectos Ocultos

- **Exhaustividad en la Cobertura de Pruebas**: Generar datos aleatoriamente aumenta las probabilidades de explorar casos de uso no anticipados, permitiendo descubrir fallos que de otro modo podrían permanecer ocultos.
- **Evaluación de Robustez del Sistema**: La inyección de datos inesperados prueba la capacidad del sistema para manejar situaciones extremas, evaluando su robustez y estabilidad.
- **Prevención de Sesgos en las Pruebas**: Al evitar depender exclusivamente de datos predeterminados, se minimiza el riesgo de sesgos en las pruebas, conduciendo a una evaluación más objetiva.

#### Desventajas: Dificultades en Reproducir Errores y Generar Datos Relevantes

- **Retos en la Depuración**: La identificación de errores con datos aleatorios puede complicar su reproducción para la depuración, ya que recrear el escenario exacto que condujo al fallo puede ser difícil.
- **Inconsistencia en Resultados de Pruebas**: La variabilidad en los datos puede resultar en inconsistencias en los resultados de las pruebas, dificultando la identificación de problemas consistentes y su solución.
- **Desafío en la Relevancia de los Datos**: Lograr que los datos aleatorios sean relevantes y representativos de escenarios reales puede ser un desafío significativo, requiriendo un equilibrio entre aleatoriedad y aplicabilidad práctica.
- **Equilibrio entre Aleatoriedad y Aplicabilidad**: Encontrar el balance adecuado para que los datos sean útiles en la prueba de funcionalidades específicas requiere un conocimiento profundo de la aplicación y las herramientas de generación de datos

[Volver Índice](#Índice)

## Integración en Escenarios de Pruebas

### Integración
Al detallar cómo se integraron las herramientas Kraken, Cypress y Puppeteer en el proceso de implementación de pruebas automatizadas, es importante considerar sus características únicas y cómo se adaptaron a nuestras necesidades específicas de generación de datos. 

### - [Lista de Escenarios de Pruebas General](https://uniandes-my.sharepoint.com/:x:/g/personal/p_buitragom_uniandes_edu_co/ETOxuBgdZuVJq8v1D5EW0gQBbxNuO-iJKiDRC1LRxTCJ3g?e=uMdnh7)
- [Código Escenarios Kraken](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/kraken/features)
- [Código Escenarios Cypress](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/cypress/cypress/e2e)
- [Código Escenarios Puppeteer](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/puppeteer/tests)

#### Kraken

Kraken es un framework robusto diseñado para pruebas de comportamiento. Su integración en nuestro proceso se centró en:

- **Generación de Datos A-Priori y Dinámica**: Utilizamos Kraken para implementar pruebas que requerían tanto datos predefinidos como generados dinámicamente, aprovechando su flexibilidad para adaptarse a distintos escenarios.

- **Automatización de Pruebas Multi-Navegador**: Kraken fue esencial para validar la consistencia de la aplicación en diferentes navegadores, lo que nos permitió generar y utilizar datos en una variedad de entornos.

- **Scripts de Pruebas Comportamentales**: Desarrollamos scripts detallados para simular interacciones del usuario, integrando datos que cubrían un amplio espectro de casos de uso.

- [Código Escenarios Kraken](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/kraken/features)

- [ Video Contexto General Kraken](https://uniandes-my.sharepoint.com/personal/p_buitragom_uniandes_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Fp%5Fbuitragom%5Funiandes%5Fedu%5Fco%2FDocuments%2FPruebasAutomatizadas%20%2D%20TrabajoEnGrupo%2FEntrega7%2FContextoGeneral%2Emov&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&ga=1&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview)

- [Video Escenarios de Pruebas Ejecución Kraken](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/EbXupyxiasVMkfsftprYQ7gBkHFpZCSeMPfqFMqzmAriew?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=ZHvIq3)

#### Cypress

Cypress se destaca por su eficacia en pruebas end-to-end. Su uso en nuestra estrategia de pruebas automatizadas incluyó:

- **Pruebas con Datos Dinámicos y Aleatorios**: Implementamos pruebas que se beneficiaron de la capacidad de Cypress para manejar datos dinámicos y aleatorios, permitiendo una amplia cobertura de pruebas.

- **Interfaz de Usuario y Flujos de Trabajo**: Cypress fue crucial para probar la interfaz de usuario y los flujos de trabajo, asegurando que la aplicación funcionara como se esperaba con diferentes conjuntos de datos.

- **Rápida Retroalimentación y Depuración**: La interfaz intuitiva de Cypress y su capacidad de proporcionar retroalimentación instantánea fueron fundamentales para iteraciones rápidas y eficientes en el proceso de pruebas.

- [Código Escenarios Cypress](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/cypress/cypress/e2e)

- [Videos Pruebas Cypress](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/ERr2-hautqJOhUExJDqlSmABBT-tihLqs-kmX6uN7b5xsg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=gvrtvh)

- [Listado Cypress](https://uniandes-my.sharepoint.com/:x:/g/personal/p_buitragom_uniandes_edu_co/EUGOMwSgWBJKo7FrqyKNG1YBFoPYg2D5_83MFsG3FxyByw?e=iledsK)



#### Puppeteer

Puppeteer, con su capacidad para controlar navegadores headless, desempeñó un papel importante en:

- **Pruebas Automatizadas en Navegadores Headless**: Utilizamos Puppeteer para ejecutar pruebas en entornos de navegador sin interfaz gráfica, lo que fue ideal para pruebas rápidas y automatizadas en ciclos de integración continua.
- **Generación de Datos en Tiempo Real**: Nos beneficiamos de la capacidad de Puppeteer para generar y manipular datos en tiempo real, lo que resultó ser una herramienta poderosa para pruebas que requerían condiciones de datos cambiantes.

- **Simulación de Interacciones del Usuario**: Puppeteer nos permitió simular una variedad de interacciones del usuario con la aplicación, desde clics y desplazamientos hasta la entrada de texto, utilizando datos generados para probar la respuesta de la aplicación.

Cada una de estas herramientas aportó capacidades únicas a nuestro proceso de pruebas, permitiéndonos cubrir una amplia gama de escenarios y asegurando que nuestra aplicación se comportara de manera consistente y confiable en diferentes entornos y condiciones de datos.

- [Código Escenarios Puppeteer](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/puppeteer/tests)

- [Video Pruebas Puppeteer](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/EZEu6t5RjvBFnNkPUpzucSMBKzd120RfQR0u1C4P5CjsuA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=fKhZgO)


[Volver Índice](#Índice)

## Mejores Prácticas
- Se efectuó una planificación y un análisis de los requisitos para las pruebas, lo cual fue clave en la toma de decisiones estratégicas respecto a las herramientas empleadas. Este análisis incluyó la identificación de las variantes más adecuadas en los escenarios de prueba y la evaluación de la aplicabilidad de las herramientas en diferentes escenarios. Para ciertas herramientas, fue posible configurar el mismo escenario para las tres estrategias de datos. En otros casos, se optó por dividir los escenarios en archivos separados y modificar los nombres de ciertos features o escenarios para adaptarse a las especificidades de cada herramienta. Estas modificaciones resultaron esenciales, ya que en diversas ejecuciones se reveló la importancia de tener features o escenarios exclusivos, o se observaron características particulares que favorecían el uso de estrategias de datos específicas. Estos ajustes condujeron a un trabajo adicional significativo, garantizando así la precisión y la adecuación en la configuración de las pruebas.



## Herramientas 
- **Kraken**: Framework para pruebas de comportamiento, integra escenarios con generación de datos a-priori y dinámica.
- **Cypress**: Utilizado para pruebas end-to-end, facilita la implementación de pruebas con datos dinámicos y aleatorios.
- **Puppeteer**: Herramienta para pruebas en navegadores que permite simular interacciones del usuario con datos generados de forma aleatoria.


## Videos Explicativos de las Herramientas

En esta sección, proporcionamos una colección de videos tutoriales y demostraciones para cada una de las herramientas utilizadas en nuestro proceso de pruebas automatizadas. Estos recursos visuales están diseñados para ofrecer una comprensión más profunda de las funcionalidades y aplicaciones prácticas de cada herramienta.

### Kraken

- [ Video Contexto General Kraken](https://uniandes-my.sharepoint.com/personal/p_buitragom_uniandes_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Fp%5Fbuitragom%5Funiandes%5Fedu%5Fco%2FDocuments%2FPruebasAutomatizadas%20%2D%20TrabajoEnGrupo%2FEntrega7%2FContextoGeneral%2Emov&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&ga=1&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview)

- [Video Escenarios de Pruebas Ejecución Kraken](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/EbXupyxiasVMkfsftprYQ7gBkHFpZCSeMPfqFMqzmAriew?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=ZHvIq3)

### Cypress

- [Videos Pruebas Cypress](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/ERr2-hautqJOhUExJDqlSmABBT-tihLqs-kmX6uN7b5xsg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=gvrtvh)


### Puppeteer

- [Pruebas Puppeteer](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/EZEu6t5RjvBFnNkPUpzucSMBKzd120RfQR0u1C4P5CjsuA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=fKhZgO)


[Volver Índice](#Índice)

## Recursos Adicionales de consulta

### Kraken

Kraken es un framework de pruebas de comportamiento que soporta la automatización de pruebas en múltiples navegadores. Es especialmente útil para integrar escenarios de pruebas con datos a-priori y dinámicos.

- **Documentación Oficial**: [Kraken Documentation](https://thesoftwaredesignlab.github.io/Kraken/)
- **Recursos de Aprendizaje**:
  - [Kraken GitHub Repository](https://github.com/TheSoftwareDesignLab/Kraken)
  - [Artículos relacionados](https://medium.com/search?q=kraken%20testing)

### Cypress

Cypress es una herramienta de pruebas end-to-end para aplicaciones web. Permite realizar pruebas más realistas y efectivas al integrar datos de prueba dinámicos y aleatorios.

- **Documentación Oficial**: [Cypress Documentation](https://docs.cypress.io/)
- **Recursos de Aprendizaje**:
  - [Cypress Tutorials](https://www.cypress.io/how-it-works/)
  - [Cypress Blog](https://www.cypress.io/blog/)

### Puppeteer

Puppeteer es una biblioteca de Node que proporciona una API de alto nivel para controlar Chrome o Chromium. Es ideal para pruebas automatizadas que incluyen interacciones del usuario con datos generados de forma aleatoria o dinámica.

- **Documentación Oficial**: [Puppeteer Documentation](https://pptr.dev/)
- **Recursos de Aprendizaje**:
  - [Puppeteer GitHub Repository](https://github.com/puppeteer/puppeteer)
  - [Guías](https://flaviocopes.com/tags/puppeteer/)

Estos recursos nos proporcionan una base sólida para entender cómo estas herramientas pueden ser utilizadas en la generación de datos y la automatización de pruebas, para trabajos futuros. 

## Registros de incidentes 
- [TSDC-Issue-Tracker](https://github.com/pbuitragom/TSDC-Issue-Tracker/issues)

[Volver Índice](#Índice)