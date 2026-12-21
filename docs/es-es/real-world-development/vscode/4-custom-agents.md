---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] de GitHub Copilot permiten crear asistentes especializados en tareas o ámbitos concretos del desarrollo. Puedes definirlos en archivos Markdown dentro de `.github/agents` y proporcionar instrucciones, buenas prácticas, patrones de código y conocimiento del dominio. Los equipos pueden reutilizar su experiencia en agentes de accesibilidad que apliquen [WCAG][wcag], de seguridad o de pruebas.

Los agentes se definen en archivos Markdown de `.github/agents` o globalmente en `~/.copilot/agents`. Cada archivo tiene frontmatter YAML con, al menos, `name` y `description`, seguido de un prompt Markdown que especifica su comportamiento, experiencia e instrucciones.

### Agentes personalizados y habilidades de agente

Los agentes personalizados y las [habilidades de agente][agent-skills-concept] se definen principalmente mediante archivos Markdown. Una forma sencilla de diferenciarlos es que el **agente personalizado** es quien realiza el trabajo y las **habilidades** son herramientas.

Los agentes tienen su propia ventana de contexto y pueden orquestar habilidades e incluso otros agentes. En este laboratorio, el agente de accesibilidad revisará el sitio según las directrices de accesibilidad y podría invocar habilidades de flujo de trabajo de pull request o de ejecución de pruebas.

> [!NOTE]
> No hay una única forma correcta de crear un agente personalizado. Prueba e itera para encontrar lo que funciona en tus entornos y escenarios.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Escenario

Tailspin Toys quiere que su plataforma sea accesible para todas las personas. Algunos usuarios encuentran difícil leer el tema oscuro porque el contraste entre el texto y el fondo es insuficiente. El equipo de diseño solicita un modo de alto contraste que pueda activarse y desactivarse. Usarás un agente personalizado para implementar esta funcionalidad.

En este ejercicio revisarás el agente personalizado de accesibilidad y lo usarás en Copilot Chat para crear el modo de alto contraste.

## Revisa el agente personalizado de accesibilidad

El agente de accesibilidad ya está creado. Vuelve a tu Codespace y crea una rama nueva desde `main` para separar el trabajo de accesibilidad de la PR de filtrado del Ejercicio 3:

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. Abre `.github/agents/accessibility.md`.
2. Observa el frontmatter YAML con los campos `name` y `description`.

> [!CAUTION]
> El frontmatter con `name` y `description` es obligatorio para los agentes personalizados.

3. Revisa sus responsabilidades, buenas prácticas, ejemplos de HTML, CSS y JavaScript, y errores habituales.

## Usa el agente personalizado en Copilot Chat

VS Code muestra los agentes de `.github/agents` en el selector de agentes, al pie de Copilot Chat. Puedes elegir uno para limitar la conversación a sus instrucciones y herramientas.

> [!TIP]
> **Abre Copilot Chat**
>
> Vuelve al Codespace, abre Copilot Chat y selecciona **New Chat** para iniciar una conversación nueva. El modo y el modelo varían según el ejercicio.

1. Selecciona **Agent** en el selector de agentes si aún no está seleccionado.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Abre el selector de agentes de la parte inferior de Chat. De forma predeterminada muestra **default**.
3. Selecciona **Accessibility agent**.
4. Envía este prompt:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat explorará el código, propondrá cambios y editará los archivos del proyecto. Cada edición aparecerá en el chat con la ruta del archivo y un diff.
6. El indicador **Files changed** se actualizará a medida que se modifiquen los archivos.

> [!NOTE]
> El trabajo puede tardar varios minutos. Copilot modificará archivos reales del repositorio, como componentes Astro, estilos CSS y pruebas.

En el ejercicio siguiente revisarás y orientarás este trabajo en curso.

## Resumen y siguientes pasos

Has explorado los [agentes personalizados][custom-agents] de GitHub Copilot, que permiten codificar los conocimientos y estándares del equipo en asistentes reutilizables. Has revisado cómo se definen y has usado uno en el modo de agente de Copilot Chat.

A continuación, [supervisarás y orientarás el trabajo del agente][next-lesson], revisarás los cambios mientras se realizan y añadirás un modo claro a la misma sesión.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Crear agentes personalizados en el IDE][creating-custom-agents-ide]
- [Agentes personalizados en VS Code][custom-agents-vscode]
- [Configuración de agentes personalizados][custom-agents-config]
- [Agentes personalizados de awesome-copilot][awesome-copilot-agents]

---

| [← Lección anterior: Prueba la funcionalidad con Playwright MCP][previous-lesson] | [Siguiente lección: Supervisión y gestión de agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
