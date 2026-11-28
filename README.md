# LUFRANEM JEWELRY

Sitio web de la joyería LUFRANEM JEWELRY: presentación de la marca, catálogo de joyas con bolsa de compras y pedidos por WhatsApp.

## Estructura de la página
1. **Encabezado**: logo, menú (Inicio, Colecciones, Catálogo, Nosotros, Servicios, Contacto) y bolsa de compras.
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

La bolsa arma el mensaje con las joyas, cantidades, total, nombre, entrega y notas (talla, grabado) y lo abre en WhatsApp.

## Cómo editar el contenido (panel Pages CMS)
Todo el contenido vive en dos archivos:
- `content/sitio.json`: WhatsApp, moneda, redes, portada, colecciones, historia, misión, visión, valores, servicios, galería y tienda.
- `content/productos.json`: joyas (nombre, categoría, material, precio, venta en línea, foto o dibujo, destacado, visible).

1. Abre https://app.pagescms.org e inicia sesión con la cuenta de GitHub **faregosoftware**.
2. Elige el repositorio **lufranem-jewelry**.
3. Verás **Joyas (catálogo)** y **Textos, fotos y contacto**.
4. Edita, sube fotos y pulsa **Save**. La web se actualiza en 1–2 minutos.

Las fotos se guardan en `fotos/` y los videos en `videos/`. Logos: `logo.png` (completo), `logo-diamante.png`, `logo-lj.png`, `logo-texto.png`. Para el catálogo funcionan mejor fotos cuadradas con fondo claro.

## Publicar con GitHub Pages
Settings → Pages → Branch: `main` / root. El sitio queda en `https://faregosoftware.github.io/lufranem-jewelry/`.

## Probar en tu computadora
El contenido se carga desde los archivos JSON, así que hay que abrirlo con un servidor:
```
python3 -m http.server 8000
```
y entrar a http://localhost:8000
