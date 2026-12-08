# Lo que está listo y no está en vivo · corte jueves 17 sep 2026

Lo mantiene el loop `iteracion-landing-contesta`. **Nada de esto se sube sin el OK de Jorge**
(regla 8 del director). Son dos despliegues y los dos son de la misma cuenta de Vercel.

---

## 1 · La prueba viva (contesta-prueba.vercel.app)

**AL DÍA (23 sep 2026):** subida con OK de Jorge; lo vivo es igual a la carpeta. Lo de abajo ya está en producción, se deja como historia.

| Desde | Qué cambia para el prospecto |
|---|---|
| 8 sep | **La prueba estaba en otra marca.** Crema, naranja de barro y Anton, o sea la paleta que Jorge rechazó el 7 sep. Ya está en Papel (blanco, tinta, violeta #5B34F5) y sin tema oscuro, igual que la landing. *(Ojo: el violeta ya está en producción; lo que falta es el resto.)* |
| 9 sep | Lee el parámetro `?url=` que le manda la landing, para que el análisis arranque solo en vez de volver a pedir la dirección |
| 12 sep | **El botón "Quiero el de verdad" abría WhatsApp en blanco.** Ahora llega "Hola, acabo de probar el bot con *(nombre del negocio)* y quiero el de verdad." |

Cómo se sube (una línea, desde `bot-saas/prueba`):

```
vercel --prod --yes
```

Respaldo de lo que hay hoy en la carpeta: `respaldos/prueba_index_2026-09-12_antes.html`.

---

## 2 · La landing con dirección propia · ✅ YA ESTÁ EN VIVO (17 sep 2026, 16:55)

**Jorge lo pidió de frente esa tarde: *"mandame la pagina en linea"*.** Subida con
`node construir.mjs && node og.mjs && vercel --prod --yes` desde `bot-saas/sitio`.

- **30 sep 2026: v38 (FAQ con la prueba de 15 días en WhatsApp real + todo el texto a 11 px mínimo) lista en `sitio/index.html`, SIN subir** — Vercel sigue en v36.
- **24 sep 2026: subida la versión 35** (con OK de Jorge: "quiero el link de vercel"); lo vivo es igual byte a byte a `sitio/index.html`.
- **Dirección: https://contesta-one.vercel.app** (alias estable del proyecto `contesta`).
- **Google NO la ve:** quedó con `noindex,nofollow`, que era la decisión pendiente. Existe
  para mandarla por WhatsApp, meterla en el PDF y usarla de destino de pauta, no para
  pelear búsquedas mientras el nombre y el precio sigan sin decidirse. Quitarlo es borrar
  una línea de `construir.mjs` y volver a subir.
- **Versión que subió: la 30**, la del contraste entre secciones (tres bandas oscuras).
- **Leída de vuelta en vivo** a 390 y a 1200 px: HTTP 200, alto 8,295 y 7,399 px, desborde 0,
  consola limpia, las 3 secciones oscuras más el pie oscuro, 8 ligas a la prueba y 2 a
  WhatsApp, `og.png` sirviendo (109 KB).
- **Para adelante:** cada vez que cambie la landing hay que volver a correr las tres líneas,
  o la dirección se queda con la versión vieja. El artifact y el sitio NO se actualizan solos
  entre ellos: son dos copias.

---

## 2b · Lo que ya NO hace falta



**El alfiler de compartir del artifact ya dejó de importar para mandar la página.** Seguía
congelado desde el 7 sep, así que quien abría esa liga veía una versión vieja; ahora hay
dirección propia y esa es la que se manda. El artifact se queda para que Jorge la revise.

Está armado y verificado en `bot-saas/sitio/`:

- `construir.mjs` copia la landing y le pone el esqueleto (título, descripción, ícono y
  **tarjeta de compartir**, que es lo que hace que la liga en WhatsApp salga con imagen
  en vez de un renglón de texto).
- `og.mjs` genera esa imagen (`og.png`, 1200x630) de la propia primera pantalla:
  el titular y la conversación de las 11:47 p.m.

Cómo se sube (desde `bot-saas/sitio`):

```
node construir.mjs && node og.mjs && vercel --prod --yes
```

**Las dos decisiones que estaban abiertas ya quedaron:** la dirección es
`contesta-one.vercel.app` (la que dio Vercel; `contesta.vercel.app` estaba tomada) y
Google no la ve (`noindex,nofollow`, la misma decisión de las 7 páginas de dajomx).

---

## Lo que NO depende de ningún despliegue

El pixel de Meta sigue vacío en las dos páginas (`window.CONTESTA_PIXEL`). Sin él no se
puede pautar: Meta no aprende a quién enseñarle el anuncio. El ID sale de Meta Business,
en Administrador de eventos, y va igual en la landing y en la prueba.
