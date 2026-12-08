# Plantillas de WhatsApp listas para pegar

Escrito el 6 sep 2026, a partir del caso que contó Jorge: un negocio que **los lunes tiene que
volver a contactar clientes** aunque el bot ya haya contestado, por tres motivos, y al que
**Meta le canceló tres números**.

Se pegan en **WhatsApp Manager → Plantillas de mensajes → Crear plantilla**.
Idioma: **Español (MEX) — es_MX**.

---

## Antes de pegar nada: por qué se cancelan los números

No es por volumen. El límite de mensajería no cancela nada: cuando lo alcanzas, simplemente
dejan de salir los mensajes ese día. **Lo que cancela un número es la reacción de la gente**:
que te bloqueen, que te reporten, o que Meta detecte que mandas plantillas a quien no las pidió.
Tres números cancelados seguidos casi siempre significan una de estas tres:

1. Mensajes masivos a listas sin consentimiento (o desde la app de WhatsApp Business, que no es la API).
2. Plantillas de venta metidas como **utility** para pagar menos. Meta las re-categoriza y castiga.
3. Nadie miró la calificación de calidad. Baja **verde → amarillo → rojo** días antes del bloqueo.

**La regla que las evita todas:** una plantilla solo se manda a alguien que **ya te escribió** y
solo para hablar de **su** asunto. Nunca para ofrecer algo que no pidió.

---

## 1 · Quedó una duda sin resolver

Para cuando el bot no supo contestar y hay que volver el lunes.
**Categoría: Utility** — se refiere a una conversación que el cliente ya abrió.

**Nombre:** `duda_pendiente_seguimiento`

**Cuerpo:**
```
Hola {{1}}, te escribimos de {{2}}. El sábado nos preguntaste por {{3}} y quedamos de confirmártelo.

Ya tenemos la respuesta. ¿Te la mandamos por aquí?
```

**Botones (respuesta rápida):** `Sí, cuéntame` · `Ya lo resolví`

> El botón es lo importante: en cuanto lo toca, se abre la ventana de 24 horas y a partir de ahí
> le escribes normal, sin pagar por mensaje.

---

## 2 · Confirmar un pago o mandar el link

El caso más común de los lunes: pagó por transferencia el fin de semana, o falta mandarle el link.
**Categoría: Utility** — es transaccional puro y es la más barata.

**Nombre:** `pago_confirmacion`

**Cuerpo:**
```
Hola {{1}}, confirmamos tu pago de {{2}} por tu pedido {{3}}. Ya está apartado a tu nombre.

Te avisamos por aquí en cuanto salga a entrega.
```

**Nombre:** `pago_link`

**Cuerpo:**
```
Hola {{1}}, aquí está tu link de pago por {{2}}: {{3}}

Queda apartado {{4}} horas. En cuanto pagues, te confirmamos por este mismo chat.
```

**Botón (URL dinámica):** `Pagar ahora` → el link de pago

> Ojo con la de pago: el link va **en una variable**, no escrito en el texto fijo, porque cambia
> por cliente. Meta aprueba plantillas con URL dinámica sin problema.

---

## 3 · Novedades o algo nuevo que ofrecerle

**Categoría: Marketing** — y aquí sí se paga más caro (~5 veces la utility). No la uses para lo
de arriba solo por ahorrarte pesos: es exactamente lo que hace que te cancelen el número.

**Nombre:** `novedad_para_cliente`

**Cuerpo:**
```
Hola {{1}}, ya llegó {{2}}, que es justo lo que andabas buscando la vez pasada.

Si quieres te mando fotos y precio por aquí.
```

**Botones:** `Sí, mándame` · `Ahora no`

**Pie:** `Responde ALTO para no recibir más avisos.`

> El pie no es adorno: la salida visible baja los reportes de spam, que es la métrica que decide
> si te restringen.

---

## Cómo funciona en la práctica

1. Escribes la plantilla y la mandas a revisión. Aprobación: de minutos a 24 horas.
2. Aprobada, se manda por API llenando las variables ({{1}}, {{2}}...).
3. En cuanto el cliente responde, **se abre la ventana de 24 horas** y ya escribes libre y gratis.
4. Cada plantilla tiene su propia calificación de calidad. Si una empieza a molestar, Meta la
   pausa a ella sola. Por eso conviene tener varias específicas y no una sola para todo.

**Costo en México (sep 2026):** utility $0.0080 USD (~$0.15 MXN) · marketing $0.0436 (~$0.81) ·
authentication $0.0207. Contactar a 200 clientes un lunes con la de utility cuesta unos **$30 pesos**.
El costo nunca es el problema; la categoría equivocada sí.

### Lo que cambia el 1 de octubre de 2026

Confirmado por ManyChat el 7 de septiembre:

- **Las respuestas normales del bot (mensajes de servicio) empiezan a cobrarse.** Hoy son gratis
  dentro de la ventana de 24 horas.
- **Cada número recibe 1,000 mensajes de servicio gratis al mes.** Se cobra a partir del 1,001,
  se reinicia cada mes y lo que no uses no se acumula.
- **Las plantillas de utility dentro de la ventana ya no son gratis**, y estas **no tienen capa
  gratuita**: se cobran desde el primer mensaje.
- En México **suben las tarifas de marketing**. Utility no sube.
- Las tarifas nuevas de ManyChat se publican el **17 de septiembre**. Hay que revisarlas ese día
  y revisar el saldo del wallet antes del 1 de octubre.

**Consecuencia práctica:** a partir de esa fecha cada burbuja cuesta. Un bot que resuelve en dos
mensajes en vez de cinco no es solo más agradable, es más barato.

---

## Lo que hay que arreglar antes que las plantillas

Los tres motivos del lunes casi todos se evitan y **es más barato evitarlos que pagarlos**:

| Motivo del lunes | Cómo se quita |
|---|---|
| El bot no supo | Que junte nombre, teléfono y qué necesita antes de pasar a humano, y que alguien conteste **el mismo día**: dentro de la ventana no se paga nada |
| Falta confirmar transferencia | Que el bot pida el comprobante en el momento y lo confirme ahí mismo |
| Falta mandar link de pago | Que el bot lo mande cuando el cliente lo pide, no al día siguiente |
| Dudas o cosas nuevas | Esas las abre el cliente, así que no cuestan ni arriesgan nada |

Con eso, la plantilla del lunes se vuelve la excepción y no la rutina, y el número deja de estar
en riesgo.
