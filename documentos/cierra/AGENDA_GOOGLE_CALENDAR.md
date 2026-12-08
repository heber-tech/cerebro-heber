# Agenda con Google Calendar: que Cierra vea huecos y aparte citas

7 oct 2026. Primer caso: **Branché Beauty** (nail spa, 10 sucursales, ~70 técnicas, L-V 10 a 20, sáb 9 a 14, dom cerrado). Todavía no sabemos qué agenda usan. Esto deja listo el conector para ofrecerlo.

**Estado:** el conector está hecho y probado **sin credenciales** (48 comprobaciones pasan, con un Google simulado). No se ha conectado a ningún calendario real. Nada está en producción.

## En una línea

La clienta escribe por WhatsApp "¿tienen lugar el sábado para gelish en Chapalita?". El bot revisa la agenda de Google de esa sucursal, le ofrece 2 o 3 horarios reales, y cuando ella dice que sí, aparta la cita en amarillo como **«Por confirmar»**. La recepción la ve en su Google Calendar y la confirma quitándole esas palabras.

---

## 1. Cómo se conecta: dos caminos

| | (a) Cuenta de servicio (recomendado) | (b) El dueño inicia sesión con Google (OAuth) |
|---|---|---|
| Qué es | Un "correo robot" de Cierra (termina en `iam.gserviceaccount.com`). El negocio comparte sus calendarios con ese correo, igual que se los compartiría a una empleada. | Un botón «Conectar con Google» en la plataforma. El dueño entra con su cuenta y da permiso. |
| Qué hace el negocio | Abre cada calendario > Compartir > pega el correo de Cierra > «Hacer cambios en eventos». 2 minutos por calendario. | Un clic y aceptar. |
| Revisión de Google | No hay pantalla de permisos, así que no hay revisión (ver inferencia 2). | Los permisos de Calendar piden revisión de Google antes de abrirlo al público. Mientras tanto, el permiso caduca cada 7 días. |
| Qué ve Cierra | Solo los calendarios que el negocio compartió. | Todos los calendarios de esa cuenta. |
| Secreto que guardamos | Una sola llave de Cierra para todos los negocios. | Un permiso (refresh token) por negocio. |
| Invitaciones por correo a la clienta | No puede, salvo con un ajuste de administrador de Google Workspace. No lo necesitamos: la confirmación va por WhatsApp. | Sí puede. |
| Cuándo conviene | Ahora: pocos negocios, los damos de alta nosotros. | Cuando haya decenas de negocios que se conectan solos. |

**Recomendación (opinión): cuenta de servicio.**
1. Se arranca hoy, sin esperar a que Google revise la app.
2. El negocio decide qué calendarios ve el bot (solo los de citas, nunca el personal del dueño).
3. Funciona igual si el negocio usa Gmail gratis o Google Workspace.
4. El conector ya acepta OAuth también: si un día hace falta el botón, no se reescribe nada, solo cambia cómo llegan las credenciales.

### Lo que dice Google (con fuente)

