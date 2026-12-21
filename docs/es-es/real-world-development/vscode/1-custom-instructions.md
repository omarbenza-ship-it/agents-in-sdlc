---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo de agente →][next-lesson]

El contexto es fundamental al trabajar con IA generativa. Si una tarea debe realizarse de una manera determinada, o Copilot necesita información de fondo, asegúrate de que tenga acceso a ella. Los [archivos de instrucciones][instruction-files] proporcionan directrices para la generación de código.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto, las convenciones de código y los estándares de documentación mediante instrucciones personalizadas del repositorio y archivos específicos de rutas.
- generarás el primer fragmento de datos para el filtrado (un helper de editoriales) con las instrucciones actuales.
- añadirás un estándar general del repositorio a `.github/copilot-instructions.md`.
- repetirás el prompt y observarás cómo el código generado sigue el nuevo estándar.
- confirmarás los cambios en `main` para que Copilot use las instrucciones actualizadas en el siguiente ejercicio.

> [!CAUTION]
> El código generado puede no seguir todos los estándares porque Copilot no es determinista. El objetivo es observar la tendencia después de actualizar las instrucciones, no obtener una salida idéntica carácter por carácter.

## Archivos de instrucciones

### Escenario

Tailspin Toys tiene varias directrices de desarrollo:

- La capa de datos siempre debe tener pruebas unitarias.
- La interfaz debe usar el modo oscuro y tener un aspecto moderno.
- El código debe incluir comentarios de documentación TSDoc.
- Cada archivo debe empezar con un bloque de comentarios que describa su propósito.

Usarás archivos de instrucciones para proporcionar a Copilot la información necesaria para seguir estas prácticas.

### Instrucciones personalizadas

Las instrucciones personalizadas proporcionan contexto y preferencias para que Copilot comprenda el estilo y los requisitos del proyecto. Puedes especificar convenciones de programación, bibliotecas y comentarios. Se pueden definir instrucciones para todo el repositorio o para tipos concretos de archivos y tareas.

- `.github/copilot-instructions.md` se envía a Copilot en **todas** las solicitudes del repositorio y debe contener información general del proyecto.
- `.github/instructions/*.instructions.md` contiene instrucciones para tipos de archivo o tareas concretos, como TypeScript, Astro, componentes de interfaz o pruebas unitarias.

> [!NOTE]
> En el IDE, los archivos de instrucciones se usan para generar código con Copilot Chat, pero no para completar código ni para sugerir la siguiente edición.
>
> Copilot Chat, Copilot CLI y el agente de Copilot en la nube utilizan las instrucciones del repositorio y los archivos `*.instructions.md` que tienen frontmatter `applyTo`.
>
> Copilot también admite otros formatos de instrucciones, como AGENTS.md y CLAUDE.md.

### Buenas prácticas para gestionar archivos de instrucciones

- Mantén `copilot-instructions.md` centrado en la información global del proyecto y sus estándares.
- Usa `*.instructions.md` para directrices específicas de tipos de archivo o tareas.
- Escribe instrucciones claras en lenguaje natural e incluye ejemplos de lo que se debe y no se debe hacer.

No hay un único método correcto. La experimentación ayuda a encontrar lo que funciona en cada proyecto.

