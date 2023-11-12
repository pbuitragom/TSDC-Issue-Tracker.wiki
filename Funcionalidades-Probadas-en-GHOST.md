# Funcionalidades Probadas en GHOST

Las pruebas E2E realizadas en la plataforma GHOST mediante las herramientas Kraken y Cypress. 

## Índice

- [Autenticación](#autenticación)
- [Miembros](#miembros)
- [Páginas](#páginas)
- [Publicaciones](#publicaciones)
- [Etiquetas](#etiquetas)

---

## Autenticación

### Escenario: Inicio de sesión exitoso
* **Page Object**: LoginPage

* **Given** un usuario con permisos válidos
* **When** el usuario ingresa sus credenciales en LoginPage
* **Then** el usuario es redirigido al Dashboard

### Escenario: Fallo de inicio de sesión con credenciales inválidas
* **Page Object**: LoginPage

* **Given** un usuario con credenciales inválidas
* **When** el usuario intenta iniciar sesión en LoginPage
* **Then** se muestra un mensaje de error de autenticación

---

## Miembros

### Escenario: Eliminación de un miembro existente
* **Page Object**: MembersPage

* **Given** un miembro existente en MembersPage
* **When** el usuario elimina al miembro
* **Then** el miembro no se muestra en la lista de MembersPage

---

## Páginas

### Escenario: Crear y publicar una página con contenido válido
* **Page Object**: CreatePage

* **Given** el formulario de creación de página en CreatePage
* **When** el usuario completa y publica una nueva página
* **Then** la página se lista en el área de páginas publicadas

---

## Publicaciones

### Escenario: Crear una publicación con todos los campos requeridos
* **Page Object**: CreatePostPage

* **Given** el formulario de creación de post en CreatePostPage
* **When** el usuario completa y publica una nueva publicación
* **Then** la publicación se muestra en la lista de publicaciones

---

## Etiquetas

### Escenario: Crear una etiqueta pública con nombre y descripción
* **Page Object**: TagsPage

* **Given** el formulario de creación de etiquetas en TagsPage
* **When** el usuario introduce un nombre y una descripción para una nueva etiqueta
* **Then** la etiqueta se añade a la lista de TagsPage

---


