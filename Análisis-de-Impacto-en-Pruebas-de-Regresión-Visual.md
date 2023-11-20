# Análisis de Impacto en Pruebas de Regresión Visual con Ghost

Los resultados y aprendizajes obtenidos de las pruebas de regresión visual entre las versiones de Ghost v5.72.2 y v4.44, fue un gran desafío,  la adaptación de scripts para la toma de capturas de pantalla y la selección meticulosa de escenarios y selectores de elementos, mejoro nuestra comprensión del impacto que las actualizaciones que tienen las aplicaciones y destacó la importancia de una planificación detallada en el proceso de prueba.

## Metodología

Adoptamos un enfoque sistemático para este desafío:

- **Contexto**: Realizamos una comparativa entre la versión más reciente v5.72.2 y la versión anterior v4.44.
- **Automatización**: Utilizamos herramientas de automatización como Cypress y Kraken para obtener capturas de pantalla de ambas versiones.
- **Selección de Escenarios**: Identificamos escenarios de las funcionalidades cruciales para llevar a cabo las pruebas de regresión visual, implementando Resemble.js y BackstopJS para analizar las diferencias visuales.

Los criterios para evaluar el éxito o el fracaso de las pruebas incluyeron:

- **Escenarios Exitosos**: Aquellos que no presentaron diferencias visuales significativas.
- **Escenarios Fallidos**: Aquellos con discrepancias visuales significativas que pueden afectar la interacción del usuario.

## Resultados en Ghost v5.72.2

Identificamos varios retos visuales en la versión más reciente:

- Textos y botones aparecen duplicados o con efectos de sombra.
- Elementos de la interfaz de usuario se solapan o muestran una mala alineación.
- Se observan cambios no documentados en la paleta de colores y estilos de fuente.

## Resultados en Ghost v4.44

La versión anterior mantuvo su estabilidad, funcionando adecuadamente en la mayoría de los escenarios. Esto indica que los problemas detectados son específicos de la versión más reciente.

## Análisis general de la semana y de la utilización de las herramientas 

Los hallazgos incluyen discrepancias en la interfaz de usuario que impactan directamente en las funcionalidades de miembros, etiquetas, páginas, publicaciones e inicio de sesión, aunque en esta ultima fueron menos significativas. Cada diferencia detectada se ha documentado con capturas de pantalla y métricas de comparación que se pueden observar en los reportes html de las herramientas utilizadas.

#### Análisis de configuración en Kraken:
* La integración de Kraken ha jugado un papel esencial en la automatización de pruebas para Ghost. Su configuración nos permitió simular interacciones de usuario con alta fidelidad en ambas versiones de la plataforma. Con Kraken, pudimos asegurar que la lógica de navegación y las funcionalidades clave se mantuvieran intactas tras la actualización de la versión 5.72.2. Detectamos algunos flujos de trabajo críticos que requerían atención debido a cambios en la interfaz, lo cual fue invaluable para priorizar correcciones antes del lanzamiento. La herramienta es muy versátil, sin embargo para poder controlar los screenshots de una forma más sistemática es requerido modificar su código fuente, debería contar con la opción de hacerlo programáticamente (Nota: Es probable que NO hayamos descubierto el mecanismo.). 

#### Análisis de configuración en Cypress: 
* Cypress, por su parte, facilitó la implementación de pruebas end-to-end más robustas. La claridad en los resultados de las pruebas nos ayudó a comprender el impacto del comportamiento del usuario final entre las versiones 5.72.2 y 4.44. La configuración de Cypress permitió un monitoreo detallado de las acciones en la aplicación y proporcionó una retroalimentación inmediata sobre los cambios que podrían perjudicar la experiencia del usuario, mejorando así nuestra respuesta a los problemas de usabilidad. Los cambios entre versiones que mas afectaron las pruebas en cypress fueron solos selectores data-test-id que no estaban presentes en la version 4.44 y tuvieron que ser reemplazados por selectores de clases, los flujos de las funcionalidades se mantuvieron relativamente igual salvo los que se mencionan en el reporte final y en las capturas de pantalla.

#### Análisis de configuración en Backstop: 
* BackstopJS ofreció una perspectiva única en la comparación visual al permitirnos capturar y comparar visualmente las interfaces de usuario de manera automática. La configuración de BackstopJS fue crucial para establecer puntos de referencia visuales de la versión 4.44 y compararlos con la versión 5.72.2. Identificamos rápidamente desviaciones en el diseño que no eran evidentes a simple vista. El uso de esta herramienta aceleró nuestra capacidad para validar el diseño y asegurarnos de que las actualizaciones visuales se alinearan con nuestras expectativas.

#### Análisis de configuración en Resemble 
* El uso de Resemble.js para evaluar las diferencias entre las versiones Ghost 5.72.2 y 4.44 ha aportado claridad en la gestión de cambios visuales. La herramienta ha demostrado ser fundamental para cuantificar y visualizar las discrepancias, permitiendo al equipo centrarse en ajustes específicos que afectan la experiencia del usuario. Gracias a Resemble.js, pudimos corroborar que la versión 5.72.2 introdujo variaciones visuales no presentes en la 4.44, lo que nos llevó a una acción correctiva más informada y eficaz. Este análisis ha sido crucial para mantener una alta coherencia visual y funcional entre actualizaciones sucesivas de Ghost, asegurando una transición suave para los usuarios y manteniendo la integridad del diseño a lo largo del tiempo. Para un análisis detallado consultar [aquí](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki/Analisis-de--Pros-y-Contras-de-Herramienta-Resemble-Js)





