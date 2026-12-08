# Plataforma Contesta · de un negocio a todos (plan vivo, 23 sep 2026)

Decisiones de Jorge (23 sep): WhatsApp + Instagram (TikTok por evaluar);
conectarse a lo que use cada cliente (Shopify, Tienda Nube, CRMs, sistemas
propios); altas de 1 cliente por semana con capacidad para 20-50+; DAJO se muda
como cliente #1. Primer cliente externo: Blofis (ver memoria contesta-cliente-blofis).

Base de código: `dajo-bot/bandeja` (Next.js 16 + Supabase). Alta de números:
`bot-saas/conectar` (contesta-conectar.vercel.app, tablas saas_clientes/saas_intentos).

## Diagnóstico (auditoría del 23 sep)
Todo asume un negocio: los webhooks no leen `phone_number_id` ni `entry.id`;
clientes únicos por `wa_id`/`ig_id` en toda la base; la bandeja lista TODAS las
conversaciones; `config` es global (interruptores del bot, promos, acciones de
Aria); una sola contraseña; el prompt del bot se arma de archivos y se guarda en
memoria del servidor; Shopify/Skydropx/Asana con una sola llave cada uno.

## Fases
| # | Qué | Para qué | Estado |
|---|---|---|---|
| 1 | Cimientos: tablas `negocios`, `canales`, `conocimiento`, `integraciones`, `miembros`, `uso_ia`; todo lo actual marcado como DAJO; secretos por negocio en Vault | Que exista "de quién es cada cosa" sin romper DAJO | ✅ En vivo (23 sep) |
| 2 | Enrutador: cada mensaje entra al negocio dueño del número; bot y conocimiento por negocio desde la base; clientes únicos por negocio; interruptores y tope de gasto por negocio; registro de gasto de IA | Que Blofis pueda entrar sin mezclarse con DAJO | ✅ En vivo (23 sep): enrutador WA/IG, cerebro por negocio, gasto y tope, respuestas manuales con la llave del negocio, bandeja con la marca del negocio |
| 3 | Equipo y acceso: usuario por persona (correo), roles, cada quien ve solo su negocio, bitácora | Quitar la contraseña compartida; vender "cada quien ve lo suyo" | ✅ En vivo: cuentas por persona, 2FA para operadores, contraseña compartida retirada (24 sep), ¿olvidaste tu contraseña? |
| 4 | Alta de un cliente de punta a punta: conectar número (Meta) → token a Vault → canal → cargar catálogo y preguntas → modo práctica → encender | 1 cliente por semana sin programar | ✅ Alta con Meta funciona (24 sep), 4 situaciones de número, PIN, varios números. Falta: portafolio Contesta verificado (ventana dice "Dajo Joyería") |
| 5 | Conectores: Shopify, Tienda Nube, Google Sheets, API propia, CSV; arIA con herramientas por conector | "Nos adaptamos a lo que uses" | Catálogo en Contesta > Ajustes desde Shopify, WooCommerce, Google Sheets o CSV (24 sep, lib/catalogo.ts). Falta: Tienda Nube (pide app), pedidos/inventario en vivo, arIA por conector |
| 6 | Operación: panel de Jorge (clientes, gasto, salud), reportes semanales para cada cliente, cobro | Poder atender 20-50 | Hub Contesta en vivo (Hoy/Clientes/Ingresos/Gastos, planes, prueba, plantillas, números, 2FA). Reporte semanal: se arma y se copia a mano. Falta: cobro (en pausa) |
| 7 | DAJO se muda completo, se apaga lo viejo | Una sola plataforma | Migración 006 (candado de negocio: sin default DAJO, mensajes heredan el negocio de su conversación) probada con rollback 4/4; **falta OK de Jorge para aplicarla**. DAJO ya vive en la misma app |

## Reglas para quien trabaje aquí
- DAJO en vivo no se puede romper: cambios aditivos primero, luego código, y el
  default de `negocio_id` = DAJO se quita solo cuando todo el código pase el negocio.
- Otra sesión edita la bandeja (Aria/pedidos). El trabajo multinegocio va en una
  copia aparte (git worktree `bandeja-multinegocio`, rama `multinegocio`) y se une con cuidado.
- Tokens de clientes: nunca en columnas de texto (saas_clientes.token hoy lo hace: mover a Vault).
