# HandGrip Kit — Archivos listos para subir

Contenido:
- `index.html` — Página completa (hero, productos, equipo, contacto, footer).
- `style.css` — Estilos (paleta negro/gris + acento lima/azul), responsive, animaciones y validación.
- Recursos: todas las imágenes son URLs públicas (Unsplash) y avatares de ejemplo (pravatar). Puedes reemplazarlas por tus propias imágenes manteniendo las rutas relativas.

Cómo probar localmente (rápido):
1. Guarda `index.html` y `style.css` en la misma carpeta.
2. Abre `index.html` con doble clic (protocolo file://). Recomendado usar servidor local para evitar limitaciones en scripts:
   - Python 3:
     ```bash
     python3 -m http.server 8000
     ```
     Luego abre: `http://localhost:8000`
   - VS Code: instala la extensión Live Server, abre la carpeta y "Open with Live Server".

Cómo publicar en Internet (opciones simples):
- GitHub Pages:
  1. Crea un repo en GitHub y sube los archivos.
  2. En Settings -> Pages selecciona Branch: `main` y carpeta `/ (root)`.
  3. Espera la URL `https://TU_USUARIO.github.io/TU_REPO/`.

- Netlify (drag & drop):
  1. Comprime la carpeta en ZIP.
  2. Ve a https://app.netlify.com/drop y arrastra el ZIP.
  3. Obtendrás una URL pública inmediata.

- Vercel:
  1. Crea un repo en GitHub con los archivos.
  2. Importa el repo en vercel.com -> Deploy.
  3. URL pública y deploy automático en cada push.

Notas importantes:
- Formulario: el envío está simulado en el script. Para enviar datos en producción:
  - Añadí un `fetch()` al endpoint de tu backend o usá servicios como Netlify Forms, Formspree o Getform.
- Cambiar acento:
  - Para usar azul eléctrico: cambia `<body class="theme-lime">` por `<body class="theme-blue">`.
- Reemplazar imágenes:
  - Sustituí las URLs del hero, tarjetas o avatares por rutas relativas a tu carpeta `images/` si subes imágenes locales.

Si querés (lo puedo hacer yo ahora sin que tengas que hacer nada):
- Generar un ZIP con todos los archivos listo para descargar.
- Subir los archivos a un repo de GitHub y activar GitHub Pages (necesito que me indiques el nombre del repo o me des acceso).
- Hacer el deploy por Netlify y darte la URL pública (si querés, te guío o lo hago por vos si me das autorización).

¡Listo! Guardá los archivos y subilos al servicio que prefieras — si querés que lo suba yo, decime a qué opción (GitHub/Netlify) y te lo preparo.