---
title: "Ejercicio 2 - Agente de GitHub Copilot en la nube"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

El trabajo pendiente técnico puede incluir problemas de seguridad sin resolver, código heredado que necesita actualizaciones o solicitudes de funcionalidades que llevan mucho tiempo sin implementarse. El agente de GitHub Copilot en la nube puede realizar estas tareas de forma autónoma y generar una solicitud de incorporación de cambios en borrador para que una persona la revise.

En este ejercicio trabajarás en:

- personalizar el entorno que genera código;
- garantizar operaciones seguras;
- redactar incidencias con un alcance claro;
- asignar incidencias a Copilot.

## Introducción al agente en la nube

[El agente de GitHub Copilot en la nube](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) trabaja en segundo plano como lo haría un desarrollador. Al asignarle una [incidencia de GitHub](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions), crea una solicitud de incorporación de cambios en borrador, prepara un entorno y comienza a trabajar. Puedes consultar su sesión mientras está en curso o después de que haya terminado.

## Configura el entorno de desarrollo

El agente utiliza GitHub Actions para preparar el entorno antes de trabajar. El laboratorio incluye `.github/workflows/copilot-setup-steps.yml`, que instala Node.js, las dependencias de JavaScript, los navegadores de Playwright y prepara la base de datos SQLite migrada y poblada.

## Crea y asigna incidencias

1. Crea una incidencia titulada `Code lacks documentation`.
2. Indica que se necesitan comentarios de documentación TSDoc donde aclaren el comportamiento.
3. Selecciona **Assign to Copilot**.
4. Abre la solicitud de incorporación de cambios en borrador creada por el agente, como `[WIP]: Code lacks documentation`.

![Asignación de una incidencia a Copilot](../../../_images/shared-assign-copilot.png)

Después, crea una segunda incidencia titulada `Show related games on the game details page`. Solicita una función de acceso a datos que devuelva juegos relacionados de la misma categoría, una sección **Related games** en la página de detalles, el tratamiento del caso sin juegos relacionados y pruebas unitarias.

## Resumen y siguientes pasos

El agente en la nube puede asumir tareas asincrónicas y permitirte revisar su trabajo después de que termine. A continuación, utilizarás agentes personalizados.

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
