# [Escenarios de Pruebas con Kraken](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/kraken)
[Enlace a release](https://github.com/pbuitragom/TSDC-Issue-Tracker/releases/tag/semana-5)

A continuación se menciona un ejemplo de los escenarios de pruebas realizados con la herramienta Kraken para la funcionalidad de creación de posts en GHOST:

## Creación de Posts

Feature: Funcionalidad de creación de Posts

**Como** usuario **quiero** crear un post **para** compartirlo.

### Escenario: Crear Post
**Dado** que me autentico con el usuario administrador `pmbtgun@gmail.com`
**Cuando** ingreso a la opción de Post, solicito crear un Post y configuro su título y contenido
**Entonces** Ghost me indicará que ha creado el Post con el título configurado

Ver el detalle en [Crear un Post - Kraken](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/a_create_post.feature)


## [Carpeta Features](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/kraken/features)

- [Crear un Post](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/a_create_post.feature)
- [Actualizar un Post](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/b_update_post.feature)
- [Eliminación de un Post](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/c_delete_post.feature)
- [Crear una Página](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/d_create_page.feature)
- [Actualizar una Página](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/e_update_page.feature)
- [Eliminar una Página](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/f_delete_page.feature)
- [Crear un Miembro](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/g_create_member.feature)
- [Editar un Miembro](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/h_edit_member.feature)
- [Miembro existente](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/i_alreadyexists_member.feature)
- [Eliminar un Miembro](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/j_delete_member.feature)

## [Carpeta Steps Definitions](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/web/step_definitions/step.js)

Para un entendimiento detallado de las definiciones de pasos utilizados en los escenarios de prueba, por favor revisen el archivo `step.js` en el siguiente enlace:

[Definiciones de Pasos - Kraken](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/web/step_definitions/step.js)

Este archivo contiene las implementaciones de las acciones que se realizan en cada paso de los escenarios de prueba definidos para Kraken.
  