# Portafolio personal (web_project_portfolio_es)

Portafolio de **Jesús Rodríguez**, desarrollador web front-end en formación. Proyecto del Sprint 4 del programa de Desarrollo Web de TripleTen.

## Descripción del proyecto

Sitio web de portafolio personal que funciona como tarjeta de presentación digital. La página incluye:

- **Perfil:** nombre, puesto, una breve descripción profesional, foto y enlaces para descargar el CV en PDF, ir a GitHub y ponerse en contacto.
- **Habilidades y herramientas:** iconos de las tecnologías que se dominan (HTML, CSS, JavaScript, Git, GitHub y ChatGPT).
- **Proyectos destacados:** tarjetas con imagen, tecnologías usadas, descripción y enlaces a la demo en vivo y a GitHub (la cafetería Triple Espresso y el sitio de Refaccionaria Cumplido).
- **Contacto:** correo electrónico y enlaces a Facebook, Instagram y X.

El diseño es responsivo y se adapta a tres estados principales: escritorio (más de 1023px), tableta (hasta 1023px) y móvil (hasta 767px), según el brief de Figma (1440px, 768px y 320px).

## Tecnologías y técnicas utilizadas

- HTML5 semántico (`main`, `section`, `footer`, `ul`, `li`, jerarquía de encabezados de `h1` a `h3`).
- CSS3 con metodología **BEM** y estructura de archivos por bloques (`blocks/`, `pages/`, `vendor/`).
- **Flexbox** y **CSS Grid** para la maquetación.
- **Media queries** con puntos de ruptura en 1023px y 767px.
- `aspect-ratio` y `object-fit: cover` para imágenes responsivas.
- Posicionamiento absoluto dentro de un contenedor relativo para superponer la capa con degradado (`linear-gradient`) y los iconos sobre las imágenes de las tarjetas.
- Fondo con luces creadas con `radial-gradient` y `calc()` en relación con el centro de la pantalla.
- Subrayado con degradado en los enlaces mediante `background-image` y `background-size`.
- Estados `:hover` con transiciones en todos los enlaces.
- Fuentes locales (Open Sans y Archivo Black) en formatos `.woff2` y `.woff`, conectadas con `@font-face`.
- Imágenes comprimidas e iconos en formato SVG.
- `normalize.css`, `.editorconfig` y Prettier para un código consistente.

## Enlace a GitHub Pages

https://jr4961627-sudo.github.io/web_project_portfolio_es/
