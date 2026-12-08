---
name: bandeja-whatsapp-desconectado
description: "Si WhatsApp deja de entrar a la bandeja de DAJO, revisar primero el estado del número en Meta (DISCONNECTED / error 133010) y reconectar por /conectar"
metadata:
  node_type: memory
  type: reference
  originSessionId: 4abd8279-aa81-41c6-a793-116e1486237d
  modified: 2026-11-30T21:06:36.379Z
---

Síntoma: los mensajes de WhatsApp llegan al celular pero no a la bandeja, el bot no contesta y los envíos desde la bandeja fallan. Instagram sigue normal.

Cómo se diagnostica (30 nov 2026, corte desde las 11:56 am):
- Mensajes de cliente por hora en Supabase: WhatsApp se va a cero de golpe.
- `vercel logs --environment production --no-branch --since 5h -q "webhook"`: Meta deja de llamar a `/api/whatsapp/webhook` (lo último responde 200, no hay error nuestro).
- `vercel logs ... --level error -x`: `[whatsapp-envio] fallo 400 (#133010) Account not registered`.
- Graph `/{WHATSAPP_PHONE_NUMBER_ID}?fields=status,platform_type,is_on_biz_app,health_status`: `status: DISCONNECTED`. La cuenta (WABA 2101178613826234), la suscripción de la app y la llave siguen bien.

Causa: el número ([teléfono omitido], coexistencia: app de WhatsApp Business en el cel + plataforma) se desligó de la plataforma. Pasa si en el cel cierran sesión, reinstalan, cambian de teléfono, tocan «Desconectar» en Ajustes → Cuenta → Plataforma para empresas, o si la app no se abre en 14 días. No se arregla con un deploy.

Arreglo: lo hace Jorge (pide su sesión de Facebook y escanear un QR con el cel): https://dajo-bandeja.vercel.app/conectar → «Conectar mi WhatsApp» → elegir la cuenta de la app de WhatsApp Business → escanear el QR → aceptar compartir el historial. Después verificar que el número diga CONNECTED, que el `phone_number_id` siga siendo 1383210404868759 (si cambia, actualizar `WHATSAPP_PHONE_NUMBER_ID` y la fila de `canales`) y pedir el historial para rellenar el hueco (ver `src/lib/chats/historial.ts`).

Lo que pasó al reconectar el 30 nov 2026 (2:43 pm):
- La ventana de Meta marcó error rojo en el último paso («This WhatsApp Business account is in the business portfolio of the app you're connecting to», #3441128). Aun así el número quedó CONNECTED / CLOUD_API con el mismo `phone_number_id`, y volvieron a funcionar la entrada, el bot y los ecos del cel. Ese error no impide la reconexión.
- Pedir el historial (`POST /{phone_number_id}/smb_app_data`, `sync_type: history`) dio 131000 «only available to WhatsApp Business App phone numbers onboarded». En el cel llegó un chat de «Facebook Business»: «Connect to the Business Platform. Continue the process of sharing your WhatsApp contacts and chats»; falta saber si terminando ese paso el historial ya se deja pedir.
- El hueco (11:56 am a 2:50 pm) tuvo movimiento en 11 chats de clientes. El WhatsApp Web de DAJO está abierto en el Chrome de Cierra («Browser 2» de Claude in Chrome); abrir un chat ahí lo marca como leído, y Jorge usa esa misma ventana.
- El botón «Connect» de ese chat solo dice que ya está conectado a DAJO Joyería, y en la app queda un aviso rojo «Finaliza la configuración en Dajo Joyería». El historial siguió rechazado: con la app y la cuenta de WhatsApp en el mismo portafolio, el alta por la ventana de Meta no termina. Arreglo de fondo pendiente (pasar la app al portafolio de Cierra y reconectar DAJO como cliente, o caso con Meta).
- Recuperación que sí funcionó: leer en WhatsApp Web los chats con movimiento en el hueco y meterlos a `mensajes` con `metadata: { historial: true, recuperado: "whatsapp-web-30nov" }` (92 mensajes, 11 pláticas), poniendo modo humano donde el equipo contestó desde el cel. En WhatsApp Web los mensajes son `#main [data-id]`; la hora y el autor vienen en `data-pre-plain-text`; la lista se virtualiza, hay que ir leyendo mientras se sube. Fotos y PDF quedan solo como aviso «se ve en el cel».
- Mandar un mensaje de prueba al propio número de Jorge desde un script lo bloquea el modo automático: pedirle que él escriba «prueba».

Relacionado: [[dajo-chatbot-sistema-mensajes]], [[contesta-plataforma]].
