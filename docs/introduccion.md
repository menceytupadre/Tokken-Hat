# 1. HTML y CSS en el Entorno Empresarial

## El papel de HTML5 y CSS3 en una web corporativa

En el desarrollo web profesional, las empresas separan estrictamente el contenido de la presentación visual:

* **HTML5 :** Define el significado de cada bloque de información. Los buscadores como Google  y los lectores de pantalla dependen de que la empresa utilice etiquetas semánticas como por ejemplo (<`header`>, `<nav>`, `<article>`, `<footer>`) en lugar de contenedores genéricos sin significado.
* **CSS3 :** Controla la paleta de colores corporativa, tipografías, animaciones y la adaptación automática a pantallas de escritorio, tabletas y teléfonos móviles .

## Optimización frente a prácticas obsoletas

* **Maquetación** : Uso de tablas HTML o `float` para posicionar cajas mediante **CSS Flexbox** y **CSS Grid**.
 
* **Colores y fuentes**:  Valores repetidos en cientos de líneas  **Variables CSS** (`--color-primario`). 
 
* **Etiquetado**: Abuso de `<div>` para toda la página  Etiquetas semánticas HTML5 (`<main>`, `<section>`).
 
* **Adaptación móvil**:  Webs fijas en píxeles mediante el(`width: x`), unidades relativas mediante (`rem`, `%`, `vw`) y Media Queries.
