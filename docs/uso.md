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

Las empresas centralizan sus colores de marca mediante variables nativas (':root')