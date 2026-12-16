---
title: "Ejercicio 1 - Instrucciones personalizadas"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Los archivos de instrucciones permiten proporcionar a Copilot contexto específico del proyecto, convenciones de programación y estándares de documentación. Explora `.github/copilot-instructions.md` y los archivos de `.github/instructions`, presta especial atención a `applyTo` y a las instrucciones para pruebas y la capa de datos.

1. Abre `.github/copilot-instructions.md`.
2. Revisa **Code standards**, **Agent notes**, **Scripts** y **Repository Structure**.
3. Abre `.github/instructions/unit-tests.instructions.md` y observa cómo `applyTo` limita las instrucciones a los archivos de prueba.
4. Revisa las instrucciones de Astro y Drizzle.
5. Añade a `.github/copilot-instructions.md` el estándar que exige comentarios TSDoc y encabezados de archivo cuando sea apropiado.

> [!TIP]
> Mantén las instrucciones globales en `.github/copilot-instructions.md` y utiliza `*.instructions.md` para reglas específicas de lenguaje, tipo de archivo o tarea.

## Resumen

Has aprendido dónde se define el contexto de Copilot y has preparado las instrucciones que utilizará al generar código.
