---
name: feedback-contesta-no-saturar
description: "Onboardings y demos de Contesta para clientes: poco y fácil (\"mándame esto y se arma\"); lo demás se revela después"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 48421ada-d392-4800-90b9-8039f2d2dce1
  modified: 2026-09-24T01:41:43.646Z
---

Jorge y su socio (audios del 23 sep 2026, revisando el onboarding y demo de Blofis): "se siente saturado de info", "se repite lo de la lista", "el cliente cree que solo necesita un bot que conteste WhatsApp; no entiende de dónde va a venir todo", "entre más difícil ve las cosas, menos quiere hacerlo". Jorge: él mismo descubrió todo poco a poco ("primero solo quería un güey que contestara… y luego guías…") → a los clientes hay que irles diciendo después "¿ya viste que también podría hacer esto?".

**Why:** la complejidad percibida mata la conversión del cliente nuevo; el valor extra (arIA, guías, conectores, panel) se vende mejor como descubrimiento posterior.
**How to apply:** en todo material para un cliente nuevo de Contesta: pedir máximo 3 cosas (chats exportados, confirmar precios, llamada de conexión), tomar lo demás de su página, no repetir instrucciones, nada de listas de 17 puntos ni temas técnicos (verificación Meta, otros números, CRM) de entrada; demo = su WhatsApp y lo que le llega a su equipo. La plataforma completa (arIA, pedidos, envíos) se guarda para seguimiento/upsell (en contesta-blofis se prende con `EN_VIVO=1`). Relacionado: [[contesta-cliente-blofis]], [[servicios-digitales]].

**5 oct 2026 (Maké), páginas de prospectos:** «la gente quiere que le resuelvan sus problemas, no tener que lidiar con más toma de decisiones»; la página de propuesta se sentía rara y no invitaba al bot. Además: «no poner cosas que vimos muy explícitas, decir que notamos el problema». **How to apply:** la página de cada prospecto abre con su bot REAL contestando desde el primer segundo (chat en vivo vía prueba.holacierra.com/api/chat con su material; CORS permite *.holacierra.com), con 3 preguntas sugeridas y el espacio para escribir visible en la primera pantalla; debajo, poco texto («Notamos que…», «Ustedes no configuran nada») y UNA sola acción (botón a WhatsApp de Jorge). Nada de citar sus historias, comentarios de clientas, bloqueos ni números de lo que vimos. Patrón en bot-saas/contesta-make (probar-make.html + conocimiento/material-bot.md inyectado en construir.mjs).
