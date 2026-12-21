---
title: "Ejercicio 2 - Agente de GitHub Copilot en la nube"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Muchas organizaciones tienen deuda técnica: incidencias de seguridad pendientes, código heredado que necesita actualizarse o solicitudes de funcionalidades que llevan tiempo en el backlog. El agente de GitHub Copilot en la nube puede actualizar código y añadir funcionalidades de forma autónoma. Al terminar, crea una pull request (PR) en borrador para que una persona revise el resultado. Así puedes delegar tareas repetitivas y dedicar tiempo a cuestiones más amplias.

En este ejercicio explorarás cómo:

- personalizar el entorno de generación de código.
- ejecutar operaciones de forma segura.
- definir incidencias con un alcance claro.
- asignar incidencias a Copilot.

## Escenarios

Tailspin Toys tiene deuda técnica que quiere resolver. La documentación del sitio es insuficiente y el primer objetivo es añadir comentarios TSDoc a las funciones exportadas.

Además, el equipo de diseño quiere mejorar el descubrimiento de juegos. Quiere mostrar juegos relacionados —otros títulos de la misma categoría— en la página de detalles. No necesita una implementación refinada; quiere probar la experiencia. Ahora mismo es un impedimento para el equipo, aunque hay otras incidencias más prioritarias.

Ambas tareas pueden quedar relegadas y son candidatas apropiadas para el agente en la nube. El agente puede trabajar de forma asíncrona mientras tú te ocupas de otras tareas y, después, puedes revisar su propuesta.

## Introducción al agente de GitHub Copilot en la nube