> [!TIP]
> Revisa los ejemplos para [actualizaciones de interfaz][ui-instructions] y [Astro][astro-instructions]. Copilot también puede generar archivos de instrucciones: en VS Code puedes usar **Configure Chat → Generate Agent Instructions**, y en Copilot CLI puedes usar `/init`. Para obtener plantillas, explora [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explora los archivos de instrucciones personalizadas del proyecto

Revisa los archivos de instrucciones del repositorio desde el editor o la interfaz web de GitHub:

1. Abre `.github/copilot-instructions.md`.
2. Explora la descripción del proyecto y secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**. Estas instrucciones se aplican a las interacciones con Copilot.
3. Explora `.github/instructions`, donde hay instrucciones para archivos Astro, la capa de datos Drizzle, pruebas y otros ámbitos.
4. Abre `.github/instructions/unit-tests.instructions.md` y observa `applyTo`, que especifica qué archivos TypeScript de pruebas coinciden con `**/*.test.ts`.
5. Lee las instrucciones para crear pruebas unitarias.
6. Abre `.github/instructions/drizzle.instructions.md` y revisa sus enlaces a otros archivos de instrucciones y ejemplos del proyecto.

> [!NOTE]
> La sección **Code formatting requirements** de `copilot-instructions.md` describe los estándares actuales, pero aún no exige documentación dentro del código. Añadirás comentarios TSDoc y encabezados de archivo.

## Crea una rama para los cambios

1. Vuelve a tu Codespace.
2. Abre un terminal con <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea y selecciona una rama nueva:

   ```bash
   git checkout -b custom-instructions
   ```

## Usa Copilot Chat antes de actualizar las instrucciones

> [!TIP]
> **Abre Copilot Chat**
>
> Vuelve al Codespace, abre Copilot Chat y selecciona **New Chat** para iniciar una conversación nueva. El modo y el modelo varían en cada ejercicio y se indicarán cuando corresponda.

Primero enviarás un prompt con las instrucciones actuales y, después, repetirás el mismo prompt tras actualizarlas:

1. Cierra las pestañas abiertas de ejercicios anteriores para que Copilot use solo el contexto necesario.
2. Abre `src/lib/publishers.ts`.
3. Selecciona **Agent** en el selector de agentes.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Envía este prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot explorará el proyecto y aplicará cambios, normalmente en el helper y sus pruebas.
6. Observa que la función propuesta recibe un cliente `db` y devuelve una lista tipada de editoriales, según las convenciones de `.github/instructions/drizzle.instructions.md`.
7. Observa que el código propuesto no incluye comentarios TSDoc ni un encabezado de archivo.

> [!CAUTION]
> Copilot puede añadir comentarios aunque no se lo pidas. No pasa nada: el objetivo es observar la mejora en la coherencia después de actualizar las instrucciones.

## Añade un estándar del repositorio

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Localiza **Code formatting requirements**, cerca de la línea 27.
3. Añade estas líneas debajo de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

> [!TIP]
> Las instrucciones generales del repositorio son el lugar adecuado para estándares que se aplican a todo el proyecto, como los comentarios de documentación.

## Repite el prompt y observa el cambio

1. Vuelve a Copilot Chat y selecciona **New Chat**.
2. Selecciona `src/lib/publishers.ts` para que Copilot se centre en el archivo.
3. Envía el mismo prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observa que el archivo puede empezar con un bloque de comentarios como este:

   ```typescript
   /**
    * Helpers de acceso a datos de editoriales para la plataforma de financiación colectiva de Tailspin Toys.
    * Proporciona funciones para recuperar información de editoriales de la base de datos.
    */
   ```

5. Observa que la función puede incluir un comentario TSDoc como este:

   ```typescript
   /**
    * Devuelve una lista de todas las editoriales con su identificador y nombre.
    *
    * @param db - Cliente de base de datos de Drizzle.
    * @returns Una promesa que se resuelve en una matriz de objetos de editorial.
    */
   ```

Has orientado a Copilot para que siga un estándar nuevo y lo aplique al código que se utilizará en el siguiente ejercicio.

## Confirma los cambios y envía la rama

1. Abre un terminal con <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
2. Comprueba los cambios:

   ```bash
   git status
   ```

3. Añade las instrucciones y los archivos que Copilot haya modificado para el helper:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # Si git status muestra otros archivos modificados, por ejemplo, pruebas, añádelos también.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Envía la rama al repositorio:

   ```bash
   git push -u origin custom-instructions
   ```

## Crea y combina una pull request

Pide a Copilot que encuentre la incidencia de instrucciones, abra una PR desde la rama actual y la asocie con ella:

1. Abre Copilot Chat en el Codespace.
2. Pulsa <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) para abrir Chat; confirma que el selector de agentes muestra **Agent**.
3. Envía este prompt:

   ```text
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Cuando Copilot pida permiso para realizar acciones de GitHub, revisa el comando y selecciona **Allow** si corresponde.
5. Cuando se cree la PR, pide a Copilot que la combine y vuelva a `main`:

   ```text
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. Revisa las acciones de GitHub y los comandos de terminal y selecciona **Allow** cuando corresponda.

## Resumen y siguientes pasos

Has explorado cómo Copilot utiliza los archivos de instrucciones y, con Copilot Chat en VS Code:

- has enviado un prompt y observado el código generado con las instrucciones existentes.
- has añadido un estándar general a `.github/copilot-instructions.md`.
- has repetido el prompt y observado cómo el código propuesto sigue el nuevo estándar.
- has confirmado los cambios en `main` para continuar el trabajo en el siguiente ejercicio.

A continuación, usarás las instrucciones en [modo de agente][next-lesson] para añadir una funcionalidad en varias partes del proyecto.

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Cinco consejos para escribir mejores instrucciones personalizadas][copilot-instructions-five-tips]
- [Instrucciones personales para GitHub Copilot][personal-instructions]
- [Awesome Copilot: archivos de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
