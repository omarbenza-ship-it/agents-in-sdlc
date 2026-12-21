---
title: "Ejercicio 4 - Supervisión y gestión de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los últimos ejercicios has pedido al agente de Copilot en la nube que realice tres tareas para mejorar la experiencia y añadir funcionalidades. Aunque trabaja de forma autónoma y asíncrona, es importante poder supervisar esas tareas.

Puedes gestionar las tareas asignadas al agente desde la [página de agentes][agents-page] de GitHub.com. Este centro de control muestra las tareas con pull requests (PR) abiertas, las operaciones realizadas y las sesiones en curso que puedes orientar.

En esta lección:

- explorarás la página de agentes para supervisar las tareas.
- dirigirás una sesión en curso para solicitar otra funcionalidad.

## Escenario

Después de asignar el modo de alto contraste, el equipo decide añadir también un modo claro. Como ya se están actualizando los estilos y se está añadiendo un control de alternancia, pedirás al agente que incluya ambos modos.

## Revisa las tareas del agente de Copilot en la nube

1. Abre la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Revisa las tareas de los paneles principal e izquierdo. Deberías ver las tareas que has asignado, entre ellas:
   - actualizar la documentación del código.
   - generar API para modificar juegos.
   - añadir un modo de alto contraste al sitio web.
3. Selecciona una tarea activa y revisa las operaciones realizadas por Copilot, que pueden incluir:
   - obtener el código del repositorio.
   - preparar el entorno de trabajo.
   - configurar servidores MCP.
   - realizar los pasos necesarios para completar la tarea.

> [!NOTE]
> Los pasos concretos varían según el estado de la tarea y el enfoque utilizado por Copilot.

4. Revisa también el panel de pull requests de la derecha para supervisar la PR y los archivos modificados.

## Orienta al agente en la nube

Pide al agente que incluya el modo claro mientras trabaja en el modo de alto contraste:

1. Selecciona la sesión de alto contraste. El título puede variar según el nombre elegido por Copilot y el estado de la tarea.

   ![Sesión de accesibilidad en el centro de control](../../../_images/ex6-accessibility-session.png)

2. Espera hasta que la sesión indique que terminó la configuración y empezó a trabajar.
3. En el diálogo **Steer active session while Copilot is working**, escribe:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Diálogo para orientar la tarea activa del agente en la nube](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar el prompt.
5. Observa cómo Copilot lo reconoce y lo incorpora al flujo de trabajo.

## Deja que Copilot trabaje

Copilot incorporará la nueva solicitud al terminar el paso que estaba ejecutando cuando enviaste el mensaje. El trabajo puede tardar varios minutos; puedes aprovechar ese tiempo para repasar lo aprendido.

## Resumen y siguientes pasos

Has explorado la página de agentes de Copilot, el centro de control para supervisar y orientar las tareas del agente en la nube. Puedes hacer seguimiento de tareas activas y completadas, revisar el trabajo y cambiar el alcance de una tarea en curso.

En esta lección has explorado el centro de control y has redirigido una sesión para solicitar otra funcionalidad. A continuación, [iterarás sobre las pull requests de Copilot][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iteración sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
