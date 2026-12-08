---
name: skydropx-mcp
description: "Skydropx lanzó su MCP oficial (nov 2026, mcp.skydropx.com, OAuth, 48 herramientas); qué sirve en cada proyecto y qué falta para conectarlo"
metadata:
  node_type: memory
  type: reference
  originSessionId: a88cba3c-4973-4f30-b703-4e9249b69bf0
  modified: 2026-11-16T18:07:12.686Z
---

Skydropx lanzó en noviembre de 2026 una conexión oficial para asistentes de IA: https://www.skydropx.com/plataforma/mcp-documentacion/
- Servidor `https://mcp.skydropx.com`, entrada con OAuth de la cuenta de Skydropx. Está en el directorio de Claude («Skydropx MCP», https://claude.ai/directory/skydropx-mcp). En Claude Code: `claude mcp add --transport http skydropx https://mcp.skydropx.com` y luego /mcp → Authenticate.
- 48 herramientas. Solo leen: cotizar, comparar, validar dirección, rastrear, pedidos de la tienda, saldo, movimientos y reglas del checkout. Piden aprobación: crear guía, recolección, cancelar, asegurar y cambiar reglas.

Revisado el 16 nov para todos los proyectos (pedido de Jorge):
- **DAJO** es el que más gana porque gasta $37,699 a $75,398 MXN al mes en Skydropx. Con `list_transactions` se verifica el «$144 por guía» que nadie ha comprobado ([[dajo-cro]]) y los cargos por semana ([[dajo-facturacion-fiscal]]). También sirve para ver pedidos sin guía, guías de regreso del kit Huella y rastreo con eventos reales.
- **Bervela:** SÍ tiene cuenta Pro de producción desde el 12 oct y está conectada a Cierra (integración «skydropx», Vault `bervela-skydropx-produccion`). Ver [[bervela-bot]]. El 16 nov dije por error que no tenía; Jorge corrigió.
- **Cierra y el módulo de guías:** el MCP no reemplaza la API que ya usamos ([[guias-app-motor]]). Hay que verificar si el OAuth sirve para que cada cliente conecte su cuenta en un clic. Riesgo: cualquiera con ChatGPT o Claude ya crea guías con IA sin pagar la cuota de $10 MXN por guía.
- **Pallet:** usa Tres Guerras, DHL y Paquetexpress directo, así que no aplica. Agavería, Checa, Forma, Mesa y Engrana tampoco.
- Conectarlo es de Jorge: OAuth con su cuenta. Crear guías gasta saldo, así que siempre se pide su OK.

**16 nov (Jorge: «sí agrégalo… que la gente pueda hacer sus guías, o yo facilitarle todo»; Pallet con cuenta de Skydropx para ofrecer más paqueterías y ganarle a cada guía):**
- Agregado en Claude Code con `claude mcp add -s user` (queda en ~/.claude.json). Jorge se autenticó el 16 nov: `claude mcp list` da «✔ Connected». Las herramientas solo aparecen en sesiones NUEVAS del Code tab; la terminal `claude -p` no sirve porque su login de Claude está vencido. Tras eso, lo primero es solo lectura en DAJO: costo real por guía de oct y nov, y pedidos sin guía.
- Margen por guía = Forma 2 de guias-app/PLAN_V1.md. Necesita permiso por escrito de Skydropx; el 1 nov dijeron «evitando involucrar a terceros». El mensaje de la Fase 0 sigue sin mandarse; se manda desde las cuentas de Cierra, no de DAJO.
- Pallet con Skydropx: abrir la cuenta a nombre de Pallet/el socio, nunca la de DAJO. Inferencia sin confirmar: un 3PL que genera guías de lo que él mismo despacha y lo cobra dentro de su servicio es uso normal. Lo que arriesga es que el cliente de Pallet saque guías solo desde la cuenta de Pallet.

**16 nov, «arranca con los 3» (hecho):**
- Costo real medido por la API de DAJO, solo lectura: oct 269 guías usadas, $39,820 MXN, $148 MXN por guía, $190 MXN por pedido enviado. 1-15 nov: $156 MXN por guía. Guardado en director/HECHOS_VIGENTES.md. 9 de cada 10 guías son FedEx Standard Overnight; ~1 de cada 5 es regreso de kit Huella (CP 44620). Las canceladas (85 en oct-nov, $14,582 MXN) salen «refunded».
- Vigilancia diaria: `director/herramientas/envios_skydropx.mjs` (solo lectura, 10 días, pausa de 600 ms) y una sección en el SKILL del director, solo en la corrida de las 11 am. Primera corrida: 17 guías de salida «creadas» hace 2+ días sin recoger y 1 intento de entrega.
- **Skydropx limita llamadas por cuenta (429)** y la cuenta es la misma que usa el bot de DAJO: nada de barridos grandes en horario de atención.
- Avisos de envío de Cierra: rama `avisos-envio` (e0ea1d2), sin publicar. La migración 016_guias faltaba en producción; se aplicó el 16 nov con OK de Jorge ([[guias-app-motor]]).
- Pendiente con el MCP: sobrepesos y cobros extra (list_transactions), que la API de envíos no trae.


## Estado que estaba en el índice (movido el 18 nov 2026)
Conector oficial (nov 2026, OAuth, 48 herramientas); DAJO gana más (verificar costo por guía); Bervela YA tiene cuenta (12 oct, conectada a Cierra)
