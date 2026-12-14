---
title: "Lección 6 - MCP y Playwright"
description: "Configura el servidor MCP de Playwright y úsalo para comprobar la funcionalidad en un navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El Model Context Protocol (MCP) permite a Copilot CLI utilizar herramientas externas. En esta lección configurarás Playwright MCP y lo usarás para explorar el comportamiento de la funcionalidad de filtrado en un navegador.

1. Abre la configuración de MCP disponible en Copilot CLI.
2. Añade el servidor de Playwright y autoriza su uso.
3. Pide al agente que abra el sitio, pruebe los filtros y capture el resultado.
4. Compara el comportamiento observado con los criterios de la incidencia.

> [!WARNING]
> Asegúrate de que las pruebas utilizan el servidor del worktree actual y no un servidor iniciado en una lección anterior.

## Resumen y siguientes pasos

Has comprobado la funcionalidad con MCP y Playwright. A continuación, crearás un agente QA.

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
