# Brief del director: rediseño de las landings de Contesta y Engrana

Fecha: 6 sep 2026. Origen: veredicto de Jorge en sesión.

## Lo que dijo Jorge (literal)

"Las dos landings, tanto de Contesta como de Engrana, tienen MUCHO texto. Quiero algo muy PROFESIONAL, muy creativo, muy para que el cliente lo vea y vea que tenemos una página muy chingona, tanto que él quiera eso para él. Y que se súper identifique, que tenga más movimiento, más gráficas, más imágenes."

## Diagnóstico (medido 6 sep 2026)

| Landing | Palabras | Imágenes | SVG | Video | Animaciones |
|---|---|---|---|---|---|
| Contesta (`bot-saas\landing-contesta.html`) | 2,881 | 0 | 0 | 0 | 1 keyframe |
| Engrana (`bot-saas\sistemas\landing-sistemas.html`) | 1,950 | 0 | 6 | 0 | 8 keyframes |

Son documentos de venta, no páginas de producto. Un cliente de e-commerce que llega desde un anuncio decide en 5 segundos si "esta gente sabe hacer cosas chingonas". Hoy lee un ensayo.

## La regla nueva

**La landing ES la demo.** Si vendemos bots y sistemas, la página tiene que demostrar que sabemos hacer software que se ve y se siente premium. Cada sección tiene que enseñar, no explicar.

## Metas duras para el rediseño

1. **Máximo 700 palabras por landing** (hoy 2,881 y 1,950). Todo lo demás vive en el FAQ colapsado o se borra. El copy actual ya tiene la estrategia correcta (dinero y ventas cerradas, catálogos difíciles, "el código es tuyo"); se conserva la idea, se recorta el texto a titulares y una línea.
2. **Una pieza visual por sección, sin excepción.** Nada de sección con solo texto.
3. **El hero se mueve en el primer segundo.** Contesta: un teléfono con una conversación de WhatsApp escribiéndose sola (cliente pregunta por un anillo talla 7 en oro 14k con grabado, el bot contesta con producto, precio, foto y link de pago). Engrana: un tablero de empresa que se va llenando solo (pedidos entrando, estatus cambiando, un aviso automático saliendo).
4. **Sección "esto podría ser tuyo".** Un campo donde el visitante escribe el nombre de su tienda y la demo cambia a su nombre (y si pega su dominio Shopify, la prueba gratis de `bot-saas\prueba\` ya sabe leer `/products.json`: úsala). Es el "que se súper identifique" de Jorge.
5. **Números grandes animados** (contador al hacer scroll): mensajes contestados, segundos de respuesta, ventas cerradas de madrugada. Solo números reales o claramente marcados como ejemplo; nunca inventar clientes.
6. **Gráficas reales, no decorativas:** antes/después de tiempo de respuesta, ventas por hora del día con la franja de "nadie contestaba" resaltada, embudo de mensajes a ventas.
7. **Imágenes:** capturas reales de la prueba gratis y del sistema (mockups de teléfono y laptop con CSS, no fotos de stock de gente sonriendo). Si hace falta una imagen generada, que sea del producto (pantallas), nunca personas IA.
8. **Movimiento con criterio:** revelado al scroll, parallax suave, hover con profundidad, transiciones de 200-400 ms. Nada que se mueva sin razón. 60 fps en un celular de gama media; probar a 390 px.
9. **Nivel de referencia:** Linear, Stripe, Vercel, Attio, Framer. Fondo claro o oscuro, pero con un solo acento saturado, tipografía grande y mucho aire. Que parezca producto de Silicon Valley hecho en Guadalajara.
10. **Un CTA repetido**, el mismo: wa.me/[teléfono omitido](**el número de Contesta, [teléfono omitido]**; CORREGIDO el 7 sep 2026, antes decía el de DAJO y Jorge dijo el 1 sep que Contesta no usa el número de DAJO para nada). En la landing el CTA principal lleva a la prueba, https://contesta-prueba.vercel.app; WhatsApp es el secundario. Barra fija se conserva, y solo una por pantalla.

## Lo que NO cambia

Posicionamiento de Contesta (e-commerce mexicano con catálogos difíciles, DAJO solo como prueba), la promesa de Engrana (el código es del cliente, corre en sus cuentas, documentado), nombre "Contesta" y precio sin cifra hasta que Jorge decida, español mexicano directo, sin guiones largos, sin "joya".

## Cómo se ejecuta

- Dueño: loop `iteracion-landing-contesta` (lunes, miércoles y sábados 8 pm), que también cubre Engrana. Una landing por corrida, Contesta primero.
- Cada corrida: reducir palabras, meter la pieza visual de 2-3 secciones, verificar en Chrome headless (1200 y 390 px, claro y oscuro), republicar al mismo artifact, y escribir la entrega en `director\entregas\`.
- El director califica cada corrida contra las 10 metas de arriba. Si en 3 corridas no se llega a 700 palabras y una visual por sección, se propone a Jorge rehacerla desde cero en una sesión dedicada.
- Jorge la puede acelerar en cualquier momento pidiendo en su conversación "rediseña Contesta ya" y se hace completa en una sola sesión.

## Pendiente de Jorge

Referencias: 2 o 3 páginas que a él le parezcan "chingonas" (de cualquier industria). Con eso se calibra el nivel visual exacto.

## Adenda 7 sep 2026 (Jorge la revisó en el celular)

- "Sigue pensándose para computadora y no para celular." Regla: se diseña y se verifica a 390 px primero.
- La conversación de WhatsApp animada tiene que verse completa sin scroll en el celular y dispararse al entrar a pantalla; si el usuario baja antes, se completa de golpe.
- La tabla comparativa se vuelve tarjetas apiladas en celular; nada de scroll lateral.
- Todo CTA de "probar / armar mi bot" lleva directo a https://contesta-prueba.vercel.app.
- Repitió: mucho texto.

## Referencias de Jorge (7 sep 2026)

Le gustan mucho **Pandora** y **Apple**. Para Contesta y Engrana, la de Apple manda: una idea por pantalla, titular grande, producto (la conversación / el tablero) como protagonista, scroll que cuenta la historia, nada de texto corrido. Ver `criterio-jorge` sección Referencias visuales.

Ampliación (7 sep, 7:20 pm): también la **app de Nike** (compra en celular sin fricción) y branding con identidad: **Ciele, Alfer, Bachoco, Puromerca**. Meta de Jorge: "que la gente se identifique solo por el branding". Para Contesta y Engrana: elegir 3 elementos fijos (tipografía, acento de color, forma de mostrar el producto) y repetirlos igual en landing, prueba gratis, deck y correos.
