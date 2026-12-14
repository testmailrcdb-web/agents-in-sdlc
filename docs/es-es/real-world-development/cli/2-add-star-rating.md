---
title: "Lección 2 - Añadir valoraciones por estrellas: una mejora rápida"
description: "Usa Copilot CLI para realizar un cambio pequeño en las tarjetas de juegos, revisarlo en un navegador reenviado y fusionarlo como tu primera solicitud de cambios."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ahora que has instalado Copilot CLI y probado una conversación, puedes realizar el primer cambio en el proyecto. Mantendrás el cambio pequeño: los juegos ya tienen una valoración en los datos, pero las tarjetas de la página principal todavía no la muestran. Pedirás al agente que la muestre, revisarás el cambio y lo fusionarás como tu primera solicitud de cambios.

En esta lección:

- iniciarás una conversación específica de Copilot en una rama de funcionalidad;
- pedirás al agente que realice un cambio pequeño;
- revisarás el cambio con `/diff`;
- ejecutarás la aplicación para comprobar el cambio en un navegador reenviado;
- abrirás y fusionarás tu primera solicitud de cambios.

## Escenario

Cada juego de Tailspin Toys puede tener una valoración por estrellas, que ya aparece en su página de detalles. Las tarjetas de la página principal solo muestran el título, la categoría, el editor y la descripción. Como ejercicio inicial, pedirás al agente que muestre la valoración existente en cada tarjeta.

## Iniciar una conversación y solicitar el cambio

1. Vuelve a tu Codespace y abre la terminal.
2. Si el terminal no está abierto, usa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Inicia Copilot con `copilot --yolo`.
4. Inicia una sesión nueva con `/new` y pulsa <kbd>Enter</kbd>.
5. Usa esta petición:

```plaintext
Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
```

## Revisar el diff

Todas las modificaciones generadas por IA deben revisarse antes de fusionarse. Introduce `/diff` y examina cada archivo cambiado. Confirma que la tarjeta muestra la valoración numérica cuando existe y `No rating yet` cuando `starRating` es `null`. Comprueba las pruebas y los resultados de las comprobaciones.

> [!NOTE]
> Copilot es una herramienta probabilística; el código exacto puede variar. Revisa el comportamiento en vez de esperar una implementación concreta.

## Comprobar los cambios

Pide a Copilot que inicie la aplicación y comprueba la interfaz en el navegador. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**. Confirma que las tarjetas muestran las valoraciones sobre cinco y pide a Copilot que detenga el servidor.

## Abrir y fusionar la primera solicitud de cambios

1. Pide al agente predeterminado que confirme el cambio.
2. Ejecuta `/pr create`.
3. Abre la solicitud de cambios, revisa los archivos y las comprobaciones y selecciona **Merge pull request**.
4. Vuelve a tu Codespace y termina Copilot CLI con `/exit`.
5. Actualiza `main`:

```bash
git checkout main
git pull
```

## Resumen y siguientes pasos

Has realizado tu primer cambio con GitHub Copilot CLI y lo has revisado y fusionado. A continuación, continuarás con la incidencia de filtrado y usarás los modos **Plan** y **Autopilot**.

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
