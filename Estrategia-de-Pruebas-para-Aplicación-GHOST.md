# Estrategia de Pruebas para Aplicación GHOST

# [Formato Word Completo de Estrategias de Pruebas](https://uniandes-my.sharepoint.com/:w:/g/personal/p_buitragom_uniandes_edu_co/Ee-GwGkwJ8RMorTjUG6YVX4B1TViyRUyv_vqIQ4s9eUYMQ?e=Ynw2fs)

## Información General Resumen del Formato Word [ver aquí completo](https://uniandes-my.sharepoint.com/:w:/g/personal/p_buitragom_uniandes_edu_co/Ee-GwGkwJ8RMorTjUG6YVX4B1TViyRUyv_vqIQ4s9eUYMQ?e=Ynw2fs)

- **Nombre Aplicación:** GHOST
- **Versiones:**
  - Ghost-CLI versión: 1.25.3
  - Ghost versión: 5.72.1
- **Descripción:** GHOST es un sistema de gestión de contenidos de código abierto enfocado en la creación y mantenimiento de blogs, con una arquitectura y diseño que promueven una experiencia de usuario rápida y eficiente.

## Funcionalidades Core

- Administración de usuarios, roles y perfiles
- Autenticación y registro de usuarios
- Creación y gestión de publicaciones
- Categorización y etiquetado
- Configuración de temas y apariencia
- Configuración general del sitio
- Gestión de comentarios
- Gestión de contenido y modificación de blogs
- Gestión de widgets y extensiones
- Integración con redes sociales y aplicaciones externas
- Optimización para motores de búsqueda
- Reporte de datos y análisis de comportamiento

## Modelo de Datos

