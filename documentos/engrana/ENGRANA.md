# Estrategia · Engrana (sistemas a la medida para empresas)

Actualizado: **8 sep 2026** · Loop: `iteracion-landing-engrana` (L-V 14:30, activo desde el 7 sep) · Artifact 🧩 https://claude.ai/code/artifact/fd0c3b2c-324a-445e-842f-392a7e259c24

## Objetivo medible
Todavía no hay meta de venta, y no debe haberla hasta la reunión con Heber. La meta de este mes es de producto, no de ingreso: **que la landing sea tan buena que un dueño de empresa la vea y quiera eso para él** (criterio de Jorge del 6 sep). Se mide con una sola pregunta: ¿Heber la enseñaría a un cliente suyo sin editarla?

## Dónde estamos (8 sep 2026)
- **La landing quedó rehecha hoy, corrida 1 del loop, y está publicada.** De 1,950 palabras sin una sola imagen a **564 palabras a la vista con 10 secciones, cada una con su pieza visual**. Cuatro piezas con movimiento: tablero del hero, calculadora de horas, armador de piezas y revelado al scroll.
- Verificada de verdad: **cero desborde horizontal a 390, 900 y 1200 px**, cero errores de consola, las 4 interacciones probadas una por una, los 8 enlaces revisados (6 a WhatsApp con mensaje precargado, 2 al ancla de la calculadora) y **cero uso del teléfono de DAJO**.
- **Es hermana de Contesta, no gemela:** copia los 3 elementos fijos de `bot-saas/MARCA_CONTESTA.md` (Schibsted Grotesk 800, IBM Plex Mono, paleta Papel) y cambia solo el acento a teal petróleo `#0A7A8C`. El tercer elemento fijo se adaptó: Contesta enseña un chat de WhatsApp, Engrana enseña **la pantalla del sistema**.
- Se conservó toda la estrategia de la versión vieja: "a la medida sin empezar de cero", la objeción "¿y si mañana desaparecen?" con sus tres compromisos, "lo que ya opera" sin logos inventados, el precio **sin cifra** y la honestidad sobre la IA.
- Plan de negocio conjunto con Contesta en el artifact 📈: proyección a 12 meses, techo de 10 clientes y cómo romperlo.
- Prioridad de Jorge: Contesta y Engrana son **3 de 4** por su tiempo (después de la consultoría y DAJO), pero son **los que quiere que le den el ingreso recurrente** que sustituya el sueldo de la consultoría.

## La jugada de esta semana
**Que la landing pase de "buena página" a "página que Heber pueda usar para vender".** Dos cosas concretas, las dos del loop, ninguna necesita dinero: (1) mover el pin del artifact compartido para que el link que circule enseñe la versión de hoy y no la de hace una semana; (2) resolver la única debilidad que el propio loop reportó: la demo no se personaliza con la empresa del visitante. El armador de piezas la sustituye, pero es lo más flojo de la página.

## Las siguientes 3 jugadas
1. **Los 3 sistemas tipo**, con nombre y alcance, en vez de vender "a la medida" abierto. Salen de lo que ya se construyó para DAJO: tablero que jala datos de varias fuentes, bot de WhatsApp que contesta con el catálogo real, y cotizador que aprendió el método del dueño. Eso ya existe y funciona: es portafolio, no promesa.
2. **Precio con piso**, calculado desde las horas reales que costó construir esas tres herramientas internas. Hoy la página no dice cifra, y está bien, pero Jorge necesita el número antes de la reunión con Heber.
3. **Un caso con nombre.** Hoy la página dice de frente "0 logos inventados", que es lo correcto, pero el primer permiso de un cliente real vale más que cualquier iteración de diseño.

## Riesgos
- **Que se le adelante a Contesta sin que Contesta haya validado el modelo.** Hoy Engrana tiene landing terminada y Contesta tiene landing más prueba gratis: el orden sigue siendo Contesta primero.
- **La reunión con Heber no tiene fecha.** Es el único bloqueo real del frente: sin socio no hay ventas, y las primeras probablemente salgan de sus contactos.
- El frente compite por las mismas tardes que DAJO en temporada alta.

