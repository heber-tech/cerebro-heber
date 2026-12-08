# Conectores de Contesta: cómo se engancha a cualquier sistema

23 sep 2026. Pedido de Jorge: *"hay que hacer que Contesta se pueda conectar a cualquier sistema y leer inventarios"*, y que Aria (la asistente del equipo) meta pedidos, haga guías o confirme "según el sistema que usen".

## La idea en una línea

**Aria y el bot no hablan con Shopify, ni con Odoo, ni con Skydropx. Hablan con 8 acciones fijas. Cada cliente tiene conectores que traducen esas acciones a su sistema.** Con un cliente nuevo no se reescribe Aria: solo se conecta lo que ese cliente usa.

```
Cliente / dueño  ->  Bot o Aria  ->  8 acciones  ->  Conector del cliente  ->  Su sistema
"¿hay talla 26?"     entiende        buscar_productos   Shopify / Woo / Sheets    su tienda
"hazle la guía"      elige acción    generar_guia       Skydropx / Envia / FedEx  su paquetería
```

## Las 8 acciones (el contrato)

Son las mismas que ya corren en la demo (`prueba/lib/aria.js`) y casi las mismas que usa la Aria de DAJO (`dajo-bot/bandeja/src/lib/asistente.ts`).

| Acción | Qué recibe | Qué regresa | Tipo de sistema que la resuelve |
|---|---|---|---|
| `buscar_productos` | texto | productos con precio y existencias por variante | tienda o inventario |
| `crear_pedido` | cliente, productos, CP | número de pedido, total | tienda (o ERP) |
| `consultar_pedidos` | número, cliente o estado | pedidos | tienda (o ERP) |
| `cotizar_envio` | pedido | opciones con costo y tiempo | paquetería |
| `generar_guia` | pedido, paquetería | número de guía, PDF | paquetería |
| `confirmar_pedido` | pedido | mensaje enviado | canal (WhatsApp) + tienda |
| `reporte_ventas` | días, agrupar | serie para gráfica | tienda (o ERP) |
| `inventario_bajo` | umbral | variantes por acabarse | tienda o inventario |

Un conector implementa **las acciones que su sistema sabe hacer** y declara cuáles. Si un cliente vende en Shopify pero su inventario vive en una hoja de Google, `buscar_productos` va a la hoja y `crear_pedido` va a Shopify. Eso se configura por cliente, no se programa por cliente.

Forma del conector (propuesta, para cuando se construya):

```js
export default {
  sistema: 'woocommerce',
  acciones: ['buscar_productos', 'crear_pedido', 'consultar_pedidos', 'reporte_ventas', 'inventario_bajo'],
  async buscar_productos(credenciales, { consulta }) { /* GET /wp-json/wc/v3/products?search= */ },
  async crear_pedido(credenciales, entrada) { /* POST /wp-json/wc/v3/orders */ },
  // ...
};
```

Reglas que ya aprendimos con DAJO y valen para todos:
1. **Existencias y precio siempre en vivo**, nunca copiados en el prompt (el bot de DAJO cotizaba de más cuando Shopify le daba el precio de EE.UU.).
2. **Toda acción que mueve dinero o manda algo afuera** (guía, mensaje, cobro) queda en bitácora y tiene tope (la Aria de DAJO pide permiso arriba de $200 de guía).
3. **Credenciales por cliente, cifradas**, nunca en el código ni en el chat.

## Estado real de cada sistema (23 sep 2026)

Leyenda honesta, la misma que ve el prospecto en la pestaña Conexiones de la demo:
- **Probado en producción**: ya corre en una tienda real (la nuestra).
- **Se conecta por API**: el sistema tiene API pública; el conector está por construir.
- **A la medida**: sin API pública sencilla; se conecta por archivo, base de datos o el SDK del fabricante.