- **Ubicación:** [ver aquí](https://uniandes-my.sharepoint.com/:w:/g/personal/p_buitragom_uniandes_edu_co/Ee-GwGkwJ8RMorTjUG6YVX4B1TViyRUyv_vqIQ4s9eUYMQ?e=Ynw2fs)

## Modelo de GUI

- **Archivo:** [ver aquí](https://uniandes-my.sharepoint.com/:w:/g/personal/p_buitragom_uniandes_edu_co/Ee-GwGkwJ8RMorTjUG6YVX4B1TViyRUyv_vqIQ4s9eUYMQ?e=Ynw2fs)

## Contexto de la Estrategia de Pruebas

### Resumen Objetivos

1. **Refactorización y Modularización de Pruebas :**
   - Integrar el patrón de diseño Page Objects usando Kraken y Cypress.
2. **Pruebas de Reconocimiento e Integración con Rippers y Monkey Test :**
   - Implementación de Rippers y Monkey Test para simular comportamientos de usuarios reales.
3. **Cobertura y Profundización de Pruebas Funcionales :**
   - Alcanzar cobertura completa en pruebas funcionales para características clave.
4. **Pruebas de Escenarios de Validación de Datos :**
   - Desarrollar y ejecutar pruebas de extremo a extremo y de integración de datos.
5. **Pruebas Exploratorias y de Regresión :**
   - Enriquecer el proceso de pruebas con sesiones dedicadas a pruebas exploratorias y de regresión.

### Distribución Temporal de las Iteraciones de Pruebas

- Duración Total del Proyecto de Pruebas: 8 semanas
- Horas de Trabajo Semanales por Persona: 8 horas
- Distribución detallada por semana y actividades [ver aquí](https://uniandes-my.sharepoint.com/:w:/g/personal/p_buitragom_uniandes_edu_co/Ee-GwGkwJ8RMorTjUG6YVX4B1TViyRUyv_vqIQ4s9eUYMQ?e=Ynw2fs).

## Presupuesto de Pruebas

- **Testers Senior (4):** 256 horas, $40 USD/hora, Costo Total: $10,240 USD
- **Instancia AWS EC2 (m5.2xlarge):** 200 horas, $0.384 USD/hora, Costo Total: $76.80 USD
- **Costo Total del Proyecto:** $10,316.80 USD

| Recurso                             | Total de horas | Costo Por Hora                         | Costo Total                          |
|-------------------------------------|----------------|----------------------------------------|--------------------------------------|
| Testers Senior (4)                  | 256 horas      | $40 USD (Costo por Hora por Tester)    | $10,240 USD (Costo Total de Testers) |
| Instancia AWS EC2 (m5.2xlarge)      | 200 horas      | $0.384 USD                             | $76.80 USD                           |
| **Total**                           |                |                                        | **$10,316.80 USD**                   |


## Recursos Humanos

- Irina Sinning, Juan Ortiz, Juan Ardila, Pedro Buitrago: Especialistas en pruebas automatizadas y rendimiento, con roles específicos en el proyecto.

## Recursos Computacionales

- **Computadores Personales de los QA:** Especificaciones técnicas estándar.
- **Instancia AWS para Ambiente de Pruebas:** Amazon EC2 (m5.2xlarge).

## TNT (Técnicas, Niveles y Tipos) de Pruebas
| Nivel   | Tipo                          | Técnica                                             | Objetivo Relacionado                                                                                                                                                                   |
|---------|-------------------------------|-----------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Sistema | Funcional y de e2e            | Pruebas Automatizadas y enfocadas con Page Objects (Kraken y Cypress) | Objetivo 1: Integrar el patrón de diseño Page Objects para mejorar la modularidad y mantenibilidad.                                                                               |
| Sistema | e2e                           | Pruebas con Page Objects (Kraken y Cypress)         | Objetivo 1 y 3: Lograr cobertura completa en pruebas funcionales para características claves y nuevas funcionalidades, incluyendo la internacionalización.                          |
| Sistema | Reconocimiento                | Pruebas con Rippers y Monkey Test                   | Objetivo 2: Implementar Rippers y Monkey Test para simular comportamientos de usuarios reales y garantizar la coherencia en el flujo de datos y la precisión en la ejecución de funciones. |
| Sistema | Análisis de calidad           | Análisis Estático de Código                         | Objetivo 4: Desarrollar y ejecutar pruebas de extremo a extremo y de integración de datos para garantizar la integridad y precisión en el manejo de datos.                           |
| Sistema | Regresión                     | Suite de Pruebas de Regresión Automatizadas         | Objetivo 5: Enriquecer el proceso de pruebas con sesiones de pruebas exploratorias y de regresión.                                                                                     |




- Detalles de las técnicas, niveles y tipos de pruebas [ver aquí](https://uniandes-my.sharepoint.com/:w:/g/personal/p_buitragom_uniandes_edu_co/Ee-GwGkwJ8RMorTjUG6YVX4B1TViyRUyv_vqIQ4s9eUYMQ?e=Ynw2fs).

## Asignación de Recursos Financieros y Temporales

- Detalles de la asignación de recursos [ver aquí](https://uniandes-my.sharepoint.com/:w:/g/personal/p_buitragom_uniandes_edu_co/Ee-GwGkwJ8RMorTjUG6YVX4B1TViyRUyv_vqIQ4s9eUYMQ?e=Ynw2fs).

## Planificación Temporal y Ejecución de Tareas Clave
| Semana  | Fase         | Actividades y Herramientas                            |
|---------|--------------|-------------------------------------------------------|
| Semana 1| Inicio       | Refactorización y Modularización con enfoque en Page Objects. (Cypress y Kraken) |
| Semana 3| Desarrollo   | Implementación de Pruebas de Reconocimiento e Integración. (Monkey y Rippers) |
| Semana 4| Desarrollo   | Implementación de Pruebas de Reconocimiento e Integración (Continuación). (Monkey y Rippers) |
| Semana 5| Profundización| Ejecución de pruebas funcionales y e2e. (Cypress y Kraken) |
| Semana 6| Profundización| Ejecución de pruebas funcionales y e2e (Continuación). (Cypress y Kraken) |
| Semana 7| Optimización | Enfoque en Validación de Datos y Análisis Estático. (Cypress y Kraken, Datos a priori y Faker) |
| Semana 8| Cierre       | Realización de Pruebas Exploratorias y de Regresión, y compilación de reportes. (VRT Backstop y Resemeble) |


- Detalles de la planificación y ejecución [ver aquí](https://uniandes-my.sharepoint.com/:w:/g/personal/p_buitragom_uniandes_edu_co/Ee-GwGkwJ8RMorTjUG6YVX4B1TViyRUyv_vqIQ4s9eUYMQ?e=Ynw2fs).

## Reporte de experiencia y resultados de las pruebas Semana 1

- [Análisis de Resultados de Semana 1 - Pros y Contras Pruebas con Kraken y Cypress](https://github.com/pbuitragom/TSDC-Issue-Tracker/wiki/An%C3%A1lisis-de-Resultados-de-Semana-1-Pros-y-Contras-Pruebas-con-Kraken-y-Cypress)

- [Videos de Semana 1 de Estrategias de Pruebas](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/EUR7iJFSlvRLub_Q0YDCOxsBmZH9RNtubIuWPr6F1nnKEg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=5vg4sn)

## Gestión de defectos

- [Registro de Incidencias](https://github.com/pbuitragom/TSDC-Issue-Tracker/issues )