## Lo que Jorge debe decidir
- **El acento teal** (decisión 21). Es confirmación de una letra: si no contesta, se queda el teal petróleo que ya está publicado.
- **Mover el pin del artifact** antes de enseñárselo a Heber.
- **Fecha para la reunión con Heber.** Es lo único que convierte este frente en negocio.
- Sigue en pie: **nada de gasto en Engrana ni en Contesta hasta esa reunión.**

---

## Corte 9 sep 2026 · "esto podria ser tuyo", y con eso se cierran las 10 metas del brief

**El selector de giro** (Manufactura, Logistica, Distribucion, Servicios) era la meta 4 y la unica que faltaba. Tocar un chip cambia **las tres demos de la pagina** al vocabulario de ese giro: el tablero del hero, los tres casos de la demo de IA y los ocho dolores del armador. Titulares, precio y FAQ no cambian, porque el argumento de venta no depende del giro y el vocabulario si.

**Por que un selector y no el campo de texto que pedia el brief:** en celular un input pide teclado y el 91% del trafico es celular. Y para Engrana el giro vende mas que el nombre, porque lo que hace dudar al prospecto no es "saben mi nombre" sino **"esto sirve para lo mio"**.

**Bug de celular medido y corregido, y la regla que sale de el:** el tablero del hero crecia 83 px mientras se llenaba, y ese salto caia **bajo el dedo** de quien tocara un chip antes de tiempo. Causa medida: se reservaban 244 px y el contenido final mide 327. **Se reserva el alto FINAL, no el inicial, en cualquier caja que se llene sola.** Aplica igual a Contesta, porque el CSS es hermano.

**Bloqueo, 1 dia:** alfiler de compartir congelado. Quien tenga la liga sigue viendo la landing del 8 de septiembre en la manana, sin la seccion de IA ni el selector. Si la idea es ensenarsela a Heber, hay que moverlo.

**Lo unico que le falta a la pagina para vender sola:** los cuatro giros son ejemplos armados, fieles a lo que la tecnologia hace hoy, y **no inventan clientes, logos ni resultados**. En cuanto alguien autorice aparecer, se sustituye uno por un caso real con su numero.

**Decision abierta, de un renglon:** cual giro sale por default. Hoy Manufactura. Si las primeras ventas salen de los contactos de Heber, el primero que abra la pagina va a ser de logistica.


---

## Corte 10 sep 2026 · la página está lista; falta que alguien la reciba

- Sin secciones nuevas (17). Carga a 390 px en 3G: **3,771 → 3,326 ms**. La película del hero no bloquea el scroll (medido con toque real, 60 fps). Hueco listo para la frase del primer cliente: una línea de código.
- **1,449 palabras a la vista** contra el tope de 700; unas 400 viven dentro de las demos. Decisión 54.
- **Alfiler congelado, 2 días:** la liga enseña la versión del 8 sep en la mañana. Heber sin fecha.

**La jugada de esta semana:** un PDF de una página para Heber (lo hace el loop el viernes) que Jorge le mande sin esperar el alfiler.

**Jorge decide:** 54. **Solo él:** la fecha con Heber.

---

## Corte 12 sep 2026 · lo que estaba detrás del botón ya existe, y la 54 se cerró

**Objetivo medible, sin cambio:** que Heber la enseñe a un cliente suyo sin editarla. Sigue sin medirse porque sigue sin haber fecha con Heber.

**Lo que cambió hoy.** La landing no se tocó, y estuvo bien: el loop leyó el artifact vivo, lo comparó con el archivo local, eran idénticos y **no republicó**. Lo que hizo en su lugar fue llenar el hueco real del frente: la página dice seis veces "pedir diagnóstico" y promete contestar el mismo día, y **detrás de esa promesa no había nada escrito**. Ahora hay una hoja del diagnóstico en PDF, en columna de celular y en carta, con las nueve preguntas en orden, la cuenta que califica a un prospecto (personas por horas por 22 días por costo de la hora), las banderas rojas y qué se promete y qué no. Sin la cifra de la etapa 1, a propósito, para que Jorge se la pueda reenviar a Heber tal cual.

**Estado medido de la landing:** 1,449 palabras a la vista, 17 secciones, cero desborde a 390, 900 y 1200 px, consola limpia, y **16,895 px de alto a 390 px, que son 21 pantallas de celular**.