| Grupo | Sistema | Estado | Nota |
|---|---|---|---|
| Tienda | Shopify | Probado en producción | Catálogo, inventario, pedidos, links de pago |
| Tienda | WooCommerce | Se conecta por API | REST con llave de consumidor |
| Tienda | Tiendanube | Se conecta por API | App con permisos del dueño |
| Tienda | Mercado Libre | Se conecta por API | Publicaciones, preguntas, órdenes |
| Tienda | Wix | Se conecta por API | Wix Stores |
| Tienda | Amazon | Se conecta por API | SP-API, alta más lenta (aprobación de Amazon) |
| Inventario | Google Sheets | **Lectura lista (23 sep)** | `prueba/lib/conectores/sheets.js`: lee la hoja compartida como "cualquiera con el enlace" (o publicada), reconoce columnas por nombre (Producto/Artículo, Talla/Presentación, Precio de venta, Existencias/Stock, SKU, Categoría), ignora Costo, encabezado en cualquiera de las 10 primeras filas, precios $1,299.00 o 1.299,50. Escritura (descontar al vender) pendiente: cuenta de servicio de Google con la que el cliente comparte la hoja como Editor |
| Inventario | Excel | A la medida | Subir archivo; se lee y se actualiza |
| Inventario | Odoo | Se conecta por API | JSON-RPC |
| Inventario | Bind ERP | Se conecta por API | Verificar alcance de su API con el primer cliente |
| Inventario | Aspel SAE / CONTPAQi | A la medida | Viven en la computadora del cliente; se lee su base o un reporte exportado |
| Paquetería | Skydropx | Probado en producción | Cotiza y genera guías de varias paqueterías |
| Paquetería | Envia.com, FedEx, Estafeta, DHL, 99minutos | Se conecta por API | Directo con la cuenta del cliente |
| Pagos | Link de pago de Shopify | Probado en producción | Carrito armado |
| Pagos | Mercado Pago, Stripe, Conekta | Se conecta por API | Link y aviso de pago |
| Canales | WhatsApp, Instagram | Probado en producción | Coexistencia con la app |
| Canales | Messenger | Se conecta por API | |
| Equipo | Asana | Probado en producción | Tareas para el equipo |
| Agenda | Google Calendar | **Conector listo, sin probar en real (7 oct)** | `prueba/lib/conectores/google-calendar.js`: acciones `ver_huecos`, `apartar_cita`, `buscar_citas`, `mover_cita`, `cancelar_cita` con cuenta de servicio. Guía: `AGENDA_GOOGLE_CALENDAR.md` |

**Nada de "Se conecta por API" está construido todavía.** Google Sheets ya lee (sin escritura). No se promete fecha hasta medir el primero.

## Orden sugerido para construir

Por cuántos prospectos lo usan y qué tan rápido se hace:
1. **Google Sheets** (inventario): la mayoría de las pymes sin Shopify lleva existencias en una hoja. Destraba a "los que no tienen sistema".
2. **WooCommerce**: el segundo e-commerce más común en México después de Shopify.
3. **Mercado Libre**: muchos catálogos difíciles venden ahí también; preguntas y órdenes.
4. **Envia.com**: segunda opción de guías para quien no usa Skydropx.
5. **Tiendanube**.

Los demás, cuando un cliente que paga lo pida.

## Qué es "arIA" para cada cliente

**arIA** es el nombre de la asistente de Contesta (decisión de Jorge, 23 sep). **Cada cliente le puede poner su nombre** (el campo `asistente` de `/api/aria` ya lo recibe). Lo que cambia por cliente: nombre, tono, qué acciones tiene prendidas según sus conectores, y los topes (hasta cuánto puede gastar en una guía sin preguntar).

## Dónde vive la demo

- `prueba/public/demo.html`: la plataforma de demo (Panel, Bandeja, Pedidos, Envíos, Aria, Conexiones). Negocios inventados (Lumo tenis, Brisa ropa, Casa Nido muebles) o el catálogo real del prospecto (Shopify, `/api/catalogo`).
- `prueba/api/aria.js` + `prueba/lib/aria.js`: Aria de verdad (Claude, herramientas) sobre una tienda de mentira que vive en el navegador. Nada sale.
- Google Sheets: `prueba/api/hoja.js` + plantilla `prueba/public/plantilla-inventario.csv`; en la demo, tercera opción de la pantalla de inicio o `?hoja=<liga>`.
- Entradas: `/demo.html`, `?url=botanasblofis.com`, `/demo.html?negocio=lumo|brisa|nido`, `/demo.html?tienda=mitienda.com`, y el botón "Ver cómo se vería mi plataforma" al final de la prueba gratis.
