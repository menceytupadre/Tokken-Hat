# 3. Implementación Práctica de HTML y CSS

## Estructura semántica base de un página empresarial

Todo portal corporativo parte de una plantilla HTML5 limpia que vincula su hoja de estilos CSS:

```html
<!DOCTYPE html>
<html lang ='es'>
<head>
    <meta charset='UTF-8'>
    <meta name='viewport' content='width=device-width, initial-scale=1.0'>
    <title>Tokken-Hat Solutions | Servicios IT</title>
    <link rel="stylesheet" href="./stylesheets/extra.css">
</head>
<body>
    <header class='cabecera-corporativa'>
        <nav aria-label='Menú principal'>
            <a href='#servicios'>Servicios</a>
            <a href='#contacto'>Contacto</a>
        </nav>
    </header>

    <main id='servicios'>
        <section class='rejilla-tarjetas'>
            <article class='tarjeta'>
                <h2>Infraestructura Cloud</h2>
                <p>Despliegue de servidores seguros y escalables</p>
            </article>
        </section>
    </main>

</body>
</html>
```
### Elemntos clave de la plantilla
*  **Declaración  y  metadatos  (`<head>`):**  La  etiqueta  `<!DOCTYPE  html>`  activa  el  modo  estándar  en  todos  los  navegadores  modernos,  mientras  que  `lang="es"`  indica  el  idioma  principal  para  lectores  de  pantalla  y  buscadores.  La  línea  `meta  name="viewport"`  es  indispensable  para  que  los  dispositivos  móviles  escalen  la  página  a  su  ancho  real  en  lugar  de  reducirla  como  si  fuera  una  pantalla  de  escritorio.
*  **Cabecera  y  navegación  accesible  (`<header>`  y  `<nav>`):**  Agrupan  la  identidad  superior  del  sitio  y  los  enlaces  principales.  El  atributo  `aria-label="Menú  principal"`  permite  que  las  tecnologías  de  asistencia  identifiquen  rápidamente  el  bloque  de  navegación.
*  **Contenido  principal  y  bloques  independientes  (`<main>`,  `<section>`  y  `<article>`):**  La  etiqueta  `<main>`  delimita  el  núcleo  único  de  la  página.  Dentro  de  ella,  `<section>`  agrupa  áreas  temáticas  y  cada  `<article>`  encapsula  una  unidad  de  información  autónoma  (como  cada  servicio  ofertado  por  la  empresa),  facilitando  su  reutilización  y  posicionamiento  SEO.


## Sistema de diseño corporativo con CSS3

Las empresas centralizan sus colores de marca mediante variables nativas (':root') y organizan sus tarjetas de servicios con **CSS Grid**:

```css
:root {
    color-primario: #16131300;
    color-fondo: #fa4c4c00;
    radio-borde: 8px;
}

body {
    font-family: system-ui, apple-system, sans-serif;
    background-color: var(color-fondo);
    margin: 0;
}

.rejilla-tarjetas {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1.5rem;
    padding: 2rem;
}

.tarjeta {
    background: #0000;
    border-top: 4px solid var(color-primario);
    border-radius: var(radio-borde);
    padding: 1.5rem;
}
```


### ¿Por qué las empresas usan `auto-fit` y `minmax()` en CSS Grid?
La instrucción `repeat(auto-fit, minmax(280px, 1fr))` indica al navegador que cree tantas columnas como quepan en el ancho disponible, garantizando que cada tarjeta mida como mínimo `280px` (ideal para pantallas de teléfono móvil) y se reparta el espacio sobrante a partes iguales (`1fr`). De este modo, las tarjetas pasan automáticamente de 1 columna en móvil a 2 en tableta o 3 en monitor de escritorio sin necesidad de escribir decenas de *media queries* manuales.

## Ventajas de separar HTML y CSS en archivos independientes
En el desarrollo web profesional se evita escribir estilos directamente en las etiquetas HTML. En su lugar, se establece una identidad para una clase y se edita desde un archivo `.css`.

1. **Caché del navegador:** Cuando un cliente navega por varias páginas de la empresa, el navegador descarga `estilos.css` una sola vez y lo reutiliza, reduciendo el consumo de ancho de banda y acelerando la navegación.
2. **Mantenimiento centralizado:** Una misma hoja de estilos da formato a decenas de páginas HTML simultáneamente, evitando inconsistencias visuales entre secciones.
3. **Trabajo en paralelo:** Permite que un desarrollador estructure el contenido HTML mientras otro ajusta el diseño visual en CSS sin generar conflictos sobre el mismo archivo.