**La decisión 54 ya no bloquea: la cerró el director.** El tope de 700 palabras cuenta prosa, y se suma un tope de **12 pantallas de celular**. El encargo al loop es la opción B que él mismo recomendó: de 21 a 12 sin quitar secciones, moviendo a las dudas colapsadas el texto de las tres demos y recortando el aire entre secciones, con antes y después y reversible en una línea. No espera letra de Jorge porque es su criterio del 7 de septiembre aplicado, no una decisión nueva.

**Riesgo nuevo, chico pero real:** el `nav` de Engrana y el de Contesta declaran `position:sticky` y no se pegan, porque el `overflow-x:hidden` de `html` y `body` los vuelve contenedores de scroll. Hoy eso da el resultado correcto, una sola barra por pantalla, **sostenido por accidente**. Se rompe el día que alguien toque ese CSS.

**Lo que no cambió y sigue siendo el único bloqueo del frente:** la fecha con Heber. El alfiler de compartir lleva cuatro días congelado, y por eso la salida de hoy fue PDF y no liga. Sin gasto en Engrana ni en Contesta hasta esa reunión.

---

## Corte del 12 sep 2026, 16:30 · la landing está viva y la IA se llama Ena

**Liga viva y pública: https://engrana-chi.vercel.app** (proyecto `engrana`, cuenta `montanorj1488-del`; fuente en `bot-saas/engrana/`, se resube con `vercel deploy --prod --yes`; costo cero, estático en el plan gratuito). Jorge lo ordenó de frente: *"Súbela ya a un link para poderla compartir, ya funcional porfa"*. **Ya tiene algo que mandarle a Heber**, que es lo que llevaba seis días pidiendo.

**Medida en su dominio, no en el archivo local:** HTTP 200 sin contraseña ni SSO, **549 ms** a 390 px, alto 10,440 px (12.4 pantallas), desborde 0 a 390 y 1200, consola limpia, las dos fuentes cargadas, 9 secciones, las **4 pestañas responden con toque real**, el menú abre en celular, las **7 ligas de WhatsApp** van al [teléfono omitido]y el teléfono de DAJO no aparece. Sale con `noindex, nofollow` a propósito: el día que Engrana tenga dominio propio, una vercel.app indexada le competiría. Lleva portada de WhatsApp (og:image 1200x630).

**De 20 pantallas a 12.3 y de 780 palabras de prosa a 626**, sin quitar lo que el brief pide. El método también se corrigió: las palabras se cuentan con `innerText` **sobre el documento vivo**, no sobre una copia desprendida, donde el texto escondido infla el número.

### La IA se llama Ena, y es decisión tomada

De Engra**na**. Nombre de herramienta, no de persona, a propósito: un nombre humano choca con "no sustituye a tu gente", que la página promete de frente. Puesta en los cuatro lugares el mismo día (landing, PDF de Heber, hoja del diagnóstico y las copias de descargas de Jorge). **Cualquier cosa nueva de Engrana la usa.**

### 🔴 Una sola fuente de verdad, decidido por el director

Hay **tres copias** de Engrana: el archivo local, el artifact 🧩 y el sitio vivo. **La fuente es `bot-saas/landing-engrana.html` en la laptop.** El artifact y el sitio son copias, y **un cambio se publica a los dos en el mismo movimiento o no se publica**; la nota del loop dice a cuál llegó. Republicar el artifact **no** actualiza el sitio. El día que las tres se separen, lo que ve un prospecto no es lo que Jorge revisó.

### Dos reglas de método que se quedan

1. **El alias de Vercel se conoce hasta después del primer deploy.** No dio `engrana.vercel.app` sino `engrana-chi.vercel.app`, así que el primer deploy salió con el canonical y el og:image apuntando a un dominio inexistente. **Las direcciones absolutas se arreglan en el segundo deploy**, no en el primero.
2. **Una autorización de Jorge para saltarse el prompt de un loop se anota con sus palabras y no queda como permiso general.** El loop sigue sin tocar Vercel salvo orden directa suya.

### Lo que bloquea pautarla

El **ID del pixel de Meta** (dato 15 de `DATOS_QUE_FALTAN.md`). Solo Jorge lo saca, son dos minutos, y sin él la liga solo sirve para mandarla a mano.
