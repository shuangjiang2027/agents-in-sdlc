---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两项练习中，你让 Copilot 云智能体处理了三个旨在改善用户体验和添加功能的任务。云智能体可以异步自主工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个控制中心，可以查看所有具有未关闭拉取请求（PR）的智能体任务，查看它们执行的操作，甚至可以引导正在进行的会话。

本课将完成以下内容：

- 查看智能体页面，监控云智能体任务。
- 引导正在进行的会话，请求添加其他功能。

## 场景

将创建高对比度模式的任务分配给智能体后，团队意识到也可以顺便添加浅色模式。由于智能体已经在更新网站样式并添加切换功能，因此将这项功能一并纳入很合理。现在引导智能体，要求它同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的所有任务的状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。这里应包含你分配给 Copilot 的任务，例如：
   - 更新代码库文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一项正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 为 Copilot 创建工作环境。
   - 设置 MCP 服务器。
   - 执行完成分配任务所需的各种步骤。

> [!NOTE]
> 列出的具体步骤会根据 Copilot 的工作状态和处理方式而有所不同。

4. 另请留意右侧的拉取请求（PR）面板。你可以通过该面板查看 PR 和已更改的文件，以便进一步监控。

## 引导云智能体

查看正在进行的任务后，现在要求 Copilot 在处理高对比度模式时，也添加浅色模式切换开关。

1. 选择用于添加高对比度模式的会话。确切标题会根据 Copilot 使用的名称和当前工作状态而有所不同。

    ![控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 等待几分钟，直到会话显示设置已完成并开始执行任务。出现类似下方的消息时，就表示已开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示词：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中突出显示“Steer active session while Copilot is working”对话框的截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示词。
5. 留意 Copilot 如何确认收到提示词，并将它纳入当前工作流程。

## 让 Copilot 继续工作

与之前一样，Copilot 会继续处理更新后的任务！它会先完成发送消息时正在执行的步骤，再将新请求纳入工作流程。

这同样需要几分钟，可以利用这段时间回顾目前学到和探索的内容。

## 总结与后续步骤

本课介绍了 Copilot 智能体页面，即监控和引导 GitHub Copilot 云智能体任务的中心位置。在此控制中心中，可以跟踪所有正在进行和已完成的任务、审查已完成的工作，还可以重定向正在进行的任务，调整范围或补充指导。

本课介绍了以下内容：

- 使用控制中心和智能体页面监控云智能体任务。
- 重定向正在进行的会话，请求添加其他功能。

Copilot 正在完成无障碍功能。接下来，[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
