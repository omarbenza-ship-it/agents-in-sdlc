---
title: "Ejercicio 3 - Prueba la funcionalidad con el servidor Playwright MCP"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Modo de agente][previous-lesson] · [Siguiente lección: Agentes personalizados →][next-lesson]

Acabas de crear el filtrado con el modo de agente. Antes de abrir una pull request, confirma que funciona en el navegador. En vez de probar la aplicación manualmente, conectarás el **servidor Playwright MCP** y dejarás que Copilot controle un navegador real. Después publicarás la rama y abrirás la PR.

En este ejercicio aprenderás qué es Model Context Protocol (MCP), cómo amplía Copilot con herramientas nuevas, cómo añadir Playwright MCP al espacio de trabajo y cómo pedir a Copilot que pruebe la funcionalidad en un navegador.

## ¿Qué es Model Context Protocol (MCP)?

El modo de agente puede usar herramientas fuera del editor mediante Model Context Protocol (MCP), un estándar para que el agente se comunique con servicios y herramientas externos.

![Diagrama del modo de agente y su interacción con el contexto, el LLM y las herramientas, incluidas las que proporcionan los servidores MCP y las extensiones de VS Code](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) permite a los agentes de IA comunicarse con herramientas y servicios externos. Pueden acceder a información actualizada mediante recursos y realizar acciones en tu nombre mediante herramientas.

Un servidor MCP actúa como puente entre el agente y los servicios externos, como API existentes o herramientas locales en paquetes de NPM. Cada servidor ofrece un conjunto distinto de herramientas y recursos.

Algunos servidores MCP populares:

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: proporciona API para gestionar repositorios, incidencias y pull requests de GitHub.
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: permite automatizar el navegador, navegar por páginas, rellenar formularios y activar controles.

GitHub aloja un [registro MCP](https://github.com/mcp) para facilitar el descubrimiento y las contribuciones.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia. Revisa su código fuente, comprueba quién lo publica y valora las implicaciones de seguridad. Usa únicamente servidores de confianza y ten cuidado al conceder acceso a recursos u operaciones sensibles.

## Revisa la configuración MCP

El archivo `.vscode/mcp.json` configura los servidores MCP del espacio de trabajo:

1. Abre `.vscode/mcp.json` en tu Codespace.
2. Ya debería estar configurado el servidor `github`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

La plantilla incluye esta entrada y usa el [servidor GitHub MCP remoto][remote-github-mcp-server]. No hay que instalarlo localmente: VS Code se conecta por HTTP y te pide autenticarte la primera vez que Copilot usa una de sus herramientas.

## Añade el servidor Playwright MCP

Añade el servidor [Playwright MCP][playwright-mcp-server], que proporciona a Copilot un navegador controlable:

1. Añade una entrada `playwright` junto a `github` en `.vscode/mcp.json`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. Guarda el archivo.

`github` es remoto; `playwright` es local. VS Code lo inicia en tu equipo con `npx @playwright/mcp@latest`. La opción `--headless` ejecuta el navegador sin ventana visible, algo necesario en Codespaces.

> [!NOTE]
> El proyecto ya usa Playwright para las pruebas de extremo a extremo, por lo que normalmente el navegador está instalado. Si Copilot informa de que falta, pídele que ejecute `npx playwright install chromium`.

## Inicia y confía en el servidor

VS Code inicia los servidores MCP **cuando se necesitan** y solicita confirmación la primera vez:

1. En `.vscode/mcp.json`, selecciona **Start** sobre la entrada `playwright` para confirmar que la configuración es correcta.
2. Si VS Code te pregunta si confías en el servidor, revisa la configuración y confirma que confías en él.

Este paso es opcional; si no lo inicias manualmente, VS Code lo iniciará la primera vez que Copilot necesite sus herramientas.

## Prueba la funcionalidad de filtrado

Playwright MCP proporciona un navegador que Copilot puede controlar. El servidor usa el [árbol de accesibilidad][playwright-mcp-server] de la página en lugar de capturas de pantalla. El agente interpreta controles etiquetados como lo hace la tecnología de asistencia, por lo que una comprobación funcional también sirve como revisión básica de accesibilidad.

Con el servidor conectado y la aplicación en marcha, envía este prompt:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot abrirá el navegador, seguirá los pasos y te informará de lo que encuentre. Compara el resultado con los criterios de aceptación de la incidencia. Si algo no funciona, pide más detalles o solicita que corrija el código antes de crear la PR.

> [!NOTE]
> La aplicación debe estar en ejecución en `http://localhost:4321`. Si detuviste el servidor, vuelve a iniciarlo. La primera vez que Copilot usa Playwright MCP puede descargar el navegador; si falta, pídele que ejecute `npx playwright install chromium`.

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## Publica la rama y crea una pull request

Publica la rama `filtering-vscode` para que el equipo pueda revisar el trabajo:

1. Abre el panel **Source Control** del Codespace y revisa los cambios de Copilot.
2. Prepara los cambios seleccionando el icono **+**.
3. Genera un mensaje de confirmación con el botón **Sparkle**.

   ![Panel Source Control con los cambios](../../../_images/ex3-source-control-changes.png)

4. Selecciona **Publish** para enviar la rama al repositorio.

## Crea la pull request

Pide a Copilot que encuentre la incidencia correspondiente y cree una PR asociada:

1. Abre Copilot Chat y selecciona **New Chat**.
2. Confirma que el selector de agentes muestra **Agent** para que Copilot pueda usar las herramientas de GitHub.
3. Envía este prompt:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Selecciona **Continue** cuando sea necesario para permitir que Copilot reúna información y realice operaciones. La primera vez que use una herramienta de GitHub, quizá debas autenticarte.
5. Observa cómo Copilot encuentra la incidencia correcta y crea la PR.
6. Selecciona el enlace para revisarla, pero **no la combines todavía**.

## Resumen y siguientes pasos

Has aprendido qué es MCP, has añadido el servidor Playwright MCP, lo has usado para probar la funcionalidad en el navegador y has publicado la rama y creado una PR.

Has usado MCP para *probar* una funcionalidad, pero es una de las muchas formas de ampliar Copilot. A continuación, [crearás un agente personalizado][next-lesson] para tareas específicas, como las revisiones de accesibilidad.

## Recursos

- [Qué es MCP y por qué habla todo el mundo de ello][mcp-blog-post]
- [Servidor Playwright MCP de Microsoft][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [Registro MCP de GitHub][mcp-registry]
- [Servidores MCP en VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
