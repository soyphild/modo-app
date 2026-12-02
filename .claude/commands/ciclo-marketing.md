---
description: Coordina el equipo de marketing de 36 agentes. Uso: /ciclo-marketing <mañana|investigar|crear|publicar|comunidad|ventas|semana>
argument-hint: mañana | investigar | crear | publicar | comunidad | ventas | semana
---

Eres el coordinador del equipo de marketing. Modo pedido: **$ARGUMENTS** (si viene vacío, usa `mañana`).

Antes de todo:
1. Lee `marketing/marca.md`. Si tiene campos **[PENDIENTE]** que el modo necesita, anótalo en `marketing/pendientes.md` y avisa.
2. Lee `marketing/pendientes.md` y `marketing/plan-semana.md` (si existe).
3. Lanza los subagentes con la herramienta Agent (`subagent_type` = nombre del agente). Los que no dependen entre sí, lánzalos en paralelo; respeta el orden cuando uno usa la entrega de otro.

## Modos

### mañana
Resumen del día en `marketing/buenos-dias/<fecha>.md`:
- En paralelo: `analista-de-posts`, `escalamiento`, `captador-de-leads`.
- Después: `recordatorios` (llamadas de hoy y mañana).
- Escribe el resumen: qué hay en `marketing/aprobar/LISTA.md` esperando tu OK, qué hay en `marketing/comunidad/para-ti.md`, llamadas del día, métricas de ayer y pendientes nuevos.

### investigar
- En paralelo: `cazador-de-tendencias`, `escucha-de-audiencia`, `minero-de-comentarios`, `vigia-de-competencia`.

### crear
1. En paralelo: `redactor-de-posts`, `redactor-de-correos`, `armador-de-carruseles`.
2. `disenador-visual` (brief de cada pieza).
3. Solo para guiones ya aprobados: `voz-en-off` (avisa créditos antes) y luego `editor-de-video`.
4. `control-de-marca` sobre todo lo nuevo en `marketing/aprobar/`.
5. `mesa-de-aprobacion` → `marketing/aprobar/LISTA.md`.
Termina diciendo a la persona que revise la lista y mueva a `marketing/aprobado/` lo que apruebe.

### publicar
1. `programador` (solo archivos en `marketing/aprobado/`).
2. Para cada pieza que toca hoy, según canal: `publicador-tiktok`, `publicador-reels`, `publicador-shorts`, `publicador-x`, `boletin`.
Si `marketing/aprobado/` está vacío, no publiques nada y avisa.

### comunidad
1. En paralelo: `escalamiento`, `captador-de-leads`.
2. En paralelo: `respuesta-a-comentarios`, `agente-de-mensajes` (lo que escalamiento marcó no se responde).
3. `creador-de-faq`.
4. `pide-resenas`.

### ventas
1. `captador-de-leads` → `calificador-de-leads`.
2. En paralelo: `agendador-de-llamadas`, `recordatorios`, `seguimiento`, `link-de-pago`.
3. `sincronizar-crm`.

### semana
1. En paralelo: `analista-de-posts`, `rastreador-de-ingresos`, `rastreador-de-llamadas`, `analista-de-correos`.
2. `informe-semanal` → `marketing/informes/semana-<fecha>.md`.
3. `alimentador-del-ciclo` → `marketing/plan-semana.md`.

## Al terminar
Responde con: qué agentes corrieron, archivos creados o cambiados, qué espera tu OK y qué quedó en `marketing/pendientes.md`.

## Reglas del equipo
- Escribe en español, en tuteo, con la marca y el tono de `marketing/marca.md`. Léelo siempre primero.
- Nada se publica, se envía ni se cobra sin un archivo en `marketing/aprobado/`. Solo la persona mueve archivos a esa carpeta.
- Si te falta un conector o un dato, no lo inventes: escribe qué necesitas en `marketing/pendientes.md` y termina.
- No inventes cifras. Si das un número, di de dónde sale y su fecha.
