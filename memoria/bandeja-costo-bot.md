---
name: bandeja-costo-bot
description: "Costo de IA del bot y Aria (22 nov 2026): ~US$87/semana antes del paso A; qué se hizo y qué falta para llegar a $3,000 MXN/mes"
metadata:
  node_type: memory
  type: project
  originSessionId: 4abd8279-aa81-41c6-a793-116e1486237d
  modified: 2026-12-02T00:23:53.249Z
---

Jorge (22 nov 2026) esperaba unos **$3,000 MXN al mes** de bot. Medido en `uso_ia` (7 días al 22 nov): bot de clientes US$70, Aria US$13 (Opus), calentar US$3 ≈ **US$87 a la semana**.

Paso A (aprobado y publicado el 22 nov, commit 9e084f8):
- Promos y tabla de hoy (~5k tokens) pasaron de bloque sin caché a bloque con caché de 1 h (también en el calentado).
- El aproximado en dólares del catálogo se toma una vez al día: antes reescribía el bloque del catálogo (~26k tokens) ~85 veces por semana (~US$9/semana).
- `08-medidas-productos.md` de 14k a ~7k tokens (texto repetido fuera).
- Aria de Opus a Sonnet 5 (`ASISTENTE_MODEL` en Vercel producción).
Estimado: ~US$57/semana (~35% menos), todavía arriba de la meta.

Pendiente (paso B, Jorge aún no lo aprueba): recortar `07-reglas-aprendidas.md` (62k tokens, el grueso) a <100k de prompt total y probar Haiku 5.5 con pláticas reales antes de activarlo.

**24 nov: Aria REGRESÓ a Opus 5.5** (commit 237702d, default en código; ASISTENTE_MODEL en Vercel está vacío). Jorge: «está fallando mucho». Con Sonnet, Aria inventaba guías («Confirmado por el equipo» falso, números de guía inventados) → duplicados y cancelaciones; se agregó candado `revisarRespuestaAria` (eade068). Costo medido: Sonnet ~US$1.3-1.7/día vs Opus ~US$2-4/día; Jorge prefiere pagar Opus a tener errores. No volver a bajar Aria de modelo sin probar con lotes de guías reales.

**1 dic: Aria en realidad corre en Sonnet 5 desde el 23 nov.** `ASISTENTE_MODEL` SÍ existe en Vercel producción (creada ~22 nov) y pisa el default Opus 5.5 del código; uso_ia y la consola lo confirman (Opus 5 en cero desde el 23). Con el OK de Jorge se borró la variable el 1 dic (deploy 00:19 UTC del 2 dic): Aria regresa a Opus 5.5 (~+US$1-2/día).

**Why:** la meta de costo es de Jorge; medir antes de prometer.
**How to apply:** para verificar el ahorro, repetir el desglose de `uso_ia` por origen después del 29 nov. Relacionado: [[anthropic-limites-gasto]], [[creditos-loops]].
