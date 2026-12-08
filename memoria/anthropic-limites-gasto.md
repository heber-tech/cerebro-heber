---
name: anthropic-limites-gasto
description: "Límites de gasto en la Console de Anthropic que callan a los bots (DAJO, Bervela, Aria, Cierra); cómo se diagnostica y dónde se suben"
metadata:
  node_type: memory
  type: reference
  originSessionId: 4abd8279-aa81-41c6-a793-116e1486237d
  modified: 2026-12-02T00:23:51.819Z
---

Los bots de la bandeja (DAJO, Bervela, Aria, Cierra) usan la org «Jorge's Individual Org» en platform.claude.com, en Chrome de Jorge → Gasto → Límites de gasto.

- Espacios de trabajo: CONTESTA - DAJO, CONTESTA - Bervela, CONTESTA - PRUEBA GRATIS ($20 USD), PALLET.
- Un límite de espacio de trabajo no puede pasar el límite de la organización: primero se sube el de la org.
- **28 oct 2026:** el espacio de trabajo CONTESTA - DAJO llegó a su límite de $250 USD y el bot dejó de contestar de 1:14 pm a ~2:10 pm CDMX. Con permiso de Jorge lo subí: org de $300 a $400 USD y DAJO de $250 a $350 USD.
- Gasto de octubre: unos $10–14 USD al día. Al 28 oct, la org iba en $256 USD y DAJO en $250 USD.
- Cómo se ve la falla: las pláticas caen en «necesita_humano» con motivo «el bot no pudo generar respuesta (error técnico)». La API responde 400 «You have reached your specified workspace API usage limits».
- Es aparte del tope interno `negocios.tope_ia_usd_mes`, que es $300 USD para DAJO y solo cuenta el gasto del bot.

Relacionado: [[dajo-chatbot-sistema-mensajes]], [[creditos-loops]].

- **4 nov 2026:** con sesión abierta por Jorge y su orden de «topes a 500 USD», subí la organización de $400 a $500 USD y CONTESTA - PRUEBA GRATIS de $20 a $500 USD (recomendé $100 USD; no eligió). Gastado en nov al 4: org $34.64 USD, prueba $0.09 USD. Saldo $16.11 USD con recarga automática a $50 USD cuando baja de $5 USD (Visa 6532). La página dice que su plan Ultra incluye $200 USD al mes en créditos de API, con botón «Comenzar»: sin tocar, se lo avisé. Página directa: platform.claude.com/settings/spend-limits (el selector cambia de espacio de trabajo). Si Chrome da viewport 0x0, cerrar la pestaña y abrir ventana nueva.

- **4 nov 2026:** Jorge pidió aplicar los créditos del plan Ultra: vinculé «Jorge's Individual Org» y entraron $200 USD («cada mes mientras esté activo»; no se acumulan, se gastan antes que los comprados; no cubren Claude Code interactivo). Solo se puede vincular una organización. Reemplaza lo de «sin activar».


## Estado que estaba en el índice (movido el 18 nov 2026)
Org $500 USD, DAJO $350 USD, recarga a $50 USD

- **22 nov 2026:** CONTESTA - DAJO llegó a su tope ($350.17 de $350 USD) ~9:52 pm y el bot se calló ~18 min. Con la orden de Jorge («haz el cambio») subí la org de $500 a $600 USD y DAJO de $350 a $450 USD. La org iba en $359.76 USD. **La sesión de la consola está en «Browser 2»** (en Browser 4, el de admin de DAJO, NO hay sesión). Ojo: el diagnóstico por `uso_ia` NO lo ve (la llamada que falla no se anota y no siempre deja motivo «no pudo generar»); revisar la consola directo.

- **1 dic 2026 (revisión de llaves y gasto):** 9 llaves; la consola está en «Browser 1» (deviceId 3c24cb6a). Costo 2 nov–1 dic: org US$495.36; llave **DAJO BOT** (CONTESTA - DAJO) US$484.08 = 98%. Esa llave es la ÚNICA de la bandeja: la usan DAJO, Bervela, Cierra y los scripts locales (está copiada en ~16 `.env.local`). CONTESTA - Bervela no tiene llave (gasto $0). uso_ia anotó US$357.67 (DAJO 351.96: bot 277, Aria 60, calentar 13; Bervela 4.67; Cierra 1.02); ~US$126 sin anotar = picos de Opus 5.5 del 17–23 nov y 29–30 nov (fuera de la app, probablemente scripts/pruebas locales). Tope de CONTESTA - DAJO ya está en $600 (igual que la org). Noviembre: 5 recargas pagadas US$226.51 + US$200 del Ultra. Llaves heredadas sin vincular «Bot-demo» y «key» (Default) con $0: candidatas a revocar.
- **1 dic 2026 (noche), separación HECHA con el sí de Jorge («haz los ajustes, que quede bien separado todo»):**
  - Espacios nuevos: **CIERRA - Clientes** (tope $50) y **LOCAL - Scripts y pruebas** (tope $100). CONTESTA - Bervela tenía tope $10 → $50.
  - Llaves nuevas (sin vencimiento, vinculadas a Jorge): **BERVELA BOT** (CONTESTA - Bervela) → Vercel `ANTHROPIC_API_KEY_BERVELA`; **CIERRA BOT** (CIERRA - Clientes) → `ANTHROPIC_API_KEY_CIERRA`; **LOCAL PRUEBAS** (LOCAL) → `ANTHROPIC_API_KEY` en los 16 `.env.local` de `dajo-bot/bandeja*` (ya NO tienen la llave de producción de DAJO).
  - Código: `src/lib/ia.ts` (commit 4370283) elige llave por negocio: dajo → DAJO BOT; bervela → BERVELA; todo lo demás (Cierra, Agavería, Blofis, pruebas) → CIERRA; si falta la variable cae a la de DAJO.
  - Cómo se pasaron los valores sin verlos: botón «Copiar clave» de la consola → `Get-Clipboard` en PowerShell → archivo temporal → `vercel env add … --sensitive`, y se borra el portapapeles. Repetir así.
  - `ASISTENTE_MODEL` borrada de Vercel → Aria vuelve a Opus 5.5.
  - Pendiente de Jorge: desactivar la llave heredada «key» (sin uso desde antes de agosto; el filtro me bloqueó). «Bot-demo» se usó hasta el 21 oct: no tocar hasta saber qué demo la llama.
- **26 nov 2026:** espacio de trabajo nuevo **DAMIAN - Panel** (wrkspc_01E6uv3XQ2ukeGU1gx1WA9aq), tope $30 USD/mes, para el kit del panel de Damián. Llave **DAMIAN-PANEL** creada ahí (vence 26 dic 2026, vinculada a Jorge); el valor solo lo vio Jorge en la consola, no se copió a ningún archivo. La sesión de la consola ahora SÍ está en el Chrome de DAJO (deviceId 3c24cb6a…). Org al 26 nov: $416.65 de $600 USD.
