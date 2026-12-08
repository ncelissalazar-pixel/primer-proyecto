[README.md](https://github.com/user-attachments/files/36065426/README.md)
# 🍕 MI TIENDA DIGITAL · ORSO Pizzería

Catálogo digital interactivo para una pizzería ficticia de Huánuco, Perú. Permite ver productos y promociones, buscar, filtrar por categoría, armar un pedido en el carrito y preparar una consulta por WhatsApp.

> **Proyecto de demostración.** Los productos, precios, descripciones y el número de WhatsApp son ficticios y se usan solo con fines ilustrativos. ORSO Pizzería es una marca de ejemplo.

**Demo en vivo:** https://ncelissalazar-pixel.github.io/primer-proyecto/

## Funcionalidades

- **Página principal** con logotipo ilustrado (oso chef), lema y portada.
- **Catálogo de 17 productos** en cuatro categorías: Productos, Combos, Promociones y Sabores Huanuqueños.
- **Cada producto** muestra ilustración, nombre, descripción, categoría, precio en soles (S/) y botones para agregar o consultar.
- **Buscador** por nombre, descripción o categoría, sin distinguir tildes ni mayúsculas, combinable con los filtros.
- **Promociones** con precio anterior tachado, precio promocional y porcentaje de descuento.
- **Carrito de compras:** agregar, eliminar, cambiar cantidades, subtotales por línea, total y vaciar carrito.
- **Consulta por WhatsApp:** prepara el mensaje (de un producto, del carrito o una consulta general) con vista previa y número configurable. No envía nada por sí sola: el cliente decide si abre WhatsApp.
- **Diseño adaptable** a computadoras y teléfonos, con modo claro y oscuro según el dispositivo.

## Tecnologías

- HTML, CSS y JavaScript sin dependencias ni proceso de compilación.
- Ilustraciones de productos y logotipo en SVG generado por código.
- Tipografías Fraunces y Nunito (Google Fonts).

Todo está en un único archivo: `index.html`.

## Cómo ejecutarlo

1. Descarga o clona el repositorio.
2. Abre `index.html` en tu navegador.

No necesita servidor ni instalación.

## Cómo personalizarlo

Todo se edita en `index.html`:

| Qué cambiar | Dónde |
|---|---|
| Productos, precios y categorías | Arreglo `P` y lista `CATS`, en la sección `Datos de demostración` del script |
| Número de WhatsApp por defecto | Campo `<input id="num" ...>` (valor `51999000111`) |
| Colores | Variables CSS al inicio de `<style>` (`--red`, `--grn`, `--bg`, etc.) |
| Logotipo | Variable `bear` en el script |

Para agregar un producto, añade un objeto como este al arreglo `P`:

```js
{id:18, n:'Nombre', d:'Descripción.', p:35, c:'Productos', a:'pz:pep,que'}
```

Si es una oferta, agrega el precio anterior con `o:45`. El campo `a` define la ilustración: `pz:` pizza con ingredientes, `dr:` bebida, `ds` postre, `cb:` y `cf:` combos.

## Limitaciones

- Es una página estática: el carrito no se guarda al recargar y no hay pedidos reales ni pagos.
- No incluye modo administrador; los productos se editan en el código.
- Las imágenes son ilustraciones vectoriales, no fotografías.

## Próximas mejoras

- Panel de administración para gestionar productos y promociones.
- Fotografías reales de los productos.
- Guardado del carrito y seguimiento de pedidos.

## Licencia

Proyecto educativo y de demostración. Define aquí la licencia que prefieras (por ejemplo, MIT).
