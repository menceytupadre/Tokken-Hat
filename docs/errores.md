# 4. Soluciones de errores comunes durante la instalación de MkDocs y Git
Durante la puesta en marcha del entorno documental en Windows con Visual Studio Code pueden producise varios fallos habituales de configuración. A continuación se documentan los errores detectados y su soluciones:

## 1. Error: "El término 'mkdocs' no se reconoce como un nombre en cmd

![Error de comando mkdocs no reconocido en PowerShell](assets/img/creando%20un%20nuevo%20proyecto.png)

### Causa:
Al instalar Python y ejecutar 'pip install mkdocs' los ejecutables se guardan dentro de la carpeta 'Scripts' de Python, pero Windows no siempre añade esa ruta a la variable de entorno 'PATH'.

![Instalando mkdocs en nuestro equipo](assets/img/instalacion%20mkdocs.png)

## Solución
Invocar MkDocs directamente a través del ejecutable de Python usando el parámetro `-m`:

```powershell
# Crear la estructura en la carpeta actual
C:\Users\<nombre_usuario>\AppData\Local\Python\pythoncore-<versión_python>\python.exe -m mkdocs new .

![Usando la ruta correcta para la creación del proyecto](assets/img/creando%20proyecto%20bien.png)

# Levantar el servidor de pruebas local
C:\Users\<nombre_usuario>\AppData\Local\Python\pythoncore-<versión_python>\python.exe -m mkdocs serve
```


---

## 2. Error al intentar navegar hacia un archivo `.exe` con `cd`

### Causa
Confundir la ruta del directorio de instalación de Python con el propio archivo ejecutable ('cd \python.exe'), lo que provoca un error 'PathNotFound' en PowerShell.

### Solución
El comando 'cd' solo acepta **carpetas**, nunca archivos. Se debe navegar únicamente hasta la carpeta alojada o ejecutar 'python.exe' directamente sin 'cd'.

---

## 3. Bloqueo de commits en VS Code por identidad de Git

### Causa
Al clonar el repositorio en un equipo nuevo, VS Code impide confirmar cambios si no se han configurado tanto el nombre de usuario ocmo el correo. Tampoco lo hará si se cometen errores tipográficos como escribir `user.mail` en lugar de `user.email`.

### Solución
Configurar ambos parámetros correctamente en la terminal integrada antes del primer *commit* (guardar cambios).

```powershell
git config user.name "nombre de usuario"
git config user.email "correo@electrónico.com"
```

### Error al intentar crear un 'Branch' en VS Code
Si el repositorio ya fue creado previamente en la web de GitHub, pulsar **Publish Branch** en VS Code devolverá `GitHub repository already exists`. En este caso, debe vincularse desde la terminal con `git remote add origin <url del repositorio>` y subir con `git push -u origin main`.