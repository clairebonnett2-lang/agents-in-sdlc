---
title: "Ejercicio 1 - Instrucciones personalizadas (agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Agente de GitHub Copilot en la nube →][next-lesson]

El contexto es fundamental cuando se trabaja con inteligencia artificial generativa. Cuando una tarea debe realizarse de una manera determinada o Copilot necesita conocer información de fondo, ese contexto debe estar disponible. Los [archivos de instrucciones][instruction-files] proporcionan esa orientación para que Copilot entienda no solo qué quieres hacer, sino también cómo quieres hacerlo.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto específico del proyecto, las directrices de programación y los estándares de documentación mediante instrucciones personalizadas del repositorio y archivos de instrucciones con alcance por ruta;
- añadirás un nuevo estándar global al archivo `.github/copilot-instructions.md`.

## Archivos de instrucciones

Tailspin Toys utiliza varios estándares de desarrollo:

- La capa de datos siempre debe tener pruebas unitarias.
- La interfaz debe utilizar un tema oscuro y una apariencia moderna.
- La documentación debe añadirse al código mediante comentarios de documentación TSDoc.
- Cada archivo debe comenzar con un bloque de comentarios que describa su propósito.

Los archivos de instrucciones permiten que Copilot conozca estos estándares. Existen dos tipos:

- `.github/copilot-instructions.md` contiene información global del proyecto que se envía a Copilot en todas las solicitudes.
- `.github/instructions/*.instructions.md` proporciona orientación específica según el lenguaje, el tipo de archivo o la tarea mediante el campo `applyTo`.

## Explora los archivos de instrucciones del proyecto

1. Abre `.github/copilot-instructions.md` y revisa las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
2. Abre `.github/instructions` y explora las instrucciones existentes para Astro, Drizzle, las pruebas y otros temas.
3. Abre `.github/instructions/unit-tests.instructions.md` y observa su campo `applyTo`. Por ejemplo, `**/*.test.ts` hace que las instrucciones se apliquen a las pruebas de TypeScript.

## Añade un nuevo estándar del repositorio

1. Crea una rama nueva:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Abre `.github/copilot-instructions.md`.
3. Añade las siguientes líneas debajo de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

## Confirma y combina la actualización

1. Añade y confirma el archivo:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envía la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abre una solicitud de incorporación de cambios desde `custom-instructions-cloud` hacia `main` y combínala. El agente en la nube leerá estas instrucciones al trabajar en las incidencias asignadas en el siguiente ejercicio.

## Resumen y siguientes pasos

Has explorado cómo Copilot recibe contexto mediante los archivos de instrucciones y has añadido un estándar global al repositorio. A continuación, asignarás una incidencia al agente de GitHub Copilot en la nube.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
