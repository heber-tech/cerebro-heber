# Google y buscadores con IA

Pautar en «control de inventarios» sería tirar dinero. Tiene unas 2,900 búsquedas al mes, pero las hacen estudiantes, tiendas y pymes que quieren una definición o un Excel. Nuestro comprador busca poco y con otras palabras, y ahí casi no hay competencia. El orden: que Google nos encuentre, páginas para esas búsquedas y al final una prueba chica de Google Ads.

## Dónde estamos hoy

- Google conoce una sola página de palletapp.io, y en versión vieja. Bing no conoce ninguna. Buscando «palletapp» no salimos entre los 10 primeros.
- El sitio no tiene mapa del sitio, robots.txt ni datos estructurados, y la frase «control de inventario» no aparece.
- Los robots de Google, Bing, ChatGPT y Perplexity sí pueden entrar: lo probé hoy.
- Hay un competidor con nombre casi igual: [Palletto](https://www.usepalletto.com/wms-para-3pl), «Software WMS para 3PL en México», de Guadalajara. Ofrece portal con la marca del almacén, cobro por actividad y ya tiene contenido para buscadores.
- También existe [Pallet en Estados Unidos](https://www.businesswire.com/news/home/20250527164246/en), IA para logística con US$27 millones de inversión. Por eso siempre decimos el nombre completo: «Pallet, sistema para almacenes».
- Por lo que dice su sitio, Palletto apunta a 3PL que venden en línea. Lo nuestro que ellos no dicen: material POP y agencias BTL, pedidos por WhatsApp, rutas de choferes y entregas con foto, firma y ubicación.

## Las palabras

| Búsqueda | Cuánto se busca en México | Quién busca | ¿Para Pallet? |
| --- | --- | --- | --- |
| control de inventarios | 2,900 al mes ([Ubersuggest](https://ubersuggest.com/es/research-topics/ai-keyword-overview?lang=es&mode=keyword&keyword=control%20de%20inventarios&locId=2484)) | Estudiantes, tiendas, Excel | No, solo un artículo de apoyo |
| sistema de inventarios | \~1,500 al mes, estimado | Escolar | No |
| software de inventarios | \~60 al mes, estimado | Pyme o tienda | A medias |
| WMS | Alto en Trends, mezclado | Qué es, Oracle, empleos | A medias |
| software 3PL / almacén 3PL México | Muy poco, sin dato | Comprador con intención | Sí, prioridad |
| control de material POP y promocional | Sin dato | Comprador de nicho | Sí, prioridad |
| WMS México / para pymes | Muy poco, sin dato | Comprador | Sí |
| evidencia de entrega | Sin dato | Apps de reparto | A medias |

Los estimados salen de comparar [Google Trends](https://trends.google.com/trends/explore?geo=MX&q=control%20de%20inventarios,sistema%20de%20inventarios,software%20de%20inventarios,WMS,sistema%20para%20almac%C3%A9n&hl=es) contra el dato de Ubersuggest. El volumen real se ve gratis en el Planificador de Google Ads, con la cuenta de Pallet.

## Qué hacemos, en orden

1. Esta semana, gratis
   - Jorge da de alta palletapp.io en Google Search Console y en Bing Webmaster Tools, con su cuenta. La verificación por DNS la ponemos nosotros en Vercel.
   - Nosotros: mapa del sitio, robots.txt que deje entrar a los buscadores y a las IA, datos estructurados (qué es Pallet, precios, preguntas frecuentes), un título que diga «sistema para almacenes» y aviso a Bing con IndexNow. Se publica con tu OK.
2. Diciembre y enero: 6 páginas en texto, con tablas y preguntas
   - Software para almacenes 3PL en México.
   - Control de inventario de material POP y promocional.
   - Evidencia de entrega con foto, firma y ubicación.
   - Cobro de almacenaje por tarima.
   - Pallet contra Excel y contra un ERP.
   - Control de inventarios en un almacén que trabaja para marcas: el único para la búsqueda amplia.
   - Cada página reusa lo que Heber cuenta en LinkedIn y lleva sus videos. Google pide contenido original de primera mano y castiga publicar páginas en masa ([Google](https://developers.google.com/search/docs/appearance/ai-features)).
3. Directorios gratis
   - G2: un solo perfil sale también en Capterra México, GetApp y Software Advice, porque G2 los compró en enero de 2026 ([G2](https://company.g2.com/news/g2-acquires-capterra-software-advice-getapp)).
   - [ComparaSoftware México](https://www.comparasoftware.com/gestion-de-almacenes-wms): 76 sistemas de almacén y ninguno para 3PL.
   - [SourceForge, 3PL en México](https://sourceforge.net/software/3pl/mexico/).
   - YouTube con el video del recorrido. Junto con LinkedIn, está entre lo que más citan las IA ([Peec](https://peec.ai/blog/top-domains-cited-by-ai-search-analysis-based-on-30m-sources)).
4. Google Ads, prueba chica en enero, cuando 1 y 2 estén listos
   - $8,000 MXN al mes por 8 semanas. Solo búsqueda, en palabras de 3PL y POP, en GDL, CDMX y MTY, en horario laboral.
   - Excluir: gratis, Excel, plantilla, qué es, curso, PDF, empleo, punto de venta. Nunca «control de inventarios».
   - Cuenta rápida: unos 100 a 250 clics; con 3 a 5% de conversión, de 3 a 12 contactos. Un cliente Esencial paga la prueba. Es un estimado con datos de Estados Unidos ([WordStream 2026](https://www.wordstream.com/blog/2026-google-ads-benchmarks)); no hay datos de México.
   - Se para si en 8 semanas no hay 3 contactos que califiquen, o si el presupuesto ni se gasta, porque eso significa que nadie busca.

## Cómo medimos

- Search Console y Bing: páginas indexadas, búsquedas por las que salimos y los informes nuevos de IA de cada uno.
- Cada mes, 10 preguntas de compra en ChatGPT, Google y Bing, como «mejor software para almacén 3PL en México», y anotar si salimos.
- Contamos contactos, no visitas. En DAJO, ChatGPT trajo 104 visitas en una semana y ninguna compra en línea.

## Fuentes oficiales para aparecer en las IA

- [Google: funciones de IA y tu sitio](https://developers.google.com/search/docs/appearance/ai-features). No pide llms.txt ni marcado especial: basta estar indexado.
- [OpenAI: robots de ChatGPT](https://developers.openai.com/api/docs/bots). Hay que dejar entrar a OAI-SearchBot.
- [Perplexity: PerplexityBot](https://docs.perplexity.ai/guides/perplexitybot).
- [Microsoft: contenido para respuestas de IA, oct 2025](https://about.ads.microsoft.com/en/blog/post/october-2025/optimizing-your-content-for-inclusion-in-ai-search-answers). Pide títulos claros, preguntas con respuesta, tablas y datos estructurados.
- [Bing: informe de citas en Copilot, feb 2026](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview).
