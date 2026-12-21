---
title: "Ejercicio 2 - Añade funcionalidad con el modo de agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso los cambios más sencillos suelen afectar a varios archivos y requerir tareas como ejecutar pruebas. El flujo de trabajo de desarrollo puede implicar localizar los archivos, editarlos, ejecutar pruebas, depurar, descubrir qué archivo se ha pasado por alto y volver a modificar el proyecto.

El modo de agente de Copilot puede ayudar con ese trabajo. Actúa con más autonomía en el IDE: explora la estructura del proyecto, realiza cambios en varios archivos, ejecuta tareas como las pruebas y corrige errores que detecta. En este ejercicio lo usarás para añadir una funcionalidad.

> [!NOTE]
> Aunque los nombres se parecen, el modo de agente y el agente en la nube ofrecen experiencias distintas. El modo de agente trabaja en tu IDE y permite ciclos de respuesta rápidos. El agente en la nube trabaja de forma asíncrona, como un compañero del equipo, y se comunica contigo mediante incidencias y pull requests.

En este ejercicio aprenderás cómo Copilot Agent Mode puede explorar el proyecto, identificar archivos y realizar cambios coordinados; cómo implementar funcionalidades en la interfaz y la capa de datos; y cómo revisar los cambios y las pruebas antes de combinarlos.

## Escenario

Quieres que los usuarios puedan filtrar la creciente lista de juegos por categoría y editorial. En el ejercicio anterior ya creaste un helper de editoriales; ahora completarás la capa de datos, la interfaz y las pruebas con el modo de agente de Copilot.

## Ejecuta el sitio web de Tailspin Toys

Antes de hacer cambios, explora el sitio para conocer su funcionalidad. Tailspin Toys es una plataforma de financiación colectiva de juegos de mesa con temática de desarrollo. Permite mostrar juegos y consultar sus detalles. El sitio es una única aplicación Astro que genera páginas HTML estáticas durante la compilación. Las páginas consultan directamente una base de datos SQLite local mediante Drizzle ORM; no hay una API de backend independiente ni un framework de interfaz en el cliente. Los helpers reutilizables de acceso a datos están en `src/lib/`, y la interactividad se implementa con scripts Astro acotados y las API estándar del DOM.

### Inicia el sitio web

El proyecto incluye la tarea `npm run dev`, que inicia el servidor de desarrollo Astro:

1. Vuelve a tu Codespace; al terminar el ejercicio anterior deberías estar en `main`.
2. Abre un terminal con <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea y selecciona una rama para el filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicia el sitio:

   ```bash
   npm run dev
   ```

   Cuando el servidor Astro esté listo, verás un mensaje similar a este:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

5. Mantén pulsada la tecla <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y selecciona la dirección del servidor en el terminal.

> [!NOTE]
> Si aparece un cuadro de diálogo para abrir el navegador en `http://localhost:4321`, ciérralo seleccionando **x**.
>
> En Codespaces, al seleccionar el enlace local desde el terminal se redirige a una URL privada similar a `https://<your-codespace-name>-4321.app.github.dev/`.

### Explora el sitio

- **Página principal**: muestra juegos de mesa, sus títulos, imágenes y descripciones.
- **Página de detalles del juego**: muestra más información, como el título, la descripción, la editorial y la categoría.

## Explora el backlog con Copilot

> [!TIP]
> **Abre Copilot Chat**
>
> Vuelve al Codespace, abre Copilot Chat y selecciona **New Chat** para iniciar una conversación nueva. El modo y el modelo varían según el ejercicio.

El proyecto ya funciona, pero quieres añadir capacidades nuevas. La plantilla creó automáticamente un backlog de incidencias; pide a Copilot que lo muestre:

1. Selecciona **Agent** en el selector de agentes de Chat. El agente puede planificar, cambiar varios archivos, ejecutar comandos e invocar herramientas.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** en la lista de modelos.

