# Engrana · qué botón trajo a cada prospecto

Desde la v19 (14 sep 2026) cada botón de la landing manda **un primer mensaje distinto** al 33 1895 9349. Quien conteste el WhatsApp sabe de dónde vino sin pixel ni herramienta.

| Si el mensaje dice... | Vino de |
|---|---|
| "vi la página de Engrana y quiero un diagnóstico" | Botón de arriba (escritorio) |
| "quiero pedir el diagnóstico de Engrana" | Menú del celular |
| "quiero un diagnóstico del proceso de mi empresa" | Botón principal, primera pantalla |
| "quiero saber cuánto costaría el sistema de mi empresa" | Sección de precio |
| "quiero contarles cómo trabajamos hoy" | Cierre de la página |
| "quiero el diagnóstico sin costo" | Barra fija de abajo |
| Solo "Hola" o texto propio | Teléfono del pie, o lo borró |

Al final entre paréntesis viene el giro que tenía puesto: (logística), (distribución), (servicios). Sin paréntesis = manufactura.

## Ligas por giro, para mandar a cada prospecto

La página abre ya en el vocabulario de su giro:

- https://engrana-chi.vercel.app/?giro=logistica (igual que sin nada)
- https://engrana-chi.vercel.app/?giro=manufactura
- https://engrana-chi.vercel.app/?giro=distribucion
- https://engrana-chi.vercel.app/?giro=servicios

**Ojo: funcionan hasta que la v19 se suba a Vercel.** Hoy (14 sep) el sitio sigue en la v18 y el parámetro se ignora (sale Logística, no se rompe nada).

Las frases viven en `CTA_PUERTA` dentro de `landing-engrana.html`. Si cambia una, se cambia allá y aquí.
