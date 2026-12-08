# Estrategia · Contesta (bots para e-commerce)

Actualizado: **8 sep 2026** · Loop: `iteracion-landing-contesta` (L-V 16:00) · Artifacts 💬 https://claude.ai/code/artifact/bc1d8277-a1a5-4136-a790-019d545bf444 y 📈

## Objetivo medible
Cerrar el **primer cliente que paga** antes del 31 de octubre. Techo estructural conocido: **10 clientes** con la operación actual. Es, junto con Engrana, el frente que Jorge quiere que sustituya su sueldo de consultor.

## Dónde estamos (7 sep 2026)
- **Landing rehecha completa el 7 sep** contra los 6 reclamos de Jorge, verificada a 390 px: de **2,881 a 671 palabras a la vista** (1,008 en todo el HTML, contadas por el director), 8 secciones cada una con su visual, tabla comparativa convertida en 3 tarjetas apiladas (ya no hay scroll lateral), conversación del bot que **cabe entera en una pantalla de 390x844** y arranca al entrar en pantalla, **7 enlaces que llevan a la prueba de verdad**, y la página bajó de ~11,800 a ~7,400 px de alto en celular.
- **Dos paletas listas**, se cambian con un atributo del `<body>`: A Noche (fondo tinta, acento violeta `#7C5CFF`, es la que está puesta) y B Papel (fondo blanco, acento `#5B34F5`). La naranja + crema que Jorge rechazó ("están feos") ya no existe.
- **Prueba gratis viva** en https://contesta-prueba.vercel.app desde el 1 sep. Falta ponerle **límite de gasto mensual en console.anthropic.com** antes de mandarle pauta: cada conversación cuesta $3 a $6.
- Precio: opción A aplicada como **provisional** (decisión de Jorge 7 sep: 8B, no mover el pin todavía). El nombre "Contesta" sigue sin cerrarse.
- **El artifact está compartido con el pin en una versión vieja**: quien ya tenga el link sigue viendo la naranja. Pendiente desde el 6 sep y solo lo mueve Jorge.
- Teléfono corregido: Contesta usa **[teléfono omitido]**, nunca el de DAJO (decisión de Jorge del 1 sep). El brief del director lo traía mal y se corrigió el 7 sep; el prompt del loop sigue con el número viejo.
- **Competencia:** Meta lanzó su Business Agent de IA **gratis** (jun 2026); excluye 7 giros. Ventana estimada 12-18 meses. respond.io publica precios, Vambe los esconde.
- El socio (Heber) no ha confirmado. Contesta sigue **sin gasto** hasta esa reunión.

## Hecho el 8 sep (corrida 9)

- **La sección del catálogo difícil ahora PRUEBA su promesa.** Decía "la IA cruza los datos y contesta en un mensaje" y nunca lo enseñaba: eran cuatro chips de texto. Ahora el visitante toca una de tres preguntas revueltas reales y ve la respuesta escribirse en una caja de WhatsApp, con los cuatro datos que tuvo que cruzar encendiéndose uno por uno. Las tres respuestas terminan pidiendo la venta.
- **Hallazgo grande: la prueba gratis vivía en otra marca.** `bot-saas/prueba/public/index.html` seguía en crema, naranja de barro y Anton, o sea la paleta y la tipografía que Jorge rechazó el 7 sep. El prospecto daba clic en "Probar gratis" y caía en lo que parece otra empresa. Corregido en local, **sin desplegar** (decisión 8).
- **Los 3 elementos fijos de la marca, escritos** en `bot-saas/MARCA_CONTESTA.md`: Schibsted 800 + Plex Mono, un solo acento violeta sobre blanco (el verde nunca como marca), y toda demo es un chat de WhatsApp real que cierra pidiendo la venta. Engrana ya los heredó.
- **700 palabras a la vista**, exactamente el tope de Jorge. Desborde horizontal a 390 px: de 39 px a **0** (el `.aura` medía 120vw; las corridas anteriores lo daban por bueno porque medían `body.scrollWidth`, que viene recortado).
- **Competencia:** respond.io estrenó "Start interactive tour, no sign-up needed". Es justo el terreno donde estábamos solos. La diferencia real y defendible: su recorrido es de **su** producto, el nuestro corre sobre **el catálogo del prospecto**. Vambe sigue sin publicar una sola cifra de precio ni un caso.