> [!CAUTION]
> Los autores no recomiendan un modelo concreto. Se incluye Claude Sonnet 4.5 porque se utilizó al crear el taller y se espera que produzca resultados relativamente coherentes. Los LLM son probabilísticos y las sugerencias pueden variar; es normal.

> [!NOTE]
> Copilot puede usar un comando MCP diferente debido al carácter probabilístico de los LLM y, aun así, completar la tarea.

3. Envía este prompt:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para ejecutar el comando que enumera las incidencias.
5. Revisa la lista y la priorización que propone Copilot.

## Revisa los archivos de instrucciones

Antes de pedir al agente que genere código, revisa `.github/instructions/ui.instructions.md`, que proporciona contexto sobre cómo añadir funcionalidad al sitio:

1. Abre `.github/instructions/ui.instructions.md` en el Codespace.
2. Revisa la arquitectura, los principios de diseño de componentes, las pruebas, la accesibilidad y los enlaces a instrucciones específicas de Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones pueden enlazar a otros archivos de instrucciones y a archivos del proyecto. Las rutas son relativas al archivo de instrucciones para facilitar la reutilización y dividir conjuntos grandes en otros más manejables.

## Implementa el filtrado

Para completar el filtrado tendrás que actualizar la lógica de la capa de datos (`src/lib/`), crear o actualizar pruebas y añadir la interfaz de filtrado a la página que enumera los juegos. Ejecuta las pruebas y confirma que se superan antes de combinar los cambios.

1. Continúa la conversación actual o selecciona **New Chat**.
2. Selecciona **Add Context**, **Instructions** y **ui**.

   ![Selección del archivo de instrucciones de interfaz](../../../_images/ex3-select-instructions-file.png)

3. Confirma que el selector de agentes muestra **Agent**.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Confirma que **Claude Sonnet 4.5** sigue seleccionado.
5. Envía este prompt para implementar los requisitos de la incidencia:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot explora el proyecto, localiza los helpers, la interfaz y las pruebas, modifica los archivos y ejecuta las pruebas.

   ![Copilot explora los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot puede tardar varios minutos en explorar, editar y ejecutar pruebas. Durante el proceso quizá veas los controles **Keep** y **Undo** en el editor. No tienes que seleccionarlos mientras el agente trabaja; aparecerán para todos los cambios al terminar.

7. Cuando Copilot lo solicite, selecciona **Continue** para ejecutar las pruebas.

   ![Diálogo de Copilot Chat para confirmar la ejecución de pruebas](../../../_images/ex3-agent-mode-run-tests.png)

8. Puede haber pausas o pruebas fallidas durante el proceso. Copilot alterna entre generar código y ejecutar pruebas hasta completar la tarea sin detectar errores.
9. Revisa el código generado.

   ![Sesión de Copilot Agent Mode con los cambios propuestos](../../../_images/ex3-agent-mode-proposed-changes.png)

> [!CAUTION]
> Revisa siempre el código generado por Copilot o cualquier otra herramienta de IA.

10. Vuelve al navegador con el sitio y explora la funcionalidad.
11. Cuando hayas confirmado que funciona y revisado el código, selecciona **Keep** en Copilot Chat.

## Resumen y siguientes pasos

Has usado el modo de agente de GitHub Copilot para añadir capacidades al sitio Tailspin Toys. Has visto cómo puede implementar funcionalidades en la interfaz y la capa de datos, explorar el proyecto, identificar archivos, hacer cambios coordinados y ayudarte a revisar cambios y pruebas.

A continuación, [probarás la funcionalidad con Playwright MCP][next-lesson] y abrirás una pull request.

### Ejercicio adicional: implementa la paginación

Cuando la lista de juegos crezca, quizá necesites paginación. Pide a Copilot que la implemente y ten en cuenta las buenas prácticas, las instrucciones del proyecto, si el usuario podrá elegir el tamaño de página y el contexto que necesita para realizar el trabajo. Es posible que debas iterar con Copilot; ese es el flujo normal.

## Recursos

- [Modos ask, edit y agent de Copilot][choose-mode]
- [Modo de agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
