---
title: "Ejercicio 0: Requisitos previos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de iniciar los ejercicios de VS Code, prepara el entorno. Crearás tu propia copia del repositorio Tailspin Toys, iniciarás un [codespace][codespaces] y comprobarás que GitHub Copilot Chat esté listo en el editor.

## Configura el repositorio del laboratorio

1. Abre la [plantilla Tailspin Toys][tailspin-template] y crea una copia seleccionando **Use this template** y, después, **Create a new repository**.

    ![Botón Use this template](../../../_images/ex0-use-template.png)

2. Si el taller está dirigido por GitHub o Microsoft, sigue las instrucciones de los mentores. En caso contrario, crea el repositorio en una organización en la que tengas acceso a GitHub Copilot.

    ![Configuración del repositorio creado a partir de la plantilla](../../../_images/ex0-repository-settings.png)

3. Anota la ruta que hayas creado (**nombre-de-organizacion-o-usuario/nombre-del-repositorio**).

> [!NOTE]
> Al crear el repositorio desde la plantilla, se crea automáticamente un backlog de incidencias de GitHub. Trabajarás a partir de esas incidencias durante el taller.

## Crea un codespace

1. Abre el repositorio recién creado y selecciona el botón verde **Code**.

    ![Botón Code](../../../_images/ex0-code-button.png)

2. Selecciona la pestaña **Codespaces** y el botón **+**.

    ![Creación de un codespace](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> Volverás al codespace en un ejercicio posterior. Por ahora, déjalo abierto.

> [!NOTE]
> El taller puede ejecutarse dentro de un codespace o de un [dev container][dev-containers] local. Ambos incluyen los requisitos previos necesarios.

## Utiliza GitHub Copilot Chat y el modo agente

Instala la extensión GitHub Copilot Chat si aún no está instalada y autentícate con tu cuenta de GitHub.

1. Vuelve al codespace.
2. Selecciona el icono de Copilot Chat en la parte superior del codespace.
3. Escribe «Hello world» en la ventana de Copilot Chat y pulsa <kbd>Enter</kbd>.
4. Si no has iniciado sesión, sigue las instrucciones para autenticarte.

## Resumen

Has creado una copia del repositorio y preparado el codespace que utilizarás para desarrollar.

## Siguiente paso

Continúa con el [Ejercicio 1: Instrucciones personalizadas][next-lesson].

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[next-lesson]: ../1-custom-instructions/
