---
title: "Lección 12 - Publicar el sitio con GitHub Pages"
description: "Usa la aplicación de GitHub Copilot para configurar un flujo de Pages, revisar su solicitud de cambios y comprobar el Space Quiz publicado."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Da al Space Quiz un hogar público publicándolo con GitHub Pages. Copilot puede preparar el flujo de trabajo y orientar la publicación, pero tú eres responsable de revisar los cambios y confirmar que el sitio esté activo.

En esta lección:

- pedirás a Copilot que configure una publicación en GitHub Pages;
- revisarás el flujo de trabajo y la solicitud de cambios antes de fusionarla;
- seguirás la publicación y comprobarás el sitio publicado.

## Escenario

El Space Quiz ya está en un repositorio de GitHub, pero sus usuarios todavía necesitan una forma sencilla de probarlo. Publicar el sitio de un único archivo con GitHub Pages lo hará disponible desde una URL pública sin añadir un servidor ni una dependencia de ejecución.

## Pide a Copilot que prepare la publicación

> [!WARNING]
> Crear una solicitud de cambios puede confirmar y enviar código. Revisa la configuración de aprobaciones y el repositorio de destino antes de enviar esta petición. Con **Aprobar todo**, no esperes una confirmación independiente.

En la sesión de la aplicación de Copilot para `space-quiz`, envía esta petición:

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## Revisa el flujo de trabajo y la solicitud de cambios

1. Confirma que el README solo se añade si el repositorio aún no tiene uno.
2. Revisa los cambios de la solicitud de cambios, incluidos los pasos de compilación y publicación del flujo de trabajo, los desencadenantes y los permisos.
3. Confirma que el flujo de trabajo se publica desde la rama predeterminada, no desde una solicitud de cambios sin fusionar.
4. Solicita las correcciones necesarias y revisa el diff actualizado. Espera a que superen las comprobaciones requeridas antes de autorizar la fusión.

## Autoriza la fusión y la publicación

> [!WARNING]
> La petición siguiente autoriza al agente a fusionar la solicitud de cambios revisada, cambiar la configuración de Pages del repositorio y publicar el sitio. Envíala solo después de completar la revisión y confirmar el repositorio y la solicitud de cambios. La configuración de aprobaciones puede permitir estas acciones sin otra confirmación.

Reemplaza `<PR_NUMBER>` por el número de la solicitud de cambios revisada y envía esta petición independiente:

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![Diagrama de tres etapas: una solicitud de cambios fusionada de space-quiz; una ejecución correcta de GitHub Actions para implementar el sitio web con los pasos Compilar el sitio web, Cargar artefacto e Implementar en Pages; y el Space Quiz activo en yourname.github.io/space-quiz/.](../../../_images/first-steps-app-pages-deploy.svg)

## Comprueba la publicación

1. Sigue la ejecución de publicación de GitHub Actions hasta que termine correctamente.
2. Abre la URL indicada y confirma que se carga el Space Quiz.

Si el agente no puede activar Pages ni fusionar la solicitud de cambios, sigue las instrucciones específicas que te proporcione. No consideres completa la tarea hasta que la publicación tenga éxito y el sitio activo se pueda cargar.

## Resumen y siguientes pasos

Tu Space Quiz ya está disponible como sitio activo y has comprobado la publicación en vez de confiar únicamente en el informe del agente. Continúa con [la lección 13: Revisión y siguientes pasos][next-lesson].

[next-lesson]: ../13-review/
