---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

## Revisa el trabajo

Durante este recorrido has usado GitHub Copilot para añadir documentación, crear una funcionalidad de juegos relacionados y aplicar mejoras de accesibilidad. Revisa los cambios generados y proporciona comentarios cuando sea necesario.

## Seguridad y agente en la nube

El agente en la nube trabaja de forma asincrónica y sin supervisión directa. Por ello:

- Copilot tiene acceso de lectura al repositorio y puede escribir solo en la rama que utiliza para el código.
- El agente se ejecuta dentro de GitHub Actions en un entorno separado y temporal.
- Los flujos de trabajo de GitHub Actions necesitan la aprobación de una persona.
- El acceso a recursos externos está limitado de forma predeterminada, incluidos los servidores MCP.

## Revisa la documentación generada

1. Abre la lista de solicitudes de incorporación de cambios del repositorio.
2. Selecciona la solicitud titulada de forma similar a **Add missing documentation**.
3. Revisa la pestaña **Files changed** y busca comentarios TSDoc, convenciones de TypeScript y encabezados de archivo.
4. Si un flujo de trabajo espera aprobación, selecciona **Approve and run workflows**.

## Solicita cambios

Puedes comentar en una solicitud de incorporación de cambios o añadir comentarios en línea y mencionar a `@copilot`. Copilot iniciará otra sesión para aplicar los cambios. Revisa el nuevo commit y continúa iterando hasta que estés satisfecho.

## Revisa los juegos relacionados y las funciones de accesibilidad

Revisa las solicitudes de incorporación de cambios correspondientes a los juegos relacionados y al modo de alto contraste. Comprueba:

- los componentes de la interfaz;
- el uso del almacenamiento local;
- los cambios de CSS para los modos de alto contraste y claro;
- los atributos de accesibilidad y la navegación con el teclado;
- el JavaScript o TypeScript que gestiona el cambio de modo.

## Ejercicio opcional: sigue delegando

Registra nuevas incidencias en el repositorio y asígnalas a Copilot. Algunas ideas:

- Añadir un formulario de interés de financiación.
- Implementar paginación en la lista de juegos.
- Añadir validación de entradas y gestión de errores a las funciones de acceso a datos.

## Resumen

Has completado el recorrido del agente en la nube. Has inspeccionado las instrucciones personalizadas, asignado incidencias, creado y utilizado un agente personalizado, supervisado una sesión, revisado solicitudes de incorporación de cambios e iterado sobre el trabajo de Copilot.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignación de incidencias a Copilot][assign-issue]
- [Configuración del firewall del agente en la nube][agent-firewall]

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

[previous-lesson]: ../4-managing-agents/
[github-copilot]: https://github.com/features/copilot
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
