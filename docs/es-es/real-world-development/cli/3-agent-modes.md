---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Explora los modos Plan y Autopilot para desarrollar una funcionalidad a partir de una incidencia y validar su resultado."
authors:
  - geektrainer
lastUpdated: 2026-10-05
---

Los cambios amplios requieren un proceso sólido. En esta lección partirás de una incidencia de GitHub, acordarás el enfoque con el modo **Plan**, implementarlo con **Autopilot** y revisar el código generado.

En esta lección:

- iniciarás una sesión de agente desde una incidencia;
- crearás y aprobarás un plan;
- implementarás la funcionalidad;
- revisarás el código y las comprobaciones;
- validarás manualmente el resultado.

## Escenario

El catálogo de Tailspin Toys necesita filtros por categoría y editor. La incidencia describe la funcionalidad, pero debes acordar detalles como las combinaciones de filtros antes de programar.

## Planificar la funcionalidad

Confirma que la solicitud de valoraciones por estrellas está fusionada y que tu rama `main` local está actualizada. Inicia Copilot CLI en una sesión nueva y adjunta la incidencia. Selecciona el modo **Plan** y usa esta petición:

```plaintext
Build this feature.
```

Revisa el plan con los criterios de aceptación. Comprueba que incluye filtros por categoría y editor, controles accesibles, cambios de acceso a datos y pruebas. Solicita cambios antes de aprobarlo.

## Implementar con Autopilot

Al aprobar el plan, cambia a **Autopilot**. Copilot puede escribir código, ejecutar pruebas e iterar sin esperar una indicación en cada paso. Supervisa el proceso y conserva tu autoridad para detener o corregir el trabajo.

## Revisar y comprobar

1. Revisa los cambios generados con `/diff`.
2. Compara el resultado con la incidencia y los criterios acordados.
3. Ejecuta las comprobaciones disponibles y no des por superada una comprobación omitida.
4. Corrige los fallos y repite las comprobaciones afectadas.

## Resumen y siguientes pasos

Has utilizado los modos de agente para planificar, implementar y revisar una funcionalidad. A continuación, configurarás instrucciones personalizadas para que el código siga las prácticas del proyecto.

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