El [agente de GitHub Copilot en la nube](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede trabajar en segundo plano de forma parecida a un desarrollador. Puedes, por ejemplo, [asignar una incidencia de GitHub a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). El agente crea una PR en borrador, prepara el entorno y comienza el trabajo. Puedes consultar la sesión mientras está activa o cuando haya terminado; cuando la solución esté lista para revisión, te mencionará en la PR.

## La importancia de acotar las instrucciones

GitHub Copilot no hace desaparecer la necesidad de pensar. Incluso las tareas aparentemente sencillas pueden tener detalles complejos. [Acota con cuidado las tareas para el agente en la nube][cloud-agent-best-practices] y trátalo como un compañero de programación con IA: trabaja por etapas, aprende, experimenta y adapta el proceso. Los fundamentos del desarrollo de software no cambian al añadir IA generativa.

## Instrucciones personalizadas de este repositorio

Antes de asignar trabajo al agente, revisa en modo de solo lectura los archivos de instrucciones que ya hay en el repositorio:

- `.github/copilot-instructions.md`: revisa **Code standards**, en especial las convenciones de TypeScript y los comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observa el frontmatter `applyTo`, que aplica las instrucciones a `**/*.test.ts`.

En la PR de la incidencia `Code lacks documentation`, fíjate en los comentarios TSDoc, las convenciones de TypeScript y los encabezados de comentarios que proceden de estas instrucciones.

## Configura el entorno de desarrollo del agente

El agente utiliza [GitHub Actions][github-actions] para preparar el entorno. Puedes personalizarlo con `.github/workflows/copilot-setup-steps.yml`, que se ejecuta antes de que empiece a trabajar. El flujo de trabajo de este laboratorio instala Node.js y las dependencias, los navegadores de Playwright y prepara la base de datos SQLite migrada y con datos iniciales:

```yaml
name: "Copilot Setup Steps"

# Permite probar los pasos de configuración desde la pestaña Actions del repositorio
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Concede únicamente los permisos mínimos que necesitan estos pasos. Copilot recibirá su propio token para sus operaciones.
    permissions:
      # Si los pasos de configuración clonan el repositorio, por ejemplo, para instalar dependencias, necesitarán el permiso contents: read. Si no lo clonan, Copilot lo hará automáticamente al terminar estos pasos.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuración de la aplicación Astro con Node.js y Drizzle/libSQL
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra y prepara la base de datos SQLite local para que la compilación y las pruebas tengan datos
      - name: Set up the database
        run: npm run db:setup
```

El flujo tiene un trabajo `copilot-setup-steps`, que se ejecuta antes de que Copilot comience a trabajar en la pull request. El activador `workflow_dispatch` permite probarlo manualmente desde la pestaña **Actions** en lugar de esperar a que Copilot lo ejecute.

## Añade documentación

La deuda técnica relacionada con documentación suele quedar sin resolver, lo que dificulta el mantenimiento y la incorporación de nuevos desarrolladores. Asignarás al agente una incidencia para documentar las funciones exportadas y revisarás su trabajo más adelante:

1. Abre tu repositorio en GitHub.com.
2. Selecciona **Issues**.
3. Selecciona **New issue** para abrir el diálogo de creación.
4. Selecciona **Blank issue**.
5. Establece **Title** en `Code lacks documentation`.
6. Establece **Description** en:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. Selecciona **Create** para crear la incidencia.
8. En el panel derecho, selecciona **Assign to Copilot** para abrir el diálogo de asignación.

   ![Asignación de Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

   ![Detalles de asignación de Copilot a la incidencia](../../../_images/ex4-assign-copilot-details.png)

10. Selecciona la pestaña **Pull Requests**.
11. Abre la PR que se acaba de crear, cuyo título será similar a `[WIP]: Code lacks documentation`. Si aún no aparece, espera un momento y actualiza la página.
12. Espera a que Copilot cree una lista de tareas. Puede tardar varios minutos mientras configura el entorno (ejecuta el flujo de trabajo descrito antes), analiza el proyecto y determina un enfoque.
13. Revisa la lista y las tareas que va a completar.
14. Desplázate por la cronología de la PR y comprueba que Copilot ha empezado a trabajar en la incidencia.
15. Selecciona **View session**.

   ![Vista de la sesión de Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Es posible que debas actualizar la ventana para ver el indicador más reciente.

16. Recorre la sesión en directo para observar cómo Copilot explora el código, analiza el estado del proyecto, decide un plan y crea código.

El trabajo puede tardar varios minutos. Una ventaja del agente en la nube es que funciona de forma asíncrona y te permite ocuparte de otras tareas. Aprovecha esa posibilidad y asígnale otra incidencia.

## Añade una sección de juegos relacionados a la página de detalles

El agente permite dividir el trabajo: tú puedes encargarte de una tarea mientras él trabaja en otra. Asigna la solicitud del equipo de diseño:

1. Vuelve al repositorio en GitHub.com.
2. Selecciona **Issues**.
3. Selecciona **New issue**.
4. Selecciona **Blank issue**.
5. Establece **Title** en `Show related games on the game details page`.
6. Establece **Description** en:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. Selecciona **Create**.
8. En el panel derecho, selecciona **Assign to Copilot** para abrir el diálogo.

   ![Asignación de Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

Poco después verás el emoji 👀 en el primer comentario de la incidencia para indicar que Copilot está trabajando en ella.

![Copilot usa el emoji de ojos para indicar que está trabajando en la incidencia](../../../_images/ex4-issue-eyes-emoji.png)

El agente ya está trabajando en esta segunda solicitud. No es necesario supervisarlo continuamente; revisa el resultado cuando termine. Ahora puedes crear y usar agentes personalizados.

## Resumen y siguientes pasos

Has explorado el [agente de GitHub Copilot en la nube][copilot-agents]. Puedes asignar incidencias para que Copilot trabaje de forma asíncrona en deuda técnica, funcionalidades o migraciones entre frameworks.

En este ejercicio has personalizado el entorno para generar código, revisado cómo se ejecutan las operaciones de forma segura, aprendido a acotar incidencias y asignado trabajo a Copilot. Mientras el agente trabaja, puedes crear y usar agentes personalizados. El agente en la nube también puede usar [servidores MCP][cloud-agent-mcp] e instrucciones personalizadas.

## Recursos

- [Acerca del agente de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas para configurar el agente en la nube][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
