# Los 3 elementos fijos de Cierra (antes Contesta)

Escrito el 8 sep 2026 por el loop `iteracion-landing-contesta`, por encargo del
director (punto 0r de la retro del 7 sep). Nace de lo que pidió Jorge: *"quiero
lo mejor en branding, que la gente se identifique solo por el branding"*
(referencias suyas: Ciele, Alfer, Bachoco, Puromerca; y para producto Apple,
Pandora y la app de Nike).

**Puesto al día el 2 oct 2026.** La marca se llama Cierra desde el 30 sep, el
acento pasó de violeta a rojo cochinilla y el WhatsApp de los ejemplos pasó a
modo claro (portada A, elegida por Jorge).

Estos tres se repiten IGUAL en holacierra.com, en la prueba gratis
(prueba.holacierra.com), en conectar, en las páginas de prospectos
(unda/alfer.holacierra.com), en Instagram (@holacierra) y en el deck. Si algo
no cabe en estas tres reglas, no es de Cierra.

## 1. Tipografía
- **Schibsted Grotesk 800**, `letter-spacing:-.03em`, para todo titular.
- **IBM Plex Mono 600**, mayúsculas, `letter-spacing:.16em`, para rótulos
  (eyebrows), horas y cifras chicas.
- Nada más. Sin Anton (rechazada el 7 sep), sin tercera tipografía.

## 2. Un solo acento
- Fondo **blanco `#FFFFFF`** en toda landing (Jorge 2 oct: "prefiero blanco de
  fondo en landing pages"; la crema ya no es fondo de página).
- Tinta `#1A1318`, gris `#6E6264`, líneas `#EAE4E4`.
- Acento **rojo cochinilla `#A3123A`** (hover `#7E0D2C`, suave `#F7E6EA`).
  En bandas oscuras el acento es `#FF6B8E`.
- Un acento y nada más: botones, rótulos, bordes activos y cifras destacadas.
- **El verde NUNCA es marca.** Solo vive dentro del teléfono, donde significa
  canal de WhatsApp.
- No hay `prefers-color-scheme`: la página tiene UN look a propósito, así lo
  que Jorge ve en su celular es exactamente lo que ve el prospecto.

## 3. La conversación es la prueba
- Toda demostración se enseña como **chat de WhatsApp de verdad, en modo
  claro**: fondo `#EFEAE2`, burbuja del cliente blanca a la izquierda, la del
  bot verde claro `#D9FDD3` a la derecha, texto `#111B21`, hora y palomitas
  `✓✓` azules.
- En la portada va dentro de un **marco de iPhone** (isla, hora y 5G) y la
  plática se ve **completa desde que carga**: nunca un teléfono vacío o negro
  esperando a que aparezcan los mensajes.
- Nunca capturas de pantalla reales de clientes ni ilustraciones de robot.
  Negocios y precios de ejemplo, inventados.
- Regla de contenido: **la respuesta del bot siempre termina pidiendo la
  venta** (un dato, una confirmación o los datos del cliente). Un ejemplo que
  no cierra no se publica.

## Dónde vive cada uno
- `bot-saas/landing-contesta.html` → holacierra.com (`sitio/construir.mjs`).
- `bot-saas/prueba/public/index.html` y `demo.html` → prueba.holacierra.com.
- `bot-saas/conectar/public/` → página de conexión de WhatsApp.
- `bot-saas/contesta-unda/` y `contesta-alfer/` → páginas de prospectos (cada
  una usa la marca del NEGOCIO, no la de Cierra, y va en fondo blanco).
- `videos/cierra-aria-motion/` → video de arIA bajo la portada (fondo blanco).
- `bot-saas/cierra/instagram/` → posts, historias y destacados de @holacierra.
