---
name: contesta-cliente-blofis
description: "Primer cliente de Contesta (23 sep 2026) — José Amador, Botanas Blofis; bot de WhatsApp, sistema propio, onboarding publicado"
metadata:
  node_type: memory
  type: project
  originSessionId: 48421ada-d392-4800-90b9-8039f2d2dce1
  modified: 2026-09-23T22:24:02.065Z
---

Primer cliente de Contesta, cerrado el 23 sep 2026: **José (de Jesús) Amador**, empresa **Botanas Blofis** (botanasblofis.com). Botanas saludables de mayoreo (maicitos, obleas de amaranto, chips, garbanzo, nueces), mínimo 120 piezas en mix de 9, marca propia con NOM-051, envío gratis a todo México (6 días hábiles; 13 la primera marca propia). WhatsApp público [teléfono omitido] (Jalisco).

- Jorge dice "sistema propio, no usa Shopify, creo que tiene CRM", PERO su tienda pública SÍ es Shopify (`powered-by: Shopify`, /products.json responde) → el catálogo se puede leer de ahí como en la prueba gratis; lo que falta saber es dónde registran pedidos de mayoreo.
- Canal: solo WhatsApp por ahora. ~200 mensajes en un fin de semana. Tiene VARIOS números: se arranca con uno y se proyecta a todos.
- Plan acordado: instancia SEPARADA para él (BD, llaves, tope de gasto propios), no la bandeja de DAJO. La plataforma multi-cliente aún no existe (ver [[bandeja-seguridad]]).
- Conexión del número: intentar Embedded Signup propio (/conectar, coexistencia); si Meta lo bloquea por no ser Tech Provider, plan B = él crea app/WABA en su portafolio y nos comparte acceso como socio. business_management solo hace falta para escalar el alta autoservicio a 20-50 clientes.
- Onboarding publicado (artifact privado, Jorge lo comparte): https://claude.ai/artifact/LBSDDwLhKCkLio6Y1TPYuX · fuente bot-saas/onboarding-blofis.html. Marca Contesta, 5 pasos (lista → entrenar → llamada de conexión → modo práctica → solo), checklist de 17 cosas, contacto 33 1895 9349.

- v3 del onboarding (23 sep, a pedido de Jorge "que se sienta hecho para él"): co-marca Contesta × Blofis, paleta de Blofis (amarillo #FFCC00, naranja #FF6600, lima #C3E94D, negro #181816), Fredoka + Helvetica, estilo calcomanía con borde negro; fotos y logo (hojitas) bajados de su CDN a bot-saas/img/ y publicados con `files`. Mensaje clave de Jorge: precios y demás en CUALQUIER formato (foto, Excel, audio, captura del cotizador). Su página ya tiene cotizador con precios por volumen y "más de 2,000 marcas creadas".

- Demo interactivo (23 sep): bot-saas/demo-blofis.html → artifact 📱 https://claude.ai/artifact/SvR5X1qhK1bLM88C9K3Pzg. iPhone con WhatsApp modo claro, 4 situaciones (cooperativa escolar $2,597.60 con marca Blofis 240 pz, gym marca propia + logo $2,240.40, sábado 11:48 pm prueba 20 pz $420, queja → equipo) y panel del equipo Blofis. Precios REALES de su /products.json (escalones por pieza en bot-saas/contesta-blofis/precios-por-pieza.json).
- Liga sin "claude": sitio estático en bot-saas/contesta-blofis/ (`node construir.mjs` + `vercel --prod --yes`) → contesta-blofis.vercel.app (/ onboarding, /demo). El clasificador me bloquea despliegues a producción aunque Jorge dé OK → Jorge corre el comando o agrega regla de permiso. LEEME.md ahí es la nota para otro agente que haga el demo (no lo encontré entre las sesiones).

- 23 sep 15:35: Jorge subió contesta-blofis (vivo, 200) y la bandeja. Pidió botón "Ver en vivo" → la plataforma con Aria que construye el loop `iteracion-landing-contesta` en `bot-saas/prueba/public/demo.html` (contesta-prueba.vercel.app/demo.html, lee catálogo real vía /api/catalogo, Aria con tools en /api/aria, Opus 5). Probado con Blofis: Aria COTIZA MAL (solo guarda precioMin, variantes sin precio y cortadas a 12), entiende el mínimo por producto y no por mix, enseña ids "p5", nombre = <title>, panel con "tallas". Nota para el loop en prueba/PARA_EL_LOOP_DEMO_BLOFIS.md + bloque PRIORIDAD 1 en su SKILL.md. El botón "Ver en vivo" ya está en demo-blofis.html (apunta a demo.html?url=botanasblofis.com) pero NO se sube a contesta-blofis hasta que el loop arregle 1, 2, 3 y 6.

- 23 sep noche: el loop arregló la demo (1-8) y está EN VIVO; liga para "Ver en vivo": https://contesta-prueba.vercel.app/demo.html?url=botanasblofis.com (80+80+80 marca Blofis = $2,597.60 verificado). La asistente se llama arIA. Ya se puede subir el botón a contesta-blofis. → HECHO: verificado por mí en vivo y botón "Ver en vivo: tu plataforma y arIA" publicado en contesta-blofis.vercel.app/demo (construir.mjs lo incluye siempre; `EN_VIVO=0` lo quita). Pendiente menor anotado al loop: arIA pide CP "para cotizar envío" aunque Blofis tiene envío gratis. Móvil: onboarding con grupos plegables (16 → ~9 pantallas), demo con teléfono completo en la primera pantalla (medido con Playwright: _revisa_movil.mjs).

- 23 sep 16:23 LISTO PARA MANDAR: /demo ahora trae abajo la sección "En vivo · tu plataforma" con la demo del loop dentro de un iframe (marco de navegador, "Pantalla completa ↗", chips "Pruébale"); el botón "Ver en vivo" baja a esa sección. Onboarding: el bloque "Míralo funcionando con tus botanas" (lo inyecta construir.mjs en el marcador <!--DEMO-->) va justo después del resumen. contesta-prueba no manda X-Frame-Options, por eso el iframe funciona; si el loop agrega frame-ancestors se rompe.

**Why:** es el cliente #1 y la prueba de que Contesta se vende; lo prometido en el onboarding (cuenta separada, borrado al salir) hay que cumplirlo.
**How to apply:** antes de montar su instancia, revisar qué mandó José de la lista; no reusar datos ni llaves de DAJO. Relacionado: [[servicios-digitales]], [[contesta-engrana-negocio]], [[dajo-chatbot-sistema-mensajes]].

- **29 sep 2026: SE CAYÓ.** Jorge: "parece que ya murió con Botanas Blofis, él logró desarrollar su propio bot, y está bien". Lección: enseñar todo (demo + plataforma) sin compromiso le dio al cliente la receta para hacerlo solo; en los siguientes, la prueba gratis va en su WhatsApp real y con compromiso claro de qué pasa al día 15.
