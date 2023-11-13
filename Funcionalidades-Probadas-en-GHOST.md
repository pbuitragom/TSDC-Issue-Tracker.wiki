# Funcionalidades Probadas en GHOST

Las pruebas E2E realizadas en la plataforma GHOST utilizando las herramientas Kraken y Cypress han permitido validar el comportamiento y la robustez de sus funcionalidades clave. A continuación, **se resumen general ** el conjunto de funcionalidades y escenarios probados.

## Índice

1. [Autenticación](#1-autenticación-auth)
2. [Miembros](#2-miembros-members)
3. [Páginas](#3-páginas-pages)
4. [Publicaciones](#4-publicaciones-post)
5. [Etiquetas](#5-etiquetas-tags)

---

# 1. Autenticación (Auth)
La autenticación es la puerta de entrada a GHOST, manejando el acceso de usuarios a través de la verificación de credenciales y asegurando la gestión adecuada de las sesiones de usuario.

### [Escenarios Cypress](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/cypress/cypress/e2e/Auth)
### Escenario:[Inicio de sesión](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/cypress/cypress/e2e/Auth/login_spec.cy.js)
* **Objeto de Página**: LoginPage
* **Dado** que estoy en la página de inicio de sesión
* **Cuando** ingreso mis credenciales válidas
* **Y** hago clic en el botón de inicio de sesión
* **Entonces** debería acceder al dashboard principal


---

# 2. Miembros (Members)
La gestión de miembros centraliza la administración de los usuarios de la plataforma, permitiendo la invitación, actualización y eliminación de miembros, clave para el manejo de una comunidad en línea.

## [Escenarios Kraken](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/kraken/features)

### Escenario: [Crear un Miembro](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/g_create_member.feature)
* **Objeto de Página**: MembersPage
* **Dado** que estoy en el panel de control de GHOST
* **Y** voy a la sección de miembros
* **Cuando** ingreso los datos para un nuevo miembro
* **Y** guardo esta información
* **Entonces** espero ver al nuevo miembro en la lista general de miembros


### Escenario: [Editar un Miembro](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/h_edit_member.feature)
* **Objeto de Página**: MemberEditPage
* **Dado** que he iniciado sesión y estoy en la página `MemberEditPage` correspondiente al miembro que deseo editar
* **Cuando** actualizo la información del miembro con un nuevo nombre y correo electrónico
* **Y** selecciono la opción para guardar los cambios
* **Entonces** debería ver la confirmación de que el miembro ha sido actualizado y su nombre y correo electrónico reflejados en la lista de miembros


### Escenario: [Miembro existente](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/i_alreadyexists_member.feature)
* **Objeto de Página**: MembersPage
* **Dado** que he iniciado sesión y estoy en la página `MembersPage`
* **Cuando** intento registrar un nuevo miembro con un correo electrónico que ya está en uso
* **Y** intento guardar esta información
* **Entonces** debería recibir una notificación de que ya existe un miembro con ese correo electrónico


### Escenario: [Eliminar un Miembro](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/j_delete_member.feature)
* **Objeto de Página**: MembersPage
* **Dado** que he iniciado sesión y estoy en la página `MembersPage`
* **Cuando** selecciono un miembro existente
* **Y** elijo la opción de eliminar al miembro
* **Entonces** el miembro seleccionado ya no debería aparecer en la lista de miembros


## [Escenarios Cypress](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/cypress/cypress/e2e/Members)


### Escenario: [Suplantación de un Miembro](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/cypress/cypress/e2e/Members/impersonate_member_spec.cy.js)
* **Objeto de Página**: MembersPage
* **Dado** que he iniciado sesión y estoy en la página `MembersPage`
* **Cuando** selecciono la opción de 'Suplantar' para un miembro existente
* **Y** realizo acciones en nombre del miembro
* **Entonces** todas las acciones realizadas deben reflejarse como si las hubiera hecho el miembro suplantado

### Escenario: [Eliminación de un Miembro](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/cypress/cypress/e2e/Members/delete_member_spec.cy.js)
* **Objeto de Página**: MembersPage
* **Dado** que he iniciado sesión y estoy en la página `MembersPage`
* **Cuando** selecciono un miembro existente
* **Y** elijo la opción de eliminar al miembro
* **Entonces** debería ver que el miembro ya no aparece en la lista de miembros

### Escenario: [Invitación de un Miembro](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/cypress/cypress/e2e/Members/invite_member_spec.cy.js)
* **Objeto de Página**: MembersPage
* **Dado** que he iniciado sesión y estoy en la página `MembersPage`
* **Cuando** envío una invitación a un nuevo miembro con un correo electrónico válido
* **Entonces** debería ver una confirmación de que la invitación ha sido enviada y el miembro invitado debería recibir un correo electrónico de invitación


---

# 3. Páginas (Pages)

Facilita la creación, publicación, actualización y eliminación de páginas estáticas dentro de GHOST, proporcionando una herramienta robusta para administrar contenido. 

## [Escenarios Kraken](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/kraken/features)

### Escenario: [Crear una Página](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/d_create_page.feature)
* **Objeto de Página**: PagesPage
* **Dado** que he iniciado sesión y estoy en la página `PagesPage` dentro de la interfaz de administración de GHOST
* **Cuando** selecciono la opción de crear una nueva página y completo los campos de título y contenido
* **Y** publico la página
* **Entonces** debería ver la nueva página listada en el área de páginas publicadas

### Escenario: [Actualizar una Página](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/e_update_page.feature)
* **Objeto de Página**: PagesPage
* **Dado** que estoy autenticado y navegando en la interfaz de `PagesPage`
* **Cuando** selecciono una página de la lista y entro en modo de edición
* **Y** modifico el título y contenido de la página
* **Y** confirmo los cambios guardando la información actualizada
* **Entonces** espero ver la página con el título y contenido actualizados reflejados en la lista de páginas


### Escenario: [Eliminar una Página](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/f_delete_page.feature)
* **Objeto de Página**: PagesPage
* **Dado** que he iniciado sesión y me encuentro en la interfaz de `PagesPage`
* **Cuando** selecciono una página de la lista y elijo la opción de eliminar
* **Y** confirmo la acción de eliminación
* **Entonces** no debería ver la página en el listado de páginas publicadas


## [Escenarios Cypress](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/cypress/cypress/e2e/Pages)

### Escenario: [Crear y Publicar una Página](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/cypress/cypress/e2e/Pages/create_publish_page_spec.cy.js)
* **Objeto de Página**: PagesPage
* **Dado** que he iniciado sesión y me encuentro en la interfaz de `PagesPage`
* **Cuando** accedo a la opción de crear una nueva página y completo los campos requeridos con información válida
* **Y** selecciono la opción de publicar la página
* **Entonces** espero ver la nueva página en la lista de páginas publicadas, confirmando que está disponible para los visitantes del sitio

### Escenario: [Eliminar una Página](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/cypress/cypress/e2e/Pages/delete_page_spec.cy.js)
* **Objeto de Página**: PagesPage
* **Dado** que he iniciado sesión y me encuentro en la interfaz de `PagesPage`
* **Cuando** elijo una página de la lista de páginas publicadas
* **Y** hago clic en la opción para eliminar la página seleccionada
* **Entonces** no debería encontrar esa página en la lista de páginas publicadas tras la eliminación

### Escenario: [Anular la publicación de una Página](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/cypress/cypress/e2e/Pages/unpublish_page_spec.cy.js)
* **Objeto de Página**: PagesPage
* **Dado** que he iniciado sesión y estoy navegando en la sección de páginas publicadas en `PagesPage`
* **Cuando** selecciono una página que está actualmente publicada
* **Y** elijo la opción para anular la publicación de la página
* **Entonces** debería confirmar la acción y la página debería volver al estado de borrador y no estar visible en el sitio web público

### Escenario: [Actualizar una Página](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/cypress/cypress/e2e/Pages/update_page_spec.cy.js)
* **Objeto de Página**: PagesPage
* **Dado** que he iniciado sesión y estoy en la sección de 'Páginas' (`PagesPage`)
* **Cuando** selecciono una página de la lista para editar
* **Y** modifico el título y/o el contenido de la página
* **Y** guardo los cambios realizados
* **Entonces** debería ver la página con el contenido actualizado reflejado tanto en el panel de administración como en el sitio web público

### Escenario: [Visualizar una Página publicada](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/cypress/cypress/e2e/Pages/view_published_page_spec.cy.js)
* **Objeto de Página**: PagesPage
* **Dado** que he iniciado sesión y estoy en la interfaz de administración de GHOST
* **Cuando** voy a la sección de 'Páginas Publicadas' dentro de `PagesPage`
* **Y** selecciono una página de la lista
* **Entonces** debería poder ver el contenido completo de la página tal como aparece en el sitio web público

---
# 4. Publicaciones (Post)

Publicar posts es la esencia de GHOST, permitiendo a los usuarios expresarse y compartir ideas a través de artículos que pueden ser creados, editados, programados o eliminados.

## [Escenarios Kraken](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/kraken/features)

### Escenario: [Crear un Post](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/a_create_post.feature)
* **Objeto de Página**: PostsPage
* **Dado** que he iniciado sesión en la plataforma GHOST y accedido a la sección `PostsPage` para la creación de posts
* **Cuando** ingreso un título y contenido válidos para un nuevo post
* **Y** hago clic en la opción de publicar el post
* **Entonces** espero ver el post que acabo de crear en la lista de posts publicados, confirmando que está visible para los lectores del sitio

### Escenario: [Actualizar un Post](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/b_update_post.feature)
* **Objeto de Página**: PostsPage
* **Dado** que he iniciado sesión y me encuentro en la página `PostsPage` donde se listan mis posts
* **Cuando** selecciono un post existente de la lista para editarlo
* **Y** actualizo el título y el contenido del post con información nueva
* **Y** guardo los cambios efectuados
* **Entonces** debo ver el post actualizado reflejado en la lista de posts con el nuevo título y contenido


### Escenario: [Eliminación de un Post](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/kraken/features/c_delete_post.feature)
* **Objeto de Página**: PostsPage
* **Dado** que estoy autenticado y navegando en mi lista de posts en `PostsPage`
* **Cuando** selecciono un post y elijo la opción de eliminar
* **Y** confirmo la acción de eliminación
* **Entonces** el post seleccionado no debe aparecer más en mi lista de posts


## [Escenarios Cypress](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/cypress/cypress/e2e/Post)

### Escenario: [Anular Publicación](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/cypress/cypress/e2e/Post/unpublish_post_spec.cy.js)
* **Objeto de Página**: PostsPage
* **Dado** que he iniciado sesión y estoy en la página `PostsPage` de publicaciones
* **Cuando** selecciono un post publicado
* **Y** elijo la opción para anular la publicación del post
* **Entonces** debería ver que el post ha cambiado a estado de 'Borrador' y no está disponible para los visitantes del sitio


### Escenario: [Crear una Publicación](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/cypress/cypress/e2e/Post/create_post_spec.cy.js)
* **Objeto de Página**: PostsPage
* **Dado** que he iniciado sesión y estoy en la página `PostsPage` de creación de posts
* **Cuando** accedo a la opción para crear un nuevo post
* **Y** ingreso un título y contenido para el post
* **Y** selecciono la opción de publicar el post
* **Entonces** espero ver el nuevo post en la lista de posts publicados, confirmando su creación y visibilidad en la plataforma


### Escenario: [Eliminación de una Publicación](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/cypress/cypress/e2e/Post/delete_post_spec.cy.js)
* **Objeto de Página**: PostsPage
* **Dado** que he iniciado sesión y me encuentro en la página `PostsPage` donde se listan las publicaciones
* **Cuando** selecciono una publicación existente
* **Y** elijo la opción para eliminar dicha publicación
* **Entonces** no debería ver la publicación en la lista de publicaciones activas, indicando que ha sido eliminada correctamente


### Escenario: [Programar Publicación](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/cypress/cypress/e2e/Post/schedule_post_spec.cy.js)
* **Objeto de Página**: PostsPage
* **Dado** que he iniciado sesión y me encuentro en la página `PostsPage` de publicaciones
* **Cuando** selecciono una publicación existente
* **Y** elijo la opción para programar la publicación en una fecha y hora futuras
* **Entonces** debería ver que la publicación está programada y no publicada inmediatamente, sino que aparecerá en la lista de publicaciones en la fecha y hora especificadas


### Escenario: [Actualizar Publicación](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/cypress/cypress/e2e/Post/update_post_spec.cy.js)
* **Objeto de Página**: PostsPage
* **Dado** que he iniciado sesión y me encuentro en la página `PostsPage` donde se listan las publicaciones
* **Cuando** selecciono una publicación existente para editar
* **Y** cambio el título y/o contenido de la publicación
* **Y** guardo los cambios realizados
* **Entonces** debería ver la publicación actualizada en la lista de publicaciones con el nuevo contenido

### Escenario: [Visualizar Post Publicados](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/cypress/cypress/e2e/Post/view_published_posts.cy.js)
* **Objeto de Página**: PostsPage
* **Dado** que he iniciado sesión y estoy en la página `PostsPage` donde se visualizan las publicaciones
* **Cuando** navego por la lista de publicaciones publicadas
* **Entonces** debería poder ver y acceder a todas las publicaciones que han sido publicadas en la plataforma

---
# 5. Etiquetas (Tags)

La administración de etiquetas en GHOST facilita la organización del contenido, permitiendo clasificar los posts y páginas con etiquetas que pueden ser públicas para los lectores o privadas para la gestión interna.

## [Escenarios Kraken](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/kraken/features)




## [Escenarios Cypress](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/cypress/cypress/e2e/Tags)

### Escenario: [Crear Tags Privados](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/cypress/cypress/e2e/Tags/create_private_tag_spec.cy.js)
* **Objeto de Página**: TagsPage
* **Dado** que he iniciado sesión y estoy en la sección de administración de etiquetas (`TagsPage`)
* **Cuando** elijo la opción para crear una nueva etiqueta
* **Y** ingreso un nombre para la etiqueta y la configuro como privada
* **Entonces** debería ver la nueva etiqueta listada como privada en la administración de etiquetas

### Escenario: [Crear Tags Públicos](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/cypress/cypress/e2e/Tags/create_public_tag_spec.cy.js)
* **Objeto de Página**: TagsPage
* **Dado** que he accedido al área de administración de GHOST y estoy en la página `TagsPage`
* **Cuando** selecciono la opción para añadir una nueva etiqueta
* **Y** introduzco los detalles de la etiqueta y la marco como pública
* **Y** confirmo y guardo la nueva etiqueta
* **Entonces** debería ver la etiqueta recién creada en la lista de etiquetas, disponible para ser asignada a posts y páginas

### Escenario: [Eliminar Tags](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/cypress/cypress/e2e/Tags/delete_tag_spec.cy.js)
* **Objeto de Página**: TagsPage
* **Dado** que estoy en el área de administración de GHOST en la página `TagsPage`
* **Cuando** selecciono una etiqueta existente
* **Y** elijo la opción para eliminar la etiqueta
* **Entonces** la etiqueta seleccionada no debe aparecer más en la lista de etiquetas

### Escenario: [Actualización Interna de Tags](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/cypress/cypress/e2e/Tags/update_internal_tag_spec.cy.js)
* **Objeto de Página**: TagsPage
* **Dado** que he iniciado sesión y estoy en la página de `TagsPage` en la administración de GHOST
* **Cuando** selecciono una etiqueta existente para editar
* **Y** cambio el nombre o la descripción de la etiqueta
* **Y** guardo los cambios
* **Entonces** debería ver los detalles actualizados de la etiqueta reflejados en la lista de etiquetas

### Escenario: [Actualización Pública de Tags](https://github.com/pbuitragom/TSDC-Issue-Tracker/blob/main/cypress/cypress/e2e/Tags/update_public_tag_spec.cy.js)

* **Objeto de Página**: TagsPage
* **Dado** que he iniciado sesión y estoy en la sección de etiquetas `TagsPage`
* **Cuando** selecciono una etiqueta pública para editarla
* **Y** actualizo la información como el nombre y la descripción
* **Y** aplico los cambios
* **Entonces** debería ver la información actualizada reflejada en la lista de etiquetas y disponible públicamente en la plataforma


---
---
### Observación
Los detalles completos de los casos de prueba para las funcionalidades de etiquetas se pueden encontrar en las carpetas de pruebas correspondientes para cada herramienta de testing:

- Para pruebas ejecutadas con **Kraken**, los escenarios y especificaciones o detalles están disponibles en [Escenarios Kraken](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/kraken/features).

- Para pruebas ejecutadas con **Cypress**, los escenarios y especificaciones o detalles están disponibles en [Escenarios Cypress](https://github.com/pbuitragom/TSDC-Issue-Tracker/tree/main/cypress/cypress/e2e).

