---
title: "Ejercicio 5: Itera sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

## Revisa el trabajo

Durante este laboratorio has usado GitHub Copilot para documentar el código, crear una funcionalidad de juegos relacionados y añadir mejoras de accesibilidad con modos de alto contraste y claro. Revisarás los cambios y, si hace falta, pedirás a Copilot que los mejore.

### Escenario

Los fundamentos del diseño de software y DevOps no cambian al añadir IA generativa. Siempre hay que revisar el código generado y seguir el proceso habitual. Revisarás las propuestas de documentación, juegos relacionados y accesibilidad antes de habilitar la revisión para el resto del equipo.

## Seguridad y agente de GitHub Copilot en la nube

El agente trabaja de forma asíncrona y sin supervisión directa, por lo que se aplican límites de seguridad:

- Copilot tiene acceso de lectura al repositorio y acceso de escritura **solo** a la rama que utiliza para el código.
- El agente se ejecuta en GitHub Actions, dentro de un entorno independiente y efímero.
- Una persona debe aprobar los flujos de trabajo de GitHub Actions antes de que se ejecuten.
- [El acceso a recursos externos está limitado de forma predeterminada](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluidos los servidores MCP.

## Revisa la documentación generada

Empieza por la primera pull request (PR), que añade documentación al código:

> [!NOTE]
> Es posible que veas una advertencia que indica que el firewall bloqueó a GitHub Copilot. Es lo esperado porque el acceso a recursos externos está limitado. Puedes [personalizar o deshabilitar el firewall][agent-firewall].

1. Vuelve al repositorio en GitHub.com.
2. Selecciona **Pull Requests** y abre la PR titulada, por ejemplo, **Add missing documentation**.
3. Si la PR aún tiene la marca **[WIP]**, espera a que Copilot termine.
4. Selecciona **Files changed** y revisa los cambios.

   ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

5. Examina los comentarios TSDoc, las convenciones de TypeScript y los encabezados de comentarios que proceden de los archivos de instrucciones que revisaste en el Ejercicio 2.
6. Vuelve a **Conversation** y desplázate hacia abajo. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

7. Espera a que se ejecuten las comprobaciones del proyecto para la aplicación Astro. Pueden tardar varios minutos.

## Pide cambios a GitHub Copilot

Puedes mencionar a Copilot en comentarios de la PR o en comentarios insertados en el código. Copilot verá el comentario e iniciará otra sesión para resolverlo. Por ejemplo, puedes pedirle que:

- añada encabezados de comentario a los archivos de código.
- añada comentarios TSDoc a archivos TypeScript y Astro.
- cree un README que describa la estructura de la aplicación Astro.

Como el resultado no es determinista, no hay un texto único que debas usar para solicitar cambios.

1. Añade un comentario con `@copilot` y solicita un cambio de documentación.
2. Selecciona **View Session** para observar la nueva sesión.
3. Usa **Back to pull request** para volver a la PR.

   ![Volver a la pull request](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot termine, revisa el nuevo commit en **Files changed**. Puedes iterar hasta que el resultado sea satisfactorio; después, convierte la PR en lista para revisión y combínala.

![Convertir una PR en lista para revisión](../../../_images/ex7-ready-for-review.png)

## Revisa la funcionalidad de juegos relacionados

1. Vuelve al repositorio y abre **Pull Requests**.
2. Selecciona la PR titulada **Show related games on the game details page** o un título similar.
3. Revisa los cambios en **Files changed**.
4. Vuelve a **Conversation**. Si hay flujos de trabajo pendientes, selecciona **Approve and run workflows** y espera a que terminen las comprobaciones.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

5. **Opcional:** cambia a la rama de Copilot en tu Codespace para probar manualmente la funcionalidad. Sustituye `<branch-name>` por la rama creada por Copilot, por ejemplo, `copilot/fix-8`:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Puedes pedir a Copilot que ajuste el número de juegos relacionados, añada encabezados de comentario o incluya TSDoc. Añade la solicitud como comentario en **Conversation**; Copilot iniciará otra sesión.

## Revisa las funciones de accesibilidad

Por último, revisa la PR del agente personalizado de accesibilidad. Debe incluir el modo de alto contraste del Ejercicio 3 y el modo claro solicitado en el Ejercicio 4.

1. Abre **Pull Requests** y selecciona la PR titulada **Add high contrast mode to website** o un título similar.
2. Si sigue marcada **[WIP]**, espera a que Copilot termine.
3. Revisa los cambios en **Files changed**, en particular:
   - los controles para cambiar de modo.
   - el uso del almacenamiento local para conservar las preferencias.
   - los estilos de alto contraste y modo claro.
   - los atributos de accesibilidad, la navegación con teclado y el código JavaScript/TypeScript que cambia de modo.
4. Vuelve a **Conversation** y selecciona **Approve and run workflows** si hay comprobaciones pendientes.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

5. **Opcional:** cambia a la rama de Copilot en tu Codespace y prueba manualmente ambas opciones:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   Inicia la aplicación y comprueba que los modos de alto contraste y claro funcionan y se mantienen después de recargar la página.

Si encuentras problemas de accesibilidad, menciona a **@copilot** en un comentario y solicita los cambios necesarios.

## Ejercicio opcional: sigue delegando

Asigna al agente algunas incidencias reales del backlog mientras te ocupas de otras tareas. Por ejemplo:

- crear un formulario para mostrar interés en una página de detalles del juego.
- añadir paginación a la lista de juegos.
- validar entradas y gestionar errores en las funciones de acceso a datos.

## Resumen

Has completado el itinerario del agente en la nube. En estas lecciones:

- has revisado los archivos de instrucciones del proyecto y observado su efecto en el trabajo del agente.
- has asignado incidencias al agente y has visto cómo prepara el entorno, planifica y trabaja de forma asíncrona.
- has creado y usado un agente personalizado de accesibilidad para añadir modos de alto contraste y claro.
- has usado la página de agentes de Copilot para supervisar y orientar una sesión.
- has revisado e iterado sobre las pull requests de Copilot y has aprobado flujos de trabajo.

## Revisión y siguientes pasos

Has terminado este itinerario. Para continuar, explora:

- 🖥️ **[Itinerario de VS Code](../../vscode/)**: usa el modo de agente de Copilot Chat y MCP desde el IDE.
- 💻 **[Itinerario de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con Plan, Autopilot, habilidades, agentes personalizados, Playwright MCP, Agent Merge y delegación opcional con `/delegate`.

En tu propio repositorio, puedes asignar una incidencia de refactorización o cobertura de pruebas, crear un agente personalizado para otro ámbito o configurar `copilot-setup-steps.yml` para otra pila tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas para configurar el agente de Copilot en la nube][cloud-agent-best-practices]
- [Configurar el firewall del agente de Copilot][agent-firewall]

---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
