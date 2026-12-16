---
title: "Ejercicio 0: Requisitos previos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de comenzar los ejercicios del agente de GitHub Copilot en la nube, debes preparar el entorno. Crearás tu propia copia del repositorio Tailspin Toys y iniciarás un [codespace][codespaces] para editar los archivos de instrucciones y revisar el trabajo producido por el agente en la nube.

## Configuración del repositorio del laboratorio

Para crear una copia del repositorio, utiliza la [plantilla][template-repository]. La nueva instancia contendrá todos los archivos necesarios para el laboratorio.

1. En una nueva ventana del navegador, navega a la [plantilla Tailspin Toys][tailspin-template].
2. Crea tu propia copia del repositorio seleccionando el botón **Use this template** de la página de la plantilla y, a continuación, **Create a new repository**.

    ![Botón Use this template](../../../_images/ex0-use-template.png)

3. Si participas en un taller dirigido por GitHub o Microsoft, sigue las instrucciones de los mentores. En caso contrario, crea el repositorio en una organización en la que tengas acceso a GitHub Copilot.

    ![Configuración del repositorio creado a partir de la plantilla](../../../_images/ex0-repository-settings.png)

4. Anota la ruta del repositorio que hayas creado (**nombre-de-organizacion-o-usuario/nombre-del-repositorio**), ya que la utilizarás más adelante.

## Creación de un codespace

A continuación, utiliza un codespace para completar los ejercicios del laboratorio.

[GitHub Codespaces][codespaces] es un entorno de desarrollo basado en la nube que permite escribir, ejecutar y depurar código directamente desde el navegador. Ofrece un IDE completo con compatibilidad con varios lenguajes de programación, extensiones y herramientas.

1. Abre el repositorio que acabas de crear.
2. Selecciona el botón verde **Code**.

    ![Botón Code](../../../_images/ex0-code-button.png)

3. Selecciona la pestaña **Codespaces** y el botón **+** para crear un nuevo codespace.

    ![Creación de un codespace](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> Volverás a este codespace en un ejercicio posterior. De momento, déjalo abierto en una pestaña del navegador.

> [!NOTE]
> Este taller está preparado para ejecutarse dentro de un codespace o de un [dev container][dev-containers] local. Ambos proporcionan los requisitos previos necesarios para una experiencia fluida.

## Resumen

Has creado una copia del repositorio del laboratorio y has iniciado el codespace que utilizarás junto al agente de GitHub Copilot en la nube.

## Siguiente paso

A continuación, añade las instrucciones personalizadas que seguirá el agente en la nube. Continúa con el [Ejercicio 1: Instrucciones personalizadas][next-lesson].

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[next-lesson]: ../1-custom-instructions/
