# Guía Técnica: Desarrollo web corporativo con HTML5 y CSS3

Documentación técnica elaborada para explicar cómo las empresas modernas diseñan, estructuran y optimizan sus portales web mediante estándares abiertos (**HTML5** y **CSS3**), así como el flujo de trabajo documental implementado con **MkDocs** y **GitHub Pages**.

## 1. Propósito y alcance del proyecto
En el entorno empresarial actual, la calidad de una plataforma web depende tanto de la solidez de su código fuente como de la claridad de su documentación técnica. Este proyecto responde a la necesidad de estandarizar dos áreas críticas dentro del departamento de sistemas y desarrollo web:

* **Normalización del desarrollo frontend:** Establecer criterios técnicos verificables sobre el uso de estándares abiertos para garantizar que las webs corporativas sean accesibles, mantenibles y compatibles con cualquier dispositivo.
* **Modernización de la gestión documental:** Sustituir las plantillas HTML estéticas sin control de cambios por una plataforma web estática centralizada, versionada en Git y compilada automáticamente.

!!!info "Enfoque de esta documentación"
Este sitio no constituye un tutorial básico de etiquetas aisladas, sino un **manual técnico de referencia** dirigido al equipo de desarrollo y administración de sistemas de la empresa. En él se documentan las decisiones de arquitectura, las buenas prácticas de maquetación corporativa y los procedimientos operativos de mantenimiento.

## 2. Arquitectura del portal documental
La plataforma ha sido diseñada siguiendo la metodología **Docs-as-Code** (documentación tratada con el mismo rigo que el código fuente). Todo el contenido se redacta en lenguaje **Markdown** dentro de un repositorio controlado por Git y se transforma en un sitio web estático.

### Funcionamiento de la interfaz de lectura
Para facilitar la consulta rápida de especificaciones técnicas, la interfaz incorpora tres mecanismos de navegación integrados:

1. **Barra de navegación superior:** Agrupa las seis áreas técnicas principales en pestañas fijas que permiten cambiar de bloque documental desde cualquier punto de la lectura.
2. **Índice lateral con seguimiento de progreso:** El panel izquierdo extrae automáticamente la jerarquía de apartados de la página activa y resalta en tiempo real la sección visible en pantalla conforme avanza el desplazamiento.
3. **Motor de búsqueda:** Analiza todos los encabezados y términos técnicos del sitio para ofrecer resultados con sugerencias y resaltado de coincidencias.

## Estructura de contenidos del sitio
La documentación se divide en seis módulos independientes configurados en el archivo `mkdocs.yml`:

| Sección | Archivo fuente | Contenido documentado |
| :--- | :--- | :--- |
| **Inicio** | `docs/index.md` | Presentación institucional, alcance técnico y arquitectura del portal. |
| **1. HTML y CSS en empresas** | `docs/introduccion.md` | Evolución tecnológica, semántica web, accesibilidad, SEO y diseño adaptable en entornos corporativos. |
| **2. Arquitectura y requisitos** | `docs/requisitos.md` | Especificaciones del entorno local, estructura de directorios y configuración avanzada de `mkdocs.yml`. |
| **3. Implementación ptáctica** | `docs/uso.md` | Flujo operativo de desarrollo web, gestión dehojas de estilo, control de versiones y despliegue continuo. |
| **4. Errores comunes** | `docs/errores.md` | Registro técnico de incidencias reales en Windows, Python, MkDocs y Git junto con su resolución. |
| **5. Conclusiones** | `docs/conclusiones.md` | Evaluación de resultados obtenidos y hoja de ruta para futuras mejoras de automatización. |

## 4. Ficha técnica y control del proyecto
* **Caso de estudio:** Tokken-Hat Solutions S.L. (Área de infraestructura y desarrollo web).
* **Autores y responsables técnicos:** Mencey Santana Garay y Junior Alejandro Osuna Antunez.
* **Repositorio de código fuente:** github.com/menceytupadre/Tokken-Hat
* **Entorno de publicación:** Sitio estático publicado en **Github Pages** a partir de la rama compilada `gh-pages`.