**Datos**
1. **La API de Calendar no cuesta** en uso normal: "All standard use of the Google Calendar API is available at no additional cost". Topes: 10,000 llamadas por minuto por proyecto y 600 por minuto por usuario. Google planea cobrar a partir de finales de 2026 solo lo que **exceda** los topes, con umbral diario de 1,000,000 de llamadas por proyecto y 90 días de aviso. [Cuotas de Calendar API](https://developers.google.com/workspace/calendar/api/guides/quota)
2. **Permisos (scopes) que usamos:** `calendar.events` (leer, crear y cambiar eventos) y `calendar.events.freebusy` (ver disponibilidad). La consulta de disponibilidad (`freeBusy`) **no** acepta `calendar.events`; pide `calendar.readonly`, `calendar`, `calendar.events.freebusy` o `calendar.freebusy`. [freeBusy](https://developers.google.com/workspace/calendar/api/v3/reference/freebusy/query) · [events.insert](https://developers.google.com/workspace/calendar/api/v3/reference/events/insert) · [Lista de scopes](https://developers.google.com/workspace/calendar/api/auth)
3. **Una consulta de disponibilidad ve hasta 50 calendarios** (`calendarExpansionMax`, máximo 50). [freeBusy](https://developers.google.com/workspace/calendar/api/v3/reference/freebusy/query)
4. **Cuenta de servicio con invitados:** "Service accounts need to use domain-wide delegation of authority to populate the attendee list". Es decir, sin ese ajuste de Workspace no puede invitar a la clienta por correo. Crear, mover y borrar eventos sí puede. [Recurso Events](https://developers.google.com/workspace/calendar/api/v3/reference/events)
5. **Google no recomienda que la cuenta de servicio sea dueña de calendarios** (si los crea ella, no se puede pasar la propiedad después). Por eso los calendarios los crea el negocio y solo los comparte. [Calendarios y eventos](https://developers.google.com/workspace/calendar/api/concepts/events-calendars)
6. **Firma de la cuenta de servicio:** JWT RS256, dura máximo 1 hora, se cambia en `https://oauth2.googleapis.com/token`. [Cuenta de servicio](https://developers.google.com/identity/protocols/oauth2/service-account)
7. **OAuth con permisos sensibles:** "Sensitive scopes require review by Google"; la revisión "typically takes 3-5 business days". Sin revisar hay tope de usuarios. [Verificación de scopes sensibles](https://developers.google.com/identity/protocols/oauth2/production-readiness/sensitive-scope-verification)
8. **App OAuth en modo prueba:** el permiso (refresh token) caduca en 7 días. [OAuth 2.0](https://developers.google.com/identity/protocols/oauth2)
9. **Límites de Google Calendar:** no crear más de 60 calendarios en poco tiempo (importa si Branché quiere un calendario por técnica: son 70). [Límites de uso de Calendar](https://knowledge.workspace.google.com/admin/calendar/avoid-calendar-use-limits)
10. **Un evento marcado «Disponible»** (`transparent`) no bloquea tiempo. Así dejamos las citas canceladas. [Recurso Events](https://developers.google.com/workspace/calendar/api/v3/reference/events)

**Inferencias (no confirmadas en la documentación)**
1. `calendar.events` sale como permiso **sensible** (no restringido) en la consola de Google. La página de scopes no lo marca; se ve al configurar la pantalla de permisos. Solo importa para el camino (b).
2. Con cuenta de servicio no hay pantalla de permisos de usuario, así que no aplica la revisión de OAuth. Google sí exime a cuentas de servicio que solo usan sus propios datos; aquí usamos calendarios compartidos, que es el uso normal de una cuenta de servicio.
3. Para la API de Calendar no hace falta dar de alta tarjeta en Google Cloud mientras no se pasen los topes.
4. Uso de Branché: unas 5 a 10 llamadas por cita (ver huecos, volver a checar, crear, verificar). Con 100 citas al día son ~1,000 llamadas: 0.1% del umbral gratuito. Costo esperado: **$0 MXN**.
5. Si el proyecto de Google Cloud se crea dentro de una organización de Workspace, la política de la organización puede bloquear la descarga de llaves. Con una cuenta Gmail normal no pasa.

---

## 2. Cómo se arma Branché

### Por sucursal o por técnica
El conector sabe hacer las dos. Se elige con dos preguntas a Branché: **¿la clienta pide técnica?** y **¿todas hacen todos los servicios?**

| | Un calendario por sucursal (10) | Un calendario por técnica (70) |
|---|---|---|
| Cómo cuenta el lugar | "Capacidad": cuántas citas caben a la vez (p. ej. 7 sillas). | Hay lugar si al menos una técnica que hace ese servicio está libre. |
| La recepción ve | Una agenda por sucursal, todo junto. | Una columna por técnica (en Google Calendar se ven lado a lado). |
| Ausencias | Evento de todo el día "Falta Fer" = ocupa un lugar ese día. | Evento "Descanso" en el calendario de esa técnica. |
| Ventaja | Rápido de montar. | La clienta puede pedir "con Lupita"; servicios que solo hacen algunas. |
| Ojo | No sabe quién lo hace (lo asigna la recepción). | Crear 70 calendarios: en dos días (límite de 60, dato 9). |

**Opinión:** arrancar **por sucursal con capacidad** y pasar a **por técnica** solo si Branché dice que la clienta elige técnica o que hay servicios de especialista.

### Cómo se calcula un hueco
1. **Horario de la sucursal:** L-V 10:00 a 20:00, sáb 9:00 a 14:00, dom cerrado, más días festivos. Cada sucursal puede tener su propio horario y hasta horario partido (comida).
2. **Duración del servicio:** sale de la lista de servicios (gelish 60 min, pedicure spa 90...). **El servicio tiene que terminar antes de cerrar**: un servicio de 90 min el sábado empieza a más tardar 12:30.
3. **Lo ocupado:** se pregunta a Google qué hay en esos calendarios (`freeBusy` por técnica; lista de citas cuando es por sucursal, porque hay que contar cuántas van a la vez).
4. Se ofrecen horarios cada 30 min. Se puede poner margen de limpieza entre citas y "no apartar para dentro de menos de 1 hora".

### Zona horaria
Todo se calcula en **America/Mexico_City** (hora de Guadalajara, UTC-6 todo el año). El conector convierte con la zona del negocio, así que si un cliente estuviera en Cancún o si vuelve el horario de verano, no hay que cambiar nada.

### Dos clientas pidiendo el mismo hueco
1. El bot **nunca aparta con lo que vio hace rato**: justo antes de crear, vuelve a checar ese horario en vivo.
2. Crea la cita y **vuelve a revisar**. Si otra cita entró al mismo tiempo y llegó primero, la nuestra se deshace sola y el bot le dice a la clienta "se acaba de ocupar" y le ofrece otros dos horarios.
3. Probado con un Google simulado: la recepción mete una cita en el mismo segundo; la del bot se borra y queda solo la de la recepción.

### Cómo la recepción ve y confirma
- La cita aparece en **amarillo** con el título **«Por confirmar · Manicure gelish · Ana»**. Adentro: nombre, WhatsApp, servicio, notas.
- Para confirmarla: **quitar «Por confirmar ·» del título** (y si quieren, cambiarle el color). El bot ya la reporta como confirmada.
- Si la clienta cancela por WhatsApp, la cita **no se borra**: queda en gris como «CANCELADA ·» y en «Disponible», así ya no ocupa el lugar y la recepción ve qué pasó.
- El bot **solo puede mover o cancelar citas que él apartó y del mismo número de WhatsApp**. Las que mete la recepción no las toca.

### Si llevan la agenda en libreta
Se la damos en Google Calendar:
1. El negocio crea (ellos, no nosotros) una cuenta de Google para la agenda, por ejemplo [correo omitido].
2. Ahí se crean 10 calendarios, uno por sucursal (o uno por técnica).
3. Cada calendario se comparte con el celular de la recepción de esa sucursal y con el correo de Cierra.
4. La recepción usa la app de Google Calendar en su celular o compu. Lo que antes anotaba en libreta, lo anota ahí.

Si usan **otro sistema de citas** (de los de salón de belleza), este conector no aplica tal cual: habría que ver si ese sistema tiene API. No se promete hasta revisarlo.

### Lo que hay que pedirle a Branché
1. ¿Qué usan hoy para la agenda?
2. ¿La clienta elige técnica?
3. Lista de servicios con su duración (y cuáles no hacen todas).
4. ¿Cuántas técnicas hay por sucursal y por turno?
5. Días festivos que cierran.

---

## 3. Las acciones nuevas para el contrato

Se suman a las 8 de `CONECTORES.md`. Las resuelve un sistema de **agenda** (hoy Google Calendar).

| Acción | Qué recibe | Qué regresa |
|---|---|---|
| `ver_huecos` | sucursal, servicio (o duración), desde, días (1 a 14), técnica opcional | por día, los tramos libres: "10:00 a 12:30, 16:00", "cerrado" o "sin lugar" |
| `apartar_cita` | sucursal, inicio (2026-10-12T10:00), servicio, nombre, teléfono, notas, técnica opcional | `cita_id`, fecha, hora, con quién, estado "por confirmar" |
| `buscar_citas` | teléfono (sucursal opcional) | próximas citas de esa clienta |
| `mover_cita` | cita_id, nuevo inicio, teléfono | nueva hora (vuelve a "por confirmar") |
| `cancelar_cita` | cita_id, motivo, teléfono | estado "cancelada" |

### Cómo las usa el bot
Son herramientas, igual que las de Aria en la demo. Conversación típica:
1. Clienta: "¿Tienen el sábado para gelish en Chapalita?" → `ver_huecos(Chapalita, gelish, desde sábado, 1 día)`.
2. Bot: "El sábado tengo 11:00, 11:30 o 12:00. ¿Cuál te late?"
3. Clienta: "11:30". Bot: "Va: Chapalita, sábado 17 a las 11:30, manicure gelish. ¿A nombre de quién?"
4. Clienta: "Ana". → `apartar_cita(...)`. Bot: "Listo Ana, quedó apartada. En un ratito te confirman de la sucursal."

### Reglas de prompt (ya escritas en el conector, `REGLAS_AGENDA`)
- Nunca ofrecer ni prometer una hora sin `ver_huecos` en esa misma plática.
- Sin sucursal o servicio, preguntarlo en una línea.
- Ofrecer 2 o 3 horarios, no la lista entera.
- Antes de apartar, repetir sucursal, día, hora y servicio y esperar un sí claro.
- Decir "apartada, te confirman", nunca "confirmada".
- Si se ocupó, disculparse en una línea y ofrecer otros dos.
- Para mover o cancelar, primero `buscar_citas` y confirmar cuál.
- Si Google falla, no insistir: la recepción le escribe, y se escala.

**El teléfono lo pone el servidor**, no el modelo: sale del número de WhatsApp de la conversación. Así una clienta no puede mover la cita de otra. En Instagram no hay teléfono: el bot se lo pide.

---

## 4. Pasos para Jorge (Google Cloud), cuando haya que probar en real

**Regla de secretos:** la llave es un archivo JSON. **Nunca se abre, se copia ni se pega en el chat.** Se guarda en una carpeta fuera del proyecto y yo solo uso la ruta.

1. Crea la carpeta `C:\Users\Monta\secretos\` (si no existe).
2. Entra a [console.cloud.google.com](https://console.cloud.google.com) con la cuenta de Cierra (no la personal). Arriba: **Seleccionar proyecto > Proyecto nuevo** > nombre `cierra-agenda` > Crear.
3. Menú > **APIs y servicios > Biblioteca** > busca **Google Calendar API** > **Habilitar**.
4. Menú > **IAM y administración > Cuentas de servicio** > **Crear cuenta de servicio** > nombre `cierra-agenda` > Crear y continuar > sin roles > Listo.
5. Entra a la cuenta que creaste > pestaña **Claves** > **Agregar clave > Crear clave nueva > JSON**. Se descarga un archivo.
6. **Mueve ese archivo** de Descargas a `C:\Users\Monta\secretos\cierra-agenda.json`. No lo abras ni lo mandes.
7. Copia el **correo** de la cuenta de servicio (sale en la lista, termina en `iam.gserviceaccount.com`). Ese sí se puede compartir, no es secreto.
8. En [Google Calendar](https://calendar.google.com): **Otros calendarios > + > Crear calendario** > "Prueba Cierra". En su **Configuración > Compartir con personas** > pega el correo del paso 7 > **Hacer cambios en eventos**.
9. En esa misma configuración, **Integrar el calendario > ID del calendario**: cópialo.
10. Me avisas "ya está la llave en secretos" y me pasas el ID del calendario (el ID no es secreto). Yo armo `bot-saas/prueba/.env.local` desde `.env.ejemplo` con la ruta y el ID, y corro la prueba en real.

Si la llave se llega a pegar en un chat por error: en el paso 5 se borra esa clave y se crea otra.

---

## 5. Qué falta para tenerlo en la plataforma real (bandeja)

**Estimación** (no medida; se mide con el primero):

Lo que ya existe en la bandeja y ayuda: la tabla `integraciones` (tipo, ajustes, `secreto_ref`) y los secretos cifrados en Vault (`contesta_guardar_secreto` / `contesta_leer_secreto`). Con cuenta de servicio, la llave es **una sola de Cierra** (variable de entorno del servidor) y por negocio solo se guardan los ajustes (sucursales, calendarios, horarios, servicios), que no son secretos.

Lo que falta:

| Trabajo | Estimación |
|---|---|
| Pasar el conector a TypeScript dentro de la bandeja y leer los ajustes de `integraciones` | 0.5 día |
| **El bot de clientes hoy no usa herramientas**: `generarSugerencia` (src/lib/bot.ts) hace una sola llamada y contesta en JSON. Hay que agregarle el ciclo de herramientas (como ya lo tiene Aria en `asistente.ts`), solo para negocios con agenda | 1.5 a 2 días |
| Cuando el bot está en modo "sugerencia" (el equipo aprueba antes de enviar), `apartar_cita` no debe correr al generar sino al enviar el mensaje, igual que el candado de Aria | 0.5 a 1 día |
| Teléfono desde la conversación (WhatsApp) y pedirlo en Instagram; reglas de agenda en el prompt del negocio | 0.5 día |
| Prueba con un calendario de prueba y luego piloto con 1 sucursal de Branché | 1 día |
| Pantalla para editar sucursales, servicios y horarios (al inicio se carga a mano, sin pantalla) | 1 a 2 días, opcional |

**Total: unos 4 a 5 días de trabajo** sin pantalla (6 a 7 con pantalla). En calendario, 1 a 2 semanas contando revisiones de Jorge y la respuesta de Branché.

---

## Parte técnica

### Archivos
- `prueba/lib/conectores/google-calendar.js`: el conector. Sin dependencias (fetch + `node:crypto`).
- `prueba/lib/conectores/probar-google-calendar.mjs`: prueba.
- `prueba/.env.ejemplo`: variables (vacías).

### Forma del conector
`accion(credenciales, entrada, ajustes)` → `{ resultado }` o `{ error }` (como `aria.js`). `ejecutarAgenda(cred, ajustes, nombre, entrada)` nunca lanza excepción. Exporta también `HERRAMIENTAS_AGENDA` (formato de herramientas de Claude), `REGLAS_AGENDA` y `AJUSTES_EJEMPLO`.

- `credenciales`: `{ client_email, private_key }` (cuenta de servicio) o `{ client_id, client_secret, refresh_token }` (OAuth).
- `ajustes`: `zona`, `paso_min`, `margen_min`, `anticipacion_min`, `dias_max`, `cerrados[]`, `horario` (`{ lun: ['10:00-20:00'], ..., dom: [] }`), `servicios` (`{ 'Manicure gelish': 60 }`), `sucursales[]` con `calendario` + `capacidad`, o con `tecnicas[]` (`nombre`, `calendario`, `servicios` opcional). Una sucursal puede traer su propio `horario`.

### Funciones puras (sin red, testeables)
`calcularHuecos`, `recursosLibres`, `concurrencia` (máximo de citas simultáneas en un intervalo, para el modo capacidad), `resumirHoras`, `localAUtc`, `isoLocal`, `leerInicio`, `firmarJwt`.

### Decisiones
- Disponibilidad por técnica con `freeBusy` (hasta 50 calendarios por llamada); por sucursal con `events.list` porque hay que contar simultáneas.
- Antes de crear o mover, se re-lee con `events.list` (exacto y permite excluir la propia cita al mover).
- Carrera: tras crear, si eventos creados **antes** que el nuestro ya llenan la capacidad, se borra el nuestro. Las dos partes aplican el mismo orden (`created`, luego `id`), así solo una se queda. Al mover, si pierde, la cita regresa a su hora original.
- Citas del bot marcadas con `extendedProperties.private` (`cierra=1`, `telefono`, `servicio`); `buscar_citas` filtra con `privateExtendedProperty=telefono=...`.
- Estado en el título: «Por confirmar ·», «CANCELADA ·», o nada (= confirmada). Colores: 5 amarillo, 8 gris.
- `sendUpdates=none` y sin invitados (dato 4).
- Errores 403/404 se traducen a "compártelo con el correo de Cierra"; 401 renueva el token; 429 reintenta con espera. La llave nunca aparece en un mensaje de error.

### Correr la prueba
```
cd bot-saas/prueba
node lib/conectores/probar-google-calendar.mjs                                   # (a) sin credenciales
node --env-file=.env.local lib/conectores/probar-google-calendar.mjs             # (b) huecos reales, solo lectura
node --env-file=.env.local lib/conectores/probar-google-calendar.mjs --escribir  # (b) + aparta, mueve y cancela una cita de prueba
```

### Resultado de la prueba sin credenciales (7 oct 2026)
48 comprobaciones pasan. Semana del lunes 12 de octubre, 3 técnicas con citas, "ahora" = lunes 11:10 con 1 h de anticipación:

| Día | 60 min | 90 min |
|---|---|---|
| lunes 12 | 13:30 a 19:00 | 13:30 a 18:30 |
| martes 13 | 16:00 a 19:00 | 16:00 a 18:30 |
| miércoles 14 | 10:00 a 19:00 | 10:00 a 18:30 |
| sábado 17 | 11:00 a 13:00 | 11:00 a 12:30 |
| domingo 18 | cerrado | cerrado |

También pasan: capacidad 2 (citas en cadena no cuentan como 3), margen de limpieza, día festivo, "muy pronto", "fuera de horario", zona -06:00, firma JWT verificada con una llave desechable, y con un Google simulado: apartar, segunda técnica, lleno, carrera de dos citas, buscar por teléfono con +52, no tocar la cita de otro número, mover, cancelar (queda gris y libera el lugar) y calendario no compartido.
