# Cómo subir Engrana (y quién puede)

**8 oct 2026: V28 PUBLICADA (sha `26187ace…`); el artifact sigue en V26.** Comandos para la terminal de Jorge: PowerShell 5.1, sin `&&`, y con ruta completa en cada bloque. Antes: (video en bucle de Beto, espera OK de Jorge). Si la aprueba: `copy landing-engrana_v28.html landing-engrana.html` desde `bot-saas`, luego `node engrana/construir.mjs`, y sigue con los pasos de abajo. Los videos ya están en `engrana/video/beto-loop-*`. Detalle: `director/entregas/iteracion-landing-engrana_2026-10-08.md`.

**Estado al 2 oct 2026:** la **V27** ya está publicada en Vercel (subida en sesión en vivo con Jorge; `https://engrana-chi.vercel.app/` sirve sha256 `8a723ac8…`, igual al `engrana/index.html` local). Respaldo de la V26 que estaba viva: `bot-saas/respaldos/engrana_vivo_2026-10-02_antes_v26.html`. El artifact 🧩 sigue en V26 (v34); su liga de compartir enseña una versión fijada de todos modos, así que la liga para mandar es la de Vercel.

## Quién puede subirla

Los loops programados **no pueden**: el filtro de permisos del modo automático niega `vercel deploy --prod` como "Production Deploy". Pasó el 15 sep, el 29 sep y el 1 oct. Solo pasó una vez, el 17 sep.

La puede subir:
1. **Jorge**, desde una terminal propia (2 minutos), o
2. **una sesión en vivo con Jorge presente** que apruebe el permiso cuando aparezca, o
3. cualquier loop, si Jorge agrega la regla de permiso acotada a esta carpeta (ver abajo).

## Los pasos (en este orden, las copias se suben juntas)

1. En una terminal:
   ```
   cd C:\Users\Monta\dajo-dev\bot-saas\engrana
   vercel deploy --prod --yes
   ```
2. Comprobar que el sitio sirve lo mismo que el archivo local: `curl -s https://engrana-chi.vercel.app/ | sha256sum` tiene que dar `8a723ac8…`.
3. Republicar el artifact 🧩 https://claude.ai/code/artifact/fd0c3b2c-324a-445e-842f-392a7e259c24 con `bot-saas/landing-engrana.html` (primero se lee la versión viva).

## Si Jorge quiere que los loops lo hagan solos

Hay que agregar en su configuración de Claude Code una regla de permiso **acotada a esta carpeta y a este comando** (no `vercel *` en general). Es decisión suya porque es un permiso de publicar en producción.
