---
title: "Lección 9 - Herramientas avanzadas de Copilot CLI"
description: "Explora comandos para gestionar el contexto, cambiar de modelo, compartir sesiones y delegar trabajo en paralelo."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI incluye comandos barra que permiten gestionar conversaciones, compartir sesiones y delegar trabajo.

En esta lección:

- usarás `/context` y `/compact` para gestionar el contexto;
- utilizarás `/model` para elegir un modelo;
- aprenderás a compartir una sesión;
- explorarás opciones opcionales de paralelismo, worktrees y delegación.

## Gestionar el contexto

1. Introduce `/context` y revisa el uso de tokens y cómo se divide el contexto.
2. Introduce `/compact` para resumir la conversación.
3. Introduce `/context` de nuevo y compara el resultado.

> [!NOTE]
> Usa `/clear` o `/new` al cambiar a una tarea distinta y quieras comenzar una conversación nueva.

## Elegir el modelo

Introduce `/model`, explora los modelos disponibles y conserva el actual o selecciona otro.

## Compartir una sesión

Usa `/share` para exportar una sesión a Markdown o HTML, crear un enlace compartible o publicar un gist. Revisa el contenido antes de enviarlo o publicarlo. Las exportaciones pueden incluir indicaciones, respuestas y detalles del proyecto.

## Opciones avanzadas

- `/fleet` divide subtareas independientes entre subagentes.
- `/worktree` crea un worktree aislado para una tarea independiente.
- `/delegate` envía una tarea al agente en la nube de forma asincrónica.

Estas opciones pueden crear trabajo adicional. Empieza con una tarea bien definida y revisa el resultado mediante tu flujo habitual.

## Resumen y siguientes pasos

Has explorado herramientas adicionales de Copilot CLI para gestionar el contexto, compartir sesiones y delegar trabajo. A continuación, repasarás lo aprendido.

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
