---
title: "Ejercicio 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Qué son los agentes personalizados

Los [agentes personalizados][custom-agents-concept] permiten crear asistentes especializados para tareas o ámbitos concretos del flujo de desarrollo. Se definen mediante archivos Markdown en `.github/agents` o en `~/.copilot/agents`. Cada archivo utiliza frontmatter YAML con `name` y `description`, seguido de las instrucciones que guían al agente.

## Escenario

Tailspin Toys quiere mejorar la accesibilidad de su plataforma. El equipo de diseño solicita un modo de alto contraste que los usuarios puedan activar y desactivar y cuya configuración se conserve en el almacenamiento local del navegador.

## Revisa el agente de accesibilidad

1. Regresa al codespace y abre `.github/agents/accessibility.md`.
2. Revisa el frontmatter `name` y `description`.
3. Examina las responsabilidades principales, las prácticas recomendadas, los ejemplos de HTML, CSS y JavaScript y los errores habituales.

## Crea y asigna una incidencia

1. Crea una incidencia titulada `Add high contrast mode to website`.
2. Describe que debe haber un interruptor y que la preferencia debe almacenarse en el almacenamiento local del navegador.
3. Selecciona **Assign to Copilot** y elige **Accessibility agent**.

    ![Captura de pantalla de la asignación al agente de accesibilidad](../../../_images/ex5-select-custom-agent.png)

## Resumen y siguientes pasos

Los agentes personalizados permiten codificar la experiencia y las normas del equipo en asistentes reutilizables. A continuación, supervisarás y dirigirás la sesión del agente desde el panel de agentes.

| [← Lección anterior: Agente en la nube][previous-lesson] | [Siguiente lección: Supervisión y gestión de agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
