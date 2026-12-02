# 2. Implementación Práctica de HTML y CSS

## Estructura semántica base de un página empresarial

Todo portal corporativo parte de una plantilla HTML5 limpia que vincula su hoja de estilos CSS:

'''html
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
'''

## Sistema de diseño corporativo con CSS3

Las empresas centralizan sus colores de marca mediante variables nativas (':root') y organizan sus tarjetas de servicios con **CSS Grid**;

'''css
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
'''


### ¿Por qué las empresas usan 'auto-fit' y 'minmax()' en CSS Grid?
Esta combinación permite que las tarjetas de productos o servicios se reordenen automáticamente en 1, 2 o 3 columnas según el ancho de pantalla del cliente, eliminando la necesidad de escribir manualmente cada sección de una tabla.