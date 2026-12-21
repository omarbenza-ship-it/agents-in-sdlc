---
title: "Exercício 6 - Iterar no trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
next: false
---

| [← Exercício anterior: Monitorar e gerenciar agentes][previous-lesson] |
| :-- |

## Revisar o trabalho

Ao longo deste laboratório, você trabalhou com o GitHub Copilot em várias tarefas para melhorar a experiência de uso. Usou o modo agente para adicionar filtragem ao cliente e ao servidor, o servidor MCP do Playwright para testar manualmente a funcionalidade no navegador e, depois, um agente personalizado para implementar recursos de acessibilidade — controles para alternar os modos de alto contraste e claro. Você também orientou a sessão em andamento para ampliar o trabalho. Agora é hora de publicar as alterações locais e revisá-las como a equipe faria.

### Cenário

Os fundamentos do design de software e do DevOps não mudam com a inclusão da IA generativa. Você ainda precisa de um ciclo de revisão real para tudo o que o Copilot produz. Vamos enviar as alterações de acessibilidade do Codespace, abrir um pull request e examinar o diff antes de envolver o restante da equipe.

## Publicar os recursos de acessibilidade

Os controles dos modos de alto contraste e claro que você implementou com o agente personalizado de acessibilidade nos [Exercícios 4][exercise-4] e [5][exercise-5] estão no Codespace como alterações com commit. Vamos enviá-las para uma branch e abrir um pull request para que o restante da equipe possa revisá-las.

1. Volte ao Codespace.
2. Abra a exibição **Source Control** no VS Code.
3. Confirme se as alterações de acessibilidade foram incluídas em commits. Se houver alterações do Exercício 5 sem commit, prepare-as e faça commit agora com uma mensagem descritiva, como `Add high-contrast and light-mode toggles`.
4. Publique a branch selecionando **Publish Branch** (ou use o menu **...** → **Push**).
5. O VS Code oferecerá a opção de abrir a branch no github.com. Aceite ou acesse o repositório manualmente e selecione **Compare & pull request** no banner da branch.
6. Defina um título claro, por exemplo, `Add high-contrast and light-mode toggles`, e uma descrição breve que explique o que foi feito e por quê.
7. Selecione **Create pull request**.
8. Quando o PR estiver aberto, selecione a guia **Files changed** para revisar as alterações de ponta a ponta. Preste atenção especial a:
   - componentes da interface para alternar entre os modos.
   - uso do armazenamento local do navegador para persistir as preferências.
   - mudanças de CSS ou estilo para os modos de alto contraste e claro.
   - atributos de acessibilidade, como rótulos ARIA e navegação pelo teclado.
   - código JavaScript/TypeScript que gerencia a alternância entre os modos.

9. Volte à guia **Conversation**.
10. Se houver workflows aguardando aprovação, selecione **Approve and run workflows**.

    ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

11. Aguarde a conclusão dos workflows. Se tudo correr bem, eles serão aprovados.

> [!TIP]
> Quer uma segunda opinião sobre o trabalho de acessibilidade? Mencione `@copilot` em um comentário no PR e peça algo como "revise este PR em busca de outros problemas relacionados às WCAG" ou "sugira melhorias para a navegação pelo teclado". O Copilot iniciará uma nova sessão para responder ao comentário.

## Exercício opcional - continuar explorando localmente

Trabalhar de forma iterativa com um agente no IDE é uma habilidade que se desenvolve com a prática. Algumas ideias para sessões futuras no VS Code:

- criar um formulário de interesse para apoiadores na página de detalhes do jogo.
- implementar paginação na lista de jogos.
- adicionar validação de entrada e tratamento de erros aos helpers de acesso a dados em `src/lib/`.
- ampliar o escopo do agente de acessibilidade — por exemplo, verificar a ordem de foco do teclado em todo o site.

## Resumo

Parabéns — você concluiu o percurso do VS Code! Neste laboratório, você:

- **Usou o MCP do Playwright para testar a funcionalidade manualmente.** Adicionou o servidor MCP do Playwright e deixou o Copilot controlar um navegador para verificar a filtragem antes de abrir um pull request.
- **Orientou o modo agente para coordenar mudanças em toda a stack.** Adicionou uma funcionalidade de filtragem que envolveu o cliente, o servidor e os testes em uma única sessão.
- **Usou um agente personalizado.** Selecionou o agente personalizado de acessibilidade e observou a implementação do modo de alto contraste na base de código.
- **Gerenciou e orientou uma sessão de agente.** Revisou as alterações propostas no editor, aceitou as desejadas e ampliou a sessão com um pedido para adicionar o modo claro.
- **Concluiu o ciclo com um pull request.** Publicou o trabalho local e revisou todas as mudanças como a equipe faria.

## Revisão e próximos passos

Este é o fim do percurso obrigatório do VS Code. Você pode parar aqui com o workshop concluído.

Se quiser conhecer melhor os recursos de agente do Copilot, os outros percursos apresentam cenários relacionados em ambientes diferentes:

- 💻 **[Percurso da CLI](../../cli/)** — entregue duas mudanças revisadas pelo terminal com os modos Plan e Autopilot, skills, um agente de QA personalizado, MCP do Playwright, Agent Merge e uma transferência contextual opcional.
- ☁️ **[Percurso do agente de nuvem](../../cloud/)** — concentre-se em atribuir issues ao agente de nuvem, acompanhar sessões na página de agentes e iterar de forma assíncrona nos pull requests.

Você também pode continuar desenvolvendo o trabalho iniciado aqui. O [awesome-copilot][awesome-copilot] oferece arquivos de instruções, agentes personalizados e skills que podem ser adaptados aos seus projetos.

Como extensão opcional, [Opcional: Incorporar o Foundry][exercise-7] usa o VS Code e o Microsoft Foundry Toolkit para preparar um modelo, implantar um Backer Concierge e conectá-lo ao site.

## Recursos

- [GitHub Copilot][github-copilot]
- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo agente][agent-mode]

---

| [← Exercício anterior: Monitorar e gerenciar agentes][previous-lesson] |
|:--|

[previous-lesson]: ../5-managing-agents/
[exercise-4]: ../4-custom-agents/
[exercise-5]: ../5-managing-agents/
[exercise-7]: ../7-foundry-toolkit/
[github-copilot]: https://github.com/features/copilot
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[awesome-copilot]: https://github.com/github/awesome-copilot
