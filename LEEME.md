# Sitio web gac.cl

Sitio estático (HTML) de GAC Gestión Ambiental Consultores, diseño "propuesta G" (con movimiento) según la guía de marca (azul #0068B3, grises técnicos, verde solo como acento). No usa Gamma ni ningún servicio pagado.

## Estructura

| Ruta | Contenido |
| --- | --- |
| `index.html` | Toda la página: textos, estilos y menú |
| `img/logo-blanco.png`, `img/logo-azul.png`, `img/favicon.png` | Logos e ícono de la pestaña |
| `img/hero.gif`, `img/hero.jpg` | Fondo de la portada (animado y foto de respaldo) |
| `img/propuestas/` | Fotos de la portada, cifras y servicios. Son fotos de referencia de Wikimedia Commons con licencia libre; sus créditos están en `creditos.json` y en el pie del sitio. Reemplazar por fotos propias manteniendo los nombres |
| `img/equipo/` | Fotos del equipo ejecutivo (una por persona) |
| `img/servicios/` | Imágenes de las 4 etapas de servicio |
| `img/oficinas/` | Fotos de las oficinas |
| `docs/politica-gestion-integrada-gac.pdf` | Política de Gestión de Calidad |
| `CNAME` | Dominio del sitio (gac.cl), lo usa GitHub Pages |

## Cambios frecuentes

- **Cambiar una foto del equipo:** reemplazar el archivo en `img/equipo/` manteniendo el mismo nombre (por ejemplo `leslie-lira.jpg`). Idealmente cuadrada, de unos 400 × 400 px. Si falta una foto, el sitio muestra las iniciales.
- **Agregar o quitar una persona:** en `index.html`, buscar `const team=` (al final del archivo). Cada persona es una línea `["Nombre","Cargo","nombre-de-la-foto"]`. Agregar o borrar una línea, y poner la foto en `img/equipo/` con ese nombre y `.jpg`.
- **Cambiar textos o cifras:** editar `index.html` con cualquier editor de texto (por ejemplo, Bloc de notas o VS Code) y buscar el texto que se quiere cambiar.
- **Cambiar la política de calidad:** reemplazar el PDF en `docs/` con el mismo nombre.

Después de cualquier cambio hay que volver a subir los archivos al hosting.

## Fotos de la portada

La portada alterna las imágenes listadas al inicio de `index.html` (bloques `<div class="sl" ...>`). Cada una tiene un `data-cap` con el texto que aparece abajo a la derecha. Para cambiar una foto, reemplazar el archivo en `img/propuestas/` con el mismo nombre y actualizar su `data-cap` y el crédito del pie si ya no es de Wikimedia.
