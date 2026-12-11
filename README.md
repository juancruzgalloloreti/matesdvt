# Lista de precios

Página estática: no necesita servidor ni instalar nada. Abrí `index.html` para verla.

## Descuentos
La columna `descuentos` del Google Sheet acepta un porcentaje por producto (por ejemplo, `15` o `15%`). Vacía o `0` significa sin descuento. La página muestra el precio rebajado y el precio original, y usa el precio rebajado en el carrito y el mensaje de WhatsApp.

## Cambiar precios o productos
Editá `js/products.js` (cada producto es una línea). Para una foto nueva, ponela en `img/productos/` (mejor en WebP o JPG, de unos 800 px de lado) y escribí su ruta en `img`.
También ahí podés cambiar el WhatsApp, el Instagram y la fecha de actualización.

## Subirla a internet (gratis)
- **Netlify Drop**: entrá a app.netlify.com/drop y arrastrá la carpeta completa.
- **Cloudflare Pages** o **GitHub Pages**: subí la carpeta tal cual; `index.html` tiene que quedar en la raíz.

## Estructura
- `index.html` estructura · `css/styles.css` diseño · `js/app.js` funcionamiento · `js/products.js` datos
- `fonts/` tipografías incluidas · `img/productos/` fotos · `img/logo.webp` logo · `favicon.png` ícono de la pestaña

## Decoración navideña
Las columnas Navidad y FinNavidad controlan el tema temporal desde Sheets. La primera fila de producto debe tener SI o NO en Navidad y una fecha ISO exclusiva en FinNavidad (por ejemplo, 2027-01-01); desde ese día la decoración se apaga sola. El botón del encabezado permite a cada visitante ocultarla o volver a mostrarla en su propio dispositivo. Para el año siguiente, actualizá la fecha límite en la hoja.
