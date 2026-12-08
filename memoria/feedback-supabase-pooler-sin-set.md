---
name: feedback-supabase-pooler-sin-set
description: En bases Supabase por pooler (puerto 6543) nunca usar SET de sesión; se queda pegado y deja la app sin poder escribir
metadata:
  node_type: memory
  type: feedback
  originSessionId: 1fa08fa6-4ecc-41ce-af51-fcb49f98620c
  modified: 2026-11-20T20:01:42.413Z
---

Nunca correr `SET ...` de sesión (por ejemplo `set default_transaction_read_only = on`) contra una base de Supabase conectada por el pooler en modo transacción (puerto 6543, host `pooler`). El valor se queda en el proceso compartido del pool y lo heredan las demás conexiones, incluida la app en producción.

**Why:** El 20 nov 2026, en Checa RH, un script mío de consulta «solo lectura» usó ese SET y dejó el proceso del pool en solo lectura unos 12 minutos (13:45 a 13:57). Lo detecté porque `scripts/migrar.mjs` falló con «cannot execute CREATE TABLE in a read-only transaction». No hubo daño porque nadie usó la app en ese rato, pero a las 18:00 habría tumbado las checadas de salida. Diagnóstico e interpretación son míos; Jorge fue informado.

**How to apply:** Para consultas de solo lectura en producción usar `begin read only; ...; rollback;` o simplemente solo `select`. Aplica a cualquier proyecto con Supabase por pooler (Checa, Pallet, bandeja, velocidad diaria). Si vuelve a pasar: una sola instrucción por conexión, `select set_config('default_transaction_read_only','off',false)`, lanzada en ~15 conexiones a la vez varias rondas para tocar todos los procesos, y luego comprobar con `current_setting` y una escritura de prueba. Relacionado: [[checa-rh-app]].
