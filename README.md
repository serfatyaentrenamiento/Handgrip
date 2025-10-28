```markdown
# HandGrip Kit — Archivos listos para subir (modals + ARS prices)

Contenido:
- index.html — Página con hero, productos, modals para cada producto (con descripción y precio en ARS), equipo y contacto.
- style.css — Estilos principales.
- assets/images/ — carpeta recomendada para imágenes (no incluida aquí).

Estructura recomendada:
- /index.html
- /style.css
- /assets/images/prod-1.jpg
- /assets/images/prod-1-thumb.jpg
- /assets/images/prod-2.jpg
- /assets/images/prod-2-thumb.jpg
- /assets/images/prod-3.jpg
- /assets/images/prod-3-thumb.jpg
- /assets/images/team-*.jpg (team-diego.jpg, team-sofia.jpg, ...)

Cómo probar localmente:
1. Crea una carpeta y pega index.html y style.css dentro. Crea la carpeta assets/images y coloca ahí tus imágenes con los nombres sugeridos.
2. Desde la carpeta del proyecto, inicia un servidor local (recomendado):
   - Python 3:
     python3 -m http.server 8000
     Abrí http://localhost:8000 en tu navegador.

Cómo publicar (opciones rápidas):
- Netlify (drag & drop):
  1. Comprimí la carpeta (ZIP).
  2. Arrastrala a https://app.netlify.com/drop y obtendrás una URL pública inmediata.

- GitHub Pages:
  1. Creá un repo en GitHub y subí los archivos.
  2. En Settings -> Pages seleccioná la rama main y root (/).
  3. Esperá la URL pública.

Notas importantes:
- Los precios en los modals están en ARS (ej.: ARS 12.500). Modificalos en index.html según necesites.
- Si reemplazás imágenes con el mismo nombre y no ves los cambios, renombrá el archivo (ej. prod-1-v2.jpg) para evitar caché.
- El formulario de contacto tiene validación y envío simulado. Para envío real, integra un endpoint o un servicio (Netlify Forms / Formspree).

Si querés que lo suba yo a tu repo y haga el deploy:
- Podés invitarme como colaborador al repo (usuario: serfatyaentrenamiento) o darme permisos temporales, o:
- Yo te guío paso a paso para que lo subas (te doy los comandos de git listos).

```