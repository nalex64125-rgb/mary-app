# Mary App

Esta es una app de ventas llamada Mary. Puedes ver la página web directamente en `mary.html`.

## Cómo publicar gratis y permanentemente

### Opción 1: Netlify

1. Crea una cuenta gratis en https://www.netlify.com
2. Conecta tu repositorio de GitHub o arrastra la carpeta del proyecto
3. Configura el sitio para publicar desde la carpeta raíz (`/`)
4. Netlify detecta `index.html` y publica el sitio automáticamente

### Opción 2: GitHub Pages

1. Sube este proyecto a un repositorio en GitHub
2. Ve a la configuración del repositorio
3. Activa GitHub Pages y elige la rama `main` (o `master`) y carpeta `/`
4. Accede al sitio público que GitHub Pages te genera

### Recomendaciones

- Asegúrate de usar `index.html` para que la URL raíz cargue la aplicación
- `mary.html` es la página principal de Mary
- Para usar reconocimiento de voz, el sitio debe servirse con `https://`

## Archivos incluidos

- `mary.html` — Página de la aplicación
- `index.html` — Redirección a `mary.html`
- `netlify.toml` — Configuración para Netlify
- `server.js` — Servidor local opcional para pruebas
- `start-web.bat` — Arranca el servidor local en Windows
