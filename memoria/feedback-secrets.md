---
name: feedback-secrets
description: Cómo manejar API keys y secretos con Jorge (no-developer)
metadata: 
  node_type: memory
  type: feedback
  originSessionId: aa798460-dc[teléfono omitido]-5a84a9b9b6fc
---

Jorge no es developer y no diferencia automáticamente entre lugares seguros e inseguros para pegar secretos (API keys, tokens, contraseñas).

**Why:** En la sesión del 2026-05-18 pegó su Anthropic API key directamente en el chat. Sin hábito de manejo de secrets — espera que las herramientas "sepan" qué hacer con ellas.

**How to apply:**
- ANTES de pedirle credenciales/keys, créale primero el archivo `.env` o equivalente y dile **exactamente** dónde pegarlas (NO en el chat).
- Si llega a pegar un secret en el chat, **detente y aliértalo inmediatamente**: explica claro que el chat queda registrado, dile que revoque/regenere, y dale el paso exacto de cómo.
- Cuando construyas apps para él, asume desde el día 1 que necesita `.env.ejemplo`, `.gitignore` con `.env`, y un README/instrucción de "pega aquí, no en el chat".
- Misma regla aplica a: contraseñas de Shopify, tokens de Vercel, credenciales de Google, Meta access tokens, etc.

2026-10-07: volvió a pegar una llave (Anthropic, para Forma) aunque se le pidió archivo. Se usó de inmediato vía `vercel env add` y se le pidió regenerarla. Siempre: usarla, no repetirla, pedir rotación.
