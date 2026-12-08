---
name: feedback-cierra-video-recorrido
description: "Jorge 21 oct sobre el motion «recorrido» de Cierra (estilo Leadsales): más resultados al final, versiones por público, sin «Cada quien lo suyo»; desde 27 oct NO se menciona el IVA"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 474f4fb2-f2dd-4da0-b194-ff30953bf2a5
  modified: 2026-10-22T05:05:54.077Z
---

Sobre videos/cierra-recorrido (14.5 s, 7 escenas, 16 oct):
- Al final mostrar más **resultados** (no solo un contador).
- Hacer versiones para **diferentes públicos** (consultorios, tiendas, etc.), no un solo video genérico.
- «Cada quien lo suyo» **suena raro** y la asignación a equipo **no es para todos** (solo planes con equipo): sacarla del video general.
- Precio (cambió el **27 oct 2026**, Jorge: «no pongamos IVA incluido, se asume que lo lleva, cobramos digital»): **NO se menciona el IVA en ningún lado** («IVA incluido», «ya con IVA», «+ IVA», «con IVA»). Los precios ya lo incluyen y se escriben solos: «$1,490 MXN al mes». Si hace falta un remate: «Sin contrato» o «Sin sorpresas». El bot «Pregúntale a Cierra» no habla de impuestos por su cuenta; si le preguntan, dice que el precio es final. Aplica a todo el copy de Cierra (carruseles, landing, videos, COPY.txt). La regla vieja del 21 oct («IVA incluido», no «ya con IVA») quedó sin efecto.

**Why:** el video debe vender resultados al público específico; lo que no aplica a la mayoría distrae.
**How to apply:** al retomar el video y en cualquier copy de Cierra. Relacionado: [[contesta-plataforma]], [[servicios-digitales]].

**27 oct: v2 hecha** (renders/cierra-recorrido-{consultorios,tiendas}-{9x16,4x5}.mp4 de 15.8 s y -precio-* de 9.2 s; v1 en renders/v1/). Plantilla única src/template.html + src/versiones/*.json, `node src/build.mjs` (bloquea IVA, —, «Cada quien», Valeria). Resultados al final (consultorios 3+2+1=6; tiendas 198+16=214, 23 pedidos $29,670 MXN, ilustrativos) + escena «Dato real» con cifras medidas. Foto real del tenis con Higgsfield (0.25 créditos). Sin audio. Pendiente: que Jorge elija.

**28 oct: v3 premium** (Jorge: emojis «pobretón», «como si no fuera iOS»; le gusta el texto): cero emojis (íconos de línea en src/icons.mjs; build.mjs falla con cualquier emoji y bloquea Instagram, agenda/calendario, recordatorio, liga de pago), iPhone con Dynamic Island, aviso de vidrio esmerilado, Inter local, burbujas del bot cochinilla. Nueva versión **equipo** (15.7 s, «Casa Nogal», tablero + asignar + «Lo prometido no se olvida», cierre «Para equipos: desde $4,900 MXN al mes») para vender Crece/Equipo. v2 archivada en src/v2/ y renders/v2/. Regla: en material de Cierra, nada de emojis de color: íconos tipo iOS.

**2 nov: los videos de Cierra llevan audio con voz de PERSONA** (Jorge; ya rechazó voces TTS en DAJO, y Cierra no usa clones de DAJO). Guion del 1 en videos/cierra-recorrido/GUION_VOZ_consultorios.txt; se entrega uno a la vez; el video se acomoda a la voz, sin acelerar.
**2 nov: consultorios con la voz de Jorge** (voz/voz_consultorios_original.ogg, limpia sin IA en assets/voz/, -16 LUFS): versión src/versiones/consultorios-voz.json, 4 escenas retimadas a la voz, render renders/cierra-recorrido-consultorios-voz-9x16.mp4 (15.8 s). 4:5 hasta su OK. Dudosa la palabra «te lo pasa» (whisper oye «pasan» sin pista).

**2 nov (noche): Jorge oyó su voz limpia: «se escucha muy raro, no está el tono que esperaba».** Prueba voz/PRUEBA_VOCES_cierra.mp4 (1 su voz limpia, 2 seed_audio con su audio de referencia, 3 Julian, 4 Andre y 5 Leo con elevenlabs, 6 Mark con minimax). **Comprobado:** seed_audio + audio_references repite la grabación aunque cambie el texto (3 de 3 tomas): mejora el timbre si acaso, no el tono. create_voice falla: «Voice limit reached» (3 elementos ocupados por DAJO y Bervela; no los borré). Whisper oye «Sierra» en 5 y 6 y «prueba los» en 3, 4 y 5. Pendiente: que Jorge elija; hasta entonces no renderizar.

**2 nov (noche): Jorge regrabó con grabadora y guion con intención** (voz/voz_consultorios_v2_original.m4a; una sola toma; 127 kbps, sin saturar). Tratamiento mínimo sin quitar ruido, sin recortar pausas internas, -16.5 LUFS. Video consultorios-voz 19.4 s, cierre con el precio primero y cada dato entrando cuando se dice. Whisper oye «te escribió» donde el guion dice «te escribe»: decide él. Pendiente su OK para sacar 4:5.

**2 nov (noche): voz elegida = clon «Cierra voz Jorge» 9bfa4fe8… + elevenlabs (Jorge: «me gusta la voz 1», «la voz 2 es buena»).** Forma `…` + MAYÚSCULA + cierre. «¡Pruébalo SIETE días gratis!» se dice «prueba los» en 3 de 4: usar «¡Pruébalo gratis, SIETE días!». «Cierra les contesta» sale «Ciérrales»: usar «Cierra contesta». Calendar ya permitido en pantalla (agenda en vivo); escena nueva `calendario` en build.mjs. Versiones `<publico>-voz`: consultorios, dentistas, esteticas, tiendas, pastelerias (9x16 y 4x5 en renders/, cada una liga a su landing). `corte: true` = corte seco en la misma plática.
