---
title: "Ejercicio 4 - Supervisión y gestión de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Aunque el agente en la nube funciona de manera asincrónica y autónoma, supervisar sus tareas sigue siendo importante. La [página de agentes][agents-page] de GitHub actúa como centro de control y permite revisar las operaciones realizadas, consultar las solicitudes de incorporación de cambios e incluso dirigir una sesión en curso.

En esta lección:

- explorarás la página de agentes para supervisar las tareas del agente en la nube;
- dirigirás una sesión activa para solicitar funcionalidad adicional.

## Revisa las tareas del agente

1. Navega a la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Consulta las tareas de la columna principal y el panel lateral. Deben aparecer las tareas asignadas, como la documentación, las API para modificar juegos y el modo de alto contraste.
3. Selecciona una tarea activa y revisa los pasos realizados por Copilot.
4. Utiliza el panel derecho para supervisar la solicitud de incorporación de cambios y los archivos modificados.

## Dirige el agente en la nube

En este caso, el equipo también quiere añadir un modo claro junto al modo de alto contraste.

1. Selecciona la sesión asociada al modo de alto contraste.
2. Espera a que finalice la configuración y comience el trabajo.
3. En el diálogo **Steer active session while Copilot is working**, envía:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

4. Pulsa <kbd>Enter</kbd> para enviar la instrucción.

## Resumen y siguientes pasos

Has utilizado el centro de agentes para supervisar tareas y redirigir una sesión activa. A continuación, revisarás e iterarás sobre las solicitudes de incorporación de cambios creadas por Copilot.

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
