# El alta de un cliente: de 20 horas a 4

Escrito el 12 de septiembre de 2026.

"El alta" es todo lo que pasa desde que el cliente dice que sí hasta que su bot
está contestando. El caso de negocio del 4 de septiembre lo puso en **~20 horas
por cliente** y nunca se desglosó. Ese desglose es el número que decide si el
negocio llega a 100 clientes, porque **lo que limita no son 20 horas: son las
que solo puede hacer Jorge.**

## El desglose (estimado, falta medirlo con el primer cliente real)

| Paso | Hoy | Quién | Después |
|---|---|---|---|
| Leer sus conversaciones viejas y sacarle el tono | 3 h | Claude | 20 min |
| Armar el perfil: catálogo, precios, políticas, envíos | 3 h | Claude, ya lo hace la prueba gratis | 15 min |
| Escribir el prompt del bot | 2 h | Claude | 20 min |
| **Probarlo hasta convencerse** | **4 h** | **Claude, con `bateria.mjs`** | **10 min** |
| Preparar plantillas de WhatsApp y mandarlas a aprobación | 1 h | Claude prepara, alguien sube | 20 min |
| Conectar el número con Meta, verificarlo, permisos | 2 h | **El cliente**, Jorge persiguiéndolo | 2 h |
| Juzgar si ya habla como él, ajustes finos | 2 h | **Jorge y el cliente** | 1 h |
| Junta de entrega y primera semana acompañado | 3 h | **Solo Jorge** | 1.5 h |

**Hoy: ~13 h de Claude y ~7 h de Jorge y el cliente. Después: ~1.5 h de Claude
y ~4.5 h de Jorge.** Lo que baja con herramientas es casi todo lo de Claude; lo
de Jorge baja poco porque son llamadas, accesos y criterio.

**Lo que eso cambia en el plan de 100 clientes:** el modelo del 12 de septiembre
decía 467 horas al mes y 2.4 personas. Si solo ~4.5 de las horas del alta son
suyas, a 100 clientes son más cerca de **140 horas**, o sea **una persona de
apoyo, no tres**. Pero es estimación mía, no medición.

**Cómo se mide de verdad:** con la pastelería, el primer cliente real. Dar el
alta con cronómetro y partir las horas en tres columnas: producción (Claude),
accesos (dependen del cliente) y trato (solo Jorge). Al terminar se sabe cuál
es el techo real, que hoy nadie sabe.

## La batería: lo que ya está construido

```bash
node bateria.mjs negocios/vera.md
```

Le hace 18 preguntas al bot recién armado, repartidas en seis categorías
(precio, existencia, envío, personalización, política, fuera de catálogo, más
preguntas revueltas y clientes presionando), y un juez revisa cada respuesta
**contra la información del negocio**. Lo que busca no es que conteste bonito:
**es que no invente**, que es el miedo número uno del dueño y lo que cuesta
dinero de verdad.

**Corrida del 12 sep sobre un negocio de prueba, con un prompt escrito con
cuidado: inventó en 4 de 18.** Las cuatro:

- Se sacó de la manga que "no manejamos apartados". Nadie le dijo eso.
- Aseguró que no hay tienda física y que podía mandar fotos. Ninguna de las dos
  estaba en la información.
- Prometió que llegaba antes del 14 sin saber en qué día estaba.
- Ante "mi prima lo compró en 800", insinuó promociones pasadas que no existen.

Las cuatro son del mismo tipo: **le preguntaron algo que no está en su
información y prefirió sonar servicial a decir que no sabe.** Es exactamente lo
que hace que un cliente reclame después.

Tarda 3 minutos y cuesta **$5.83 MXN por alta** (no por conversación).

## Lo mejor que salió, y no lo había pensado

La batería termina imprimiendo **"lo que hay que pedirle al cliente"**: la lista
de huecos en su información, escrita como preguntas concretas. En la corrida
salieron cinco, del estilo *"¿se hacen apartados? ¿con anticipo? ¿cuántos días
se guarda?"*.

**Esa lista es la entrevista del alta.** En vez de que Jorge adivine qué
preguntarle al cliente, o peor, que los huecos aparezcan en la semana uno con
clientes de verdad, salen en tres minutos antes de soltar nada. Eso es lo que
convierte "probarlo" de 4 horas de picarle a mano en 10 minutos de leer una
lista.

## Lo que sigue del alta

1. **El lector de conversaciones viejas** (3 h → 20 min): agarra una exportación
   de WhatsApp del cliente y saca tono, preguntas frecuentes y objeciones
   reales. Es lo más valioso que falta, porque es lo que hace que el bot suene a
   él y no a un bot genérico.
2. **El generador del prompt** (2 h → 20 min): junta el perfil que ya arma la
   prueba gratis con lo que salga del lector, y escribe el prompt del bot.
3. **Volver a correr la batería** hasta que inventar quede en 0. Ese es el
   semáforo para soltarlo: **no se entrega un bot que inventa en una sola de las
   18.**
