<!--El simbolo # se usa para titulos, mientras mas # pongas mas pequeño se vuelve el texto-->
# 4. Arquitectura y Requisitos del Proyecto

Para desarrollar portales web corporativos con **HTML5 y CSS3** y mantener su documentación técnica centralizada mediante **MkDocs**, es necesario contar con un entorno de trabajo estandarizado que garantice la compatibilidad entre todos los miembros del equipo.

## Requisitos técnicos del entorno

Antes de iniciar el desarrollo o la edición de manuales, cada puesto de trabajo debe disponer de las siguientes herramientas:
<!--Para las tablas usamos la Marckdown, los dos puntos alinean el texto de cada lado de la columnaa la izquierda-->
| Componente | Herramienta recomendada | Función en el proyecto |
| :--- | :--- | :--- |
| **Editor de código**|  Visual Studio Code | Edición de archivos `.md`, `.html`, `.css` y control visual de Git. |
| **Control de versiones** | Git + Cuenta de GitHub | Sincronización colaborativa entre desarrolladores y alojamiento remoto. |
| **Motor documental** | Python 3 + `mkdocs-material` | Compilación de archivos Markdown a sitio web estático con tema Material. |
| **Navegador y depuración** | Chrome / Edge / Firefox | Previsualización local (`127.0.0.1:8000`) e inspección de estilos CSS (DevTools). |

## Estructura de directorios del repositorio
<!--Usamos el enlace externo Marckdown que seria [El texto que se ve en el archivo](La URL)-->
Una empresa que trabaja bajo buenas prácticas separa estrictamente los contenidos documentales, las hojas de estilo personalizadas y los recursos gráficos. Esta es la arquitectura implantada en el repositorio oficial [menceytupadre/Tokken-Hat](https://github.com/menceytupadre/Tokken-Hat):
<!--el bloque de codigo lo organizamos con el ```text asi colocamnos el codigo como si fuera un arbol-->
```text
Tokken-Hat/
├── mkdocs.yml                   # Configuración global, tema Material y barra de navegación
└── docs/                        # Raíz del contenido documental compilado por MkDocs
    ├── index.md                 # Portada y resumen ejecutivo de la guía
    ├── introduccion.md          # Uso empresarial de HTML5 y CSS3
    ├── requisitos.md            # Requisitos del entorno y arquitectura del sitio
    ├── uso.md                   # Ejemplos prácticos de código semántico y rejillas CSS
    ├── errores.md               # Diagnóstico y solución de incidencias en Windows/Git
    ├── conclusiones.md          # Valoración final y hoja de ruta de mejoras
    ├── stylesheets/             # Hojas de estilo CSS propias
    │   └── extra.css            # Personalización visual de bloques de código e imágenes
    └── assets/                  # Capturas de pantalla y diagramas explicativos
        ├── estructura-html5.png
        ├── error-mkdocs-path.png
        └── entorno-vscode.png
```

![Entorno de trabajo y estructura de archivos en Visual Studio Code](assets/entorno-vscode.png)

## Personalización de interfaz y navegación (`mkdocs.yml`)

Para facilitar la lectura de guías técnicas extensas, hemos configurado el tema Material for MkDocs ([documentación oficial](https://squidfunk.github.io/mkdocs-material/)) con navegación en dos niveles y estilos CSS propios:

```yaml
theme:
  name: material
  language: es
  features:
    - navigation.tabs          # Barra superior horizontal para cambiar entre secciones
    - navigation.tabs.sticky   # Fija las pestañas superiores al hacer scroll
    - toc.integrate            # Integra el índice de apartados en el menú izquierdo
    - navigation.tracking      # Ilumina el progreso de lectura en tiempo real
    - content.code.copy        # Botón de copiado rápido en bloques HTML/CSS

extra_css:
  - stylesheets/extra.css
```

??? tip "Haz clic para ver cómo funciona el seguimiento de progreso y el CSS propio"
* **Barra superior:** Agrupa las 6 páginas principales en pestañas horizontales siempre accesibles desde la cabecera.

* **Seguimiento lateral izquierdo:** Muestra todos los subtítulos (`##` y `###`) de la página actual en el panel izquierdo y resalta automáticamente la sección por la que vas leyendo.

* **Hoja `extra.css`:** Añade bordes laterales corporativos a los bloques de código y sombras suaves a las capturas de pantalla para mejorar el contraste visual.
