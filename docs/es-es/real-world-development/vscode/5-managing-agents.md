---
title: "Ejercicio 5 - Supervisión y gestión de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

En el modo de agente, GitHub Copilot trabaja de forma autónoma: explora el código, propone cambios, edita archivos y ejecuta comandos. Como el trabajo ocurre en tu equipo y en tiempo real, Copilot Chat en VS Code muestra cada llamada a herramientas y cada edición. Puedes revisar los diffs, aceptar o rechazar cambios y orientar la conversación con prompts de seguimiento.

En este ejercicio:

- supervisarás en tiempo real el trabajo del agente de accesibilidad.
- revisarás y aceptarás las ediciones propuestas.
- orientarás la sesión para añadir un modo claro junto al modo de alto contraste.

## Escenario

El agente personalizado de accesibilidad del [Ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras trabaja, el equipo de diseño solicita añadir también un modo claro. En vez de empezar otra conversación, orientarás la sesión actual.

## Supervisa el progreso de Copilot

La vista Copilot Chat muestra cada paso del agente: archivos que explora, comandos que ejecuta y cambios que propone. Las ediciones aparecen en línea con un diff y los controles **Keep** y **Undo**.

1. Vuelve a la vista Copilot Chat del Ejercicio 4.
2. Desplázate por el chat para observar las llamadas a herramientas, lecturas, ediciones y comandos de terminal.
3. Cuando el agente proponga una edición:
   - selecciona **Keep** para aceptarla.
   - selecciona **Undo** para revertirla y permitir que el agente vuelva a intentarlo.
4. Abre **Files changed** en la parte superior del chat para ver todos los archivos modificados durante la sesión.

> [!NOTE]
> Si una llamada a una herramienta requiere permiso, por ejemplo, para ejecutar un comando de terminal, el agente se detendrá y mostrará **Allow**. Aprueba solo los comandos que consideres seguros.

5. Espera a que termine el modo de alto contraste y revisa el resumen final.

## Orienta al agente para añadir el modo claro

Como continúas la misma conversación, el agente conserva el contexto de los componentes, los estilos y el uso del almacenamiento local:

1. Envía este prompt de seguimiento desde Copilot Chat:

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. El agente revisará los cambios realizados y propondrá los necesarios para el modo claro.
3. Revisa cada edición y usa **Keep** o **Undo**.
4. Si el agente sigue un enfoque que no quieres, puedes detenerlo con **Stop** junto al campo de chat y enviar una aclaración.

> [!TIP]
> Orientar una sesión en curso es más rápido que empezar de nuevo. Puedes pedir ajustes, por ejemplo, simplificar los estilos con variables CSS, integrar el modo claro en el panel existente o añadir atajos de teclado.

## Revisa los cambios

Antes de confirmar el trabajo:

1. Abre la vista **Source Control** de VS Code.
2. Revisa todos los archivos modificados, incluidos los componentes Astro, los estilos y las pruebas.
3. Comprueba que se usan patrones de accesibilidad como atributos ARIA, navegación con teclado, HTML semántico y almacenamiento local.
4. Cuando estés conforme, prepara y confirma los cambios desde Source Control. Los publicarás en [la lección siguiente][next-lesson].

## Resumen y siguientes pasos

Has supervisado y orientado una sesión en curso de Copilot Chat: has revisado las ediciones, aceptado o rechazado cambios y enviado prompts de seguimiento sin perder el contexto.

En esta lección has supervisado el trabajo del agente en tiempo real, aceptado o rechazado ediciones y ampliado el alcance de la sesión. En [la siguiente lección][next-lesson] publicarás el trabajo de accesibilidad como una pull request y revisarás los cambios generados por el agente personalizado local.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo de agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iteración sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
