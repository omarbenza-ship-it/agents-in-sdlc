---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两节练习中，你让 Copilot 云智能体处理了三项不同任务，用于改进用户体验和添加功能。云智能体可以异步、自主地工作，但仍然需要监控这些任务。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个 mission control 中，可以查看所有拥有未关闭拉取请求（PR）的智能体任务、查看它执行的操作，甚至引导进行中的会话。

本课将介绍如何：

- 通过智能体页面监控云智能体任务。
- 在会话进行期间引导智能体添加新功能。

## 场景

将任务分配给智能体实现高对比度模式后，团队意识到也可以同时添加浅色模式。由于网站样式和开关功能都需要更新，因此将两项功能一起实现很合理。现在引导智能体同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

查看分配给 Copilot 云智能体的所有任务的当前状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 留意主面板和左侧面板中的任务列表，其中应该包括：
   - 为代码库补充文档。
   - 为游戏生成 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 为 Copilot 创建工作环境。
   - 设置 MCP 服务器。
   - 执行完成任务所需的其他步骤。

> [!NOTE]
> 列出的具体步骤会根据 Copilot 的工作状态和执行方案而变化。

4. 还可以查看右侧显示的拉取请求面板，了解 PR 和已更改文件。

## 引导云智能体

现在已经查看正在执行的任务，请求 Copilot 在实现高对比度模式时也添加浅色模式开关。

1. 选择与添加高对比度模式相关的会话。会话标题因 Copilot 采用的名称和当前工作状态而异。

    ![Mission control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到设置完成并开始执行任务。此时会出现类似下方的消息。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中突出显示“Steer active session while Copilot is working”对话框的屏幕截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认提示并将它纳入工作流程。

## 让 Copilot 完成工作

和之前一样，Copilot 会继续处理更新后的任务！它会先完成发送消息时正在执行的步骤，再将新请求加入工作流程。

整个过程需要几分钟，可以借此时间回顾到目前为止的学习内容。

## 总结与后续步骤

本课介绍了 Copilot 智能体页面，这是监控和引导 GitHub Copilot 云智能体任务的中心位置。通过 mission control，可以跟踪所有进行中和已完成的任务、审查工作，并重定向正在进行的任务以调整范围或提供补充指导。

本课中，你：

- 使用 mission control 和智能体页面监控了云智能体任务。
- 重定向了进行中的会话，请求添加其他功能。

Copilot 正在完成无障碍功能，接下来可以[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
