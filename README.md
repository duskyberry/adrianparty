# Adrián's Birthday — invitación web

Sitio estático listo para Netlify / GitHub Pages.

## Estructura
- `index.html` — la invitación completa (autocontenida).
- `assets/` — fotos del álbum, GIFs y `og.jpg` (miniatura para WhatsApp).

## Publicar
1. Sube el contenido de esta carpeta a la raíz de tu repo de GitHub.
2. En Netlify: *Add new site → Import from Git* → elige el repo. Build command: vacío. Publish directory: `/`.
3. Pon el nombre del sitio como `adrianparty` para que quede en https://adrianparty.netlify.app/

## Miniatura de WhatsApp
Las etiquetas Open Graph ya apuntan a `https://adrianparty.netlify.app/assets/og.jpg`.
Si WhatsApp muestra una vista previa vieja, agrega `?v=2` al final del enlace al compartirlo.