## La jugada de esta semana
**Que el botón "Probar gratis" deje de romper la marca (decisión 8) y que se mueva el pin del artifact.** La paleta ya la escogió Jorge (Papel) y la landing ya está en 700 palabras con la demo funcionando: lo único que hoy contradice todo eso es que la prueba gratis en vivo sigue en crema y naranja. Es un `vercel --prod --yes` de dos minutos, reversible, y solo necesita su OK.

## Las siguientes 3 jugadas
1. **Rediseño de Engrana** con la paleta elegida, mismo tratamiento: una cosa por pantalla, visual por sección, CTA que hace lo que promete.
2. **Tope de gasto en la API antes de mandar tráfico** a la prueba gratis. Sin eso, la primera campaña puede costar más que un cliente.
3. **Un piloto real**, aunque sea a precio de costo, para tener caso y aprender la operación. Las primeras ventas de Engrana probablemente salgan de los contactos de Heber.

## Riesgos
- El bot gratis de Meta es reloj corriendo: cada semana sin lanzar es ventana que se cierra.
- La prueba gratis sin tope de gasto es riesgo de dinero real y es lo único que ya está expuesto al público.
- Techo de 10 clientes con la operación actual: si funciona, hay que rediseñarla antes de llegar ahí.
- Iterar el diseño no sustituye la conversación con el socio. La landing ya no es el cuello de botella.

## Lo que Jorge debe decidir
- Paleta A (Noche) o B (Papel) — decisión 19.
- Mover el pin del artifact para que el link compartido muestre la versión nueva.
- Nombre definitivo y si el precio pasa de provisional a público (sigue abierto desde el 1 sep).

---

## Corte 9 sep 2026 · la puerta de la prueba ya no pide dos veces lo mismo

**El diagnostico que ordena la corrida:** la seccion "Pruebalo" pedia el **nombre** del negocio, solo lo repetia en una burbuja, y el boton dejaba al prospecto en una pantalla vacia **que le volvia a pedir su pagina**. La landing preguntaba una cosa y el producto otra, justo en el clic que decide, y esa seccion carga el CTA principal de toda la pagina.

Ahora el campo pide `minegocio.com`, el eco saca el nombre del dominio (escribes `bervela.com` y la burbuja dice "Soy el bot de Bervela"), la direccion viaja en la liga y el analisis arranca solo. Y se abrieron **tres puertas en vez de una**: "No tengo pagina" y "Vendo por Instagram" existian en el producto desde el 6 de septiembre y solo vivian escondidas en una pregunta del FAQ.

**Bloqueo, 3 dias:** el **alfiler de compartir** esta congelado desde el 6 de septiembre. Quien tenga la liga no ha visto ni el rediseno del 7, ni la prueba viva del 8, ni lo de hoy. Es un clic de Jorge y va junto con Engrana.

**Competencia, verificada hoy:** respond.io no movio nada (recorrido interactivo sin registro, Toyota, McDonald's, British Airways, G2 4.8, Serie B de $62.5M). **Vambe sigue sin publicar una sola cifra de precio, ni un caso con numeros, ni prueba sin registro: van nueve dias verificandolo.**

**La jugada de esta semana:** contra un recorrido interactivo con logos globales no se gana con copy. Se gana porque **el nuestro corre sobre el negocio del prospecto y el suyo sobre su propio producto**. Esa ventaja se defiende quitando friccion en la puerta, que es lo que se hizo hoy. Lo que falta para que el boton sirva de verdad son 12 lineas desplegadas (decision de un renglon).

**Lo que sigue esperando a Jorge, y no es trabajo parado sino decisiones:** el nombre definitivo, los precios de la opcion A, y la reunion con Heber antes de gastar un peso.


---

## Corte 10 sep 2026 · pulir no vende; lo que falta está fuera de la página

- Landing: **885 → 747 palabras a la vista** sin quitar secciones (482 de prosa), salto de 64 px corregido, el botón principal salía en Arial. Carga en 3G: 3,493 ms.
- **Los 2 despliegues siguen sin correr** (verificado en producción): la prueba viva no trae el lector de parámetros y `bot-saas/sitio/` nunca se subió.
- **Alfiler congelado, 4 días.** Permiso de WhatsApp con Meta sin verificar desde el 4 sep.
- Competencia: respond.io sin cambios; Vambe, décimo día sin una cifra de precio.

**La jugada de esta semana:** vender la fase 1 por la red de Jorge con una hoja en PDF (la hace el loop el viernes) y la prueba viva, sin esperar el alfiler.

**Jorge decide:** 54 (y dentro, la escena de las 11:47 pm que sale tres veces). **Solo él:** dos comandos, el permiso con Meta, la fecha con Heber.
