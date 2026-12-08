# Plan de reducción de costos del bot (25 sep 2026)

Método: guía oficial de Anthropic de optimización de costos (primero lo que ahorra sin
bajar calidad, al final lo que cambia la inteligencia; una palanca a la vez, medir y
quedarse o revertir). Precios oficiales de Claude Sonnet 5 revisados hoy en
platform.claude.com/docs/en/about-claude/pricing: entrada US$2/M tokens, escribir caché de
1 hora US$4/M, leer caché US$0.20/M, salida US$10/M. Tipo de cambio de la app: 18.50.

## 0. Alcance, calidad y punto de partida
- **Alcance:** el bot de DAJO (WhatsApp e Instagram). Blofis y otros clientes usan el mismo
  código con un "cerebro" de ~7,400 tokens: hoy su gasto es despreciable.
- **Calidad:** NO hay una prueba automática de calidad (eval). Por eso las palancas que
  cambian la inteligencia (modelo más barato, menos "esfuerzo") quedan como propuesta
  hasta armar una. Las que no tocan la calidad sí se pueden aplicar.
- **Punto de partida (medido en la tabla uso_ia, últimos 3 días):** 335 generaciones,
  149 respuestas realmente enviadas, US$10.16 → **US$0.068 por respuesta enviada
  (~$1.26 MXN)**; ~US$3.40 al día (~$1,900 MXN al mes).

## 1. Dónde se va el dinero (medido)
| Parte | Qué es | Parte del gasto |
|---|---|---|
| **Generaciones que nunca se mandan** | 186 de 335 (56%): sobre todo sugerencias en conversaciones que el equipo ya lleva (modo humano; 556 mensajes de clientes en conversaciones del equipo vs 35 en las del bot, 3 días) | **58%** (US$5.91 de 10.16) |
| Escribir el cerebro en la memoria rápida | 72,586 tokens × US$4/M = US$0.29 cada vez; 2-4 veces en un día normal (más cuando se publica conocimiento: hoy fueron 5 por mis cambios) | ~25-30% en día normal |
| Leer el cerebro de la memoria | US$0.0145 por respuesta | ~40% de cada respuesta |
| Lo que escribe el bot | ~300-450 tokens | ~12% |
| Plática del cliente (sin caché) | ~1,000 tokens | ~6% |

Del cerebro (72,447 tokens): reglas aprendidas 20,194 · medidas de productos 15,035 ·
instrucciones 12,585 · datos del negocio 6,290 · catálogo en vivo 5,610 · resto 12,733.

## 2. Palancas (ordenadas por ahorro posible, NO por orden de aplicación)
| # | Palanca | Tipo | Ahorro posible | Dato |
|---|---|---|---|---|
| A | No generar sugerencias automáticas en conversaciones que lleva el equipo | Decisión de producto (no toca la calidad de lo que se manda) | **hasta ~50% de la cuenta** | medido |
| B | Leer "medidas de productos" solo cuando se pregunte por medidas (segundo bloque de memoria) | Sin pérdida de calidad esperada | ~15-17% | medido + cálculo |
| C | Disciplina de publicación: juntar los cambios de conocimiento (cada publicación reescribe el cerebro: US$0.29) | Gratis | ~5-10% | medido (hoy 5 reescrituras) |
| D | Limpiar duplicados y reglas viejas del cerebro (reglas 07, instrucciones y datos repiten tiempos, envíos, precios) | Necesita prueba de calidad | ~8-12% | estimado |
| E | "Mantener caliente" la memoria de noche (1 lectura por hora en vez de reescribir) | Gratis, poco | ~3-4% | cálculo |
| F | Modelo más barato (Haiku 4.5: la mitad de precio) | Cambia la inteligencia | ~45-50% | **necesita eval**; alto riesgo en un bot de ventas con 92 reglas |

Descartadas: lote/Batch (hay clientes esperando), bajar el "esfuerzo" (ya está en el más
bajo), recortar la salida (poco dinero), herramientas diferidas (el bot no usa herramientas).

## 3. Orden para aplicarlas (una a la vez, medir antes y después)
1. **C (ya):** agrupar cambios de conocimiento en una sola publicación al día. + Guardar el
   id de conversación en cada gasto de IA para medir por conversación (sin costo).
2. **A (decide Jorge):** en conversaciones que lleva el equipo, elegir:
   - A1. No sugerir nunca (máximo ahorro; se pierden las etiquetas automáticas en esas
     conversaciones).
   - A2. Sugerir solo si el equipo no ha contestado en 15 min (la clienta está esperando).
   - A3. Botón "Sugerir respuesta" en la bandeja, solo cuando alguien lo pida.
3. **B:** medidas como segundo bloque; se incluye cuando la plática menciona medidas,
   tamaño, mm, cm, peso, talla o grosor.
4. **Prueba de calidad mínima:** 25 conversaciones reales congeladas (de la auditoría del
   25/09) con lo que el bot debe hacer; correrla cuesta ~US$1 por vuelta (aprobar gasto).
5. **D** con la prueba de calidad corriendo antes y después.
6. **F** solo si la prueba de calidad dice que Haiku aguanta (probablemente no).

## 4. Cómo se mide cada paso
`node supabase/migraciones/medir_dobles.js` (respuestas dobles) y la consulta de costos:
generaciones vs respuestas enviadas y costo por respuesta enviada, por día, en uso_ia.
Meta: pasar de US$0.068 a menos de US$0.035 por respuesta enviada.
