# Login · Sitio temático de Dragon Ball Z

Sitio web estático con una pantalla de inicio de sesión y páginas informativas sobre Dragon Ball Z, construido con HTML5, CSS3 y Bootstrap 5.

**[Ver demo en vivo](https://aldair-desarrollador-de-software.github.io/Login/)**

<img width="1366" height="768" alt="Captura de la pantalla de inicio de sesión" src="https://github.com/user-attachments/assets/ba512e00-0964-4fef-9750-1ee03fa9dba5" />

> [!IMPORTANT]
> Este proyecto es una **maqueta de interfaz (front-end)**. El formulario y los botones de redes sociales no autentican usuarios, no validan credenciales ni envían datos. No introduzcas contraseñas reales.

## Contenido

- [Características](#características)
- [Tecnologías](#tecnologías)
- [Instalación](#instalación)
- [Cómo usarlo](#cómo-usarlo)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Personalización](#personalización)
- [Despliegue](#despliegue)
- [Limitaciones conocidas](#limitaciones-conocidas)
- [Contribuir](#contribuir)
- [Créditos y aviso legal](#créditos-y-aviso-legal)

## Características

- Pantalla de inicio de sesión con dos columnas: redes sociales (Apple, X, Instagram, Facebook y Google) y correo electrónico.
- Menú de navegación hacia las secciones del sitio.
- Página informativa sobre la serie y sus personajes.
- Página de noticias con un video de YouTube incrustado.
- Página sobre la historia y el impacto cultural de la franquicia.
- Página dedicada a la película *Dragon Ball Super: Super Hero*.

## Tecnologías

| Tecnología | Uso |
|---|---|
| HTML5 | Estructura de las páginas |
| CSS3 | Estilos propios dentro de cada archivo |
| [Bootstrap 5.3.2](https://getbootstrap.com/docs/5.3/) | Estilos y utilidades, cargado desde CDN |

No requiere Node.js, dependencias ni proceso de compilación.

## Instalación

### Requisitos

- Un navegador web moderno.
- Conexión a internet (Bootstrap, las imágenes y los videos se cargan desde servidores externos).
- [Git](https://git-scm.com/), opcional, para clonar el repositorio.

### Pasos

```bash
git clone https://github.com/Aldair-Desarrollador-de-Software/Login.git
cd Login
```

También puedes descargar el proyecto desde **Code → Download ZIP** en GitHub.

## Cómo usarlo

### Opción 1: abrir directamente

Haz doble clic en `index.html`.

### Opción 2: servidor local (recomendada)

Algunos contenidos incrustados, como el video de YouTube, pueden fallar al abrir el archivo directamente. Con un servidor local se evita ese problema.

```bash
# Con Python 3 (en Windows puede ser "python" en lugar de "python3")
python3 -m http.server 8000
```

Después abre <http://localhost:8000> en el navegador.

Si usas Visual Studio Code, otra alternativa es la extensión **Live Server**: clic derecho sobre `index.html` → **Open with Live Server**.

### Navegación

La página principal es `index.html`. Desde su menú superior puedes entrar a:

| Opción del menú | Archivo | Contenido |
|---|---|---|
| 🎮 Informacion | `Inicio.html` | Qué es Dragon Ball Z, personajes y transformaciones |
| 📰 Noticias | `Noticias.html` | Personajes destacados, video y próximos eventos |
| 🏢 Empresa | `Empresa.html` | Historia, evolución e impacto cultural |
| 🎥 Pelicula | `Pelicula.html` | Resumen y video de la película |

Para volver al inicio desde `Inicio.html`, `Noticias.html` o `Empresa.html`, usa el botón **Atrás** del navegador.

## Estructura del proyecto

```text
Login/
├── index.html       # Pantalla de inicio de sesión y menú principal
├── Inicio.html      # Información de la serie
├── Noticias.html    # Noticias y video
├── Empresa.html     # Historia de la franquicia
├── Pelicula.html    # Dragon Ball Super: Super Hero
└── README.md        # Documentación
```

## Personalización

| Qué cambiar | Dónde |
|---|---|
| Imagen de fondo del login | `index.html`, propiedad `background-image` de `body` |
| Colores y diseño | Bloque `<style>` o clases de Bootstrap de cada página |
| Enlaces del menú | Etiqueta `<nav>` en `index.html` y `Pelicula.html` |
| Icono de la pestaña | `<link rel="icon">` en cada página |
| Video de noticias | Atributo `src` del `<iframe>` en `Noticias.html` |
| Video de la película | Etiqueta `<source>` en `Pelicula.html` |

## Despliegue

Al ser un sitio estático, funciona en cualquier hosting de archivos. Para publicar tu propia copia con GitHub Pages:

1. Haz un *fork* del repositorio.
2. Entra a **Settings → Pages**.
3. En **Source**, selecciona **Deploy from a branch**.
4. Elige la rama `main` y la carpeta `/ (root)`, y guarda.

El sitio quedará disponible en `https://TU-USUARIO.github.io/Login/`.

## Limitaciones conocidas

- El inicio de sesión no tiene funcionalidad.
- El video de `Pelicula.html` usa un enlace temporal, por lo que puede no reproducirse.
- La pantalla de login no está adaptada a dispositivos móviles.
- Solo `Pelicula.html` incluye un enlace para regresar al inicio.
- Las imágenes dependen de sitios de terceros y pueden dejar de estar disponibles.

## Contribuir

1. Haz un *fork* del proyecto.
2. Crea una rama: `git checkout -b mejora/nombre-de-la-mejora`
3. Guarda tus cambios: `git commit -m "Describe la mejora"`
4. Sube la rama: `git push origin mejora/nombre-de-la-mejora`
5. Abre un *Pull Request*.

## Créditos y aviso legal

Desarrollado por [Aldair-Desarrollador-de-Software](https://github.com/Aldair-Desarrollador-de-Software).

Proyecto de fans sin afiliación oficial. *Dragon Ball*, sus personajes, imágenes y videos, así como los logotipos de las redes sociales, pertenecen a sus respectivos titulares.
