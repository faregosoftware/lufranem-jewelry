# LUFRANEM JEWELRY

Sitio web de la joyería LUFRANEM JEWELRY: presentación de la marca, catálogo de joyas con compras y pedidos por WhatsApp.

## Estructura de la página
1. **Encabezado**: logo, menú (Inicio, Colecciones, Catálogo, Nosotros, Servicios, Contacto) y compras.
2. **Portada**: diapositivas que cambian solas (con foto de fondo o dibujo de joya).
3. **Beneficios**: materiales certificados, garantía, listo para regalar, atención personal.
4. **Colecciones**: Anillos, Collares, Aretes, Pulseras, Relojes; cada recuadro filtra el catálogo.
5. **Catálogo**: filtros por categoría y material, buscador, orden por precio.
   - "Se vende en línea" activado = precio y botón **Agregar**.
   - Desactivado = precio "desde" (o "a consulta") y botón **Consultar** por WhatsApp.
6. **Nuestra historia**, **Misión, Visión y Valores**.
7. **Servicios**: grabado, ajuste de talla, limpieza, diseño a medida, reparaciones, empaque.
8. **Guía de tallas de anillo**.
9. **Galería** y **Videos** (cada sección se muestra solo si tiene contenido).
10. **Visítanos**: dirección, teléfono, horario con "Abierto/Cerrado ahora" y "Cómo llegar".
11. **Pie de página** con redes sociales.

El carrito de compras arma el mensaje con las joyas, cantidades, total, nombre, entrega y notas (talla, grabado) y lo abre en WhatsApp.

## Cómo editar el contenido (panel Pages CMS)
Todo el contenido se edita desde un panel con formularios, sin tocar código:
- **Joyas (catálogo)** → `content/productos.json`: nombre, categoría, material, precio, venta en línea, descripción, foto, destacado y "Mostrar en la web".
- **Textos, fotos y contacto** → `content/sitio.json`: WhatsApp, moneda, correo, redes, zona horaria, portada, colecciones, historia, misión, visión, valores, servicios, galería, videos y tienda (dirección, coordenadas del mapa, teléfono y horario).

**Entrar al panel**
1. Abre https://app.pagescms.org e inicia sesión con la cuenta de GitHub **faregosoftware**.
2. La primera vez, autoriza a Pages CMS y dale acceso al repositorio **lufranem-jewelry**.
3. Elige el repositorio **lufranem-jewelry** (rama `main`).
4. Verás **Joyas (catálogo)** y **Textos, fotos y contacto**. Edita, sube fotos y pulsa **Save**. La web se actualiza en 1–2 minutos.

**Agregar una joya:** Joyas (catálogo) → Lista de joyas → Add → nombre, categoría, material, precio. Activa "Se vende en línea" para que tenga botón **Agregar**; apagado muestra **Consultar** por WhatsApp. Sube la foto y activa "Mostrar en la web" → Save.

**Ocultar sin borrar:** apaga "Mostrar en la web" en la joya.

**Cambiar la portada:** Textos, fotos y contacto → Portada. Cada elemento es una diapositiva (foto, títulos, botón y a qué categoría lleva).

**Invitar a otra persona** (por ejemplo, una empleada): en el panel, Settings → Collaborators → invitar por correo. No necesita cuenta de GitHub.

Fotos en `fotos/` (mejor JPG de menos de 1 MB) y videos en `videos/` (MP4 de menos de 10 MB). Logos: `logo.png`, `logo-diamante.png`, `logo-lj.png`, `logo-texto.png`.

## Publicar con GitHub Pages
Settings → Pages → Branch: `main` / root. El sitio queda en `https://faregosoftware.github.io/lufranem-jewelry/`.

## Probar en tu computadora
El contenido se carga desde los archivos JSON, así que hay que abrirlo con un servidor:
```
python3 -m http.server 8000
```
y entrar a http://localhost:8000
