# Tripleten web_project_around_es

## Alrededor de los EE. UU. (Around The U.S.)

Página web interactiva donde el usuario puede editar su perfil y gestionar una galería de fotos de lugares de Estados Unidos. Es el Proyecto 8 del bootcamp de desarrollo web de TripleTen.

## Ver en línea

https://luissherrera.github.io/web_project_around_es/

## Funcionalidad

- Las tarjetas iniciales se generan con JavaScript a partir de un `<template>` HTML y del array `initialCards`.
- Editar el perfil: la ventana emergente se abre con los datos actuales y al guardar actualiza el nombre y la descripción.
- Agregar una tarjeta: el formulario "Nuevo lugar" crea una tarjeta nueva al inicio de la galería.
- Me gusta: el corazón de cada tarjeta cambia de color al hacer clic.
- Eliminar: el botón de papelera quita la tarjeta de la página.
- Ver imagen: al hacer clic en una foto se abre una ventana emergente con la imagen ampliada y su título.
- Si a una tarjeta le falta el nombre o el enlace, se muestra "Sin título" y una imagen de marcador de posición.

## Tecnologías

- HTML5 semántico y elemento `<template>`
- CSS3 con metodología BEM, Flexbox, Grid y media queries
- JavaScript (manipulación del DOM, eventos, parámetros predeterminados)
- Git y GitHub

## Estructura

- `index.html`: marcado de la página
- `pages/index.css` y `blocks/`: estilos por bloques (BEM)
- `scripts/index.js`: lógica de la página
- `images/` y `vendor/`: imágenes, fuentes y normalize.css
