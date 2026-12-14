---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

使用智能体模式时，GitHub Copilot 会自主探索代码库、提出变更、编辑文件并运行命令。由于这些工作会实时发生在你的计算机上，VS Code 中的 Copilot Chat 会持续显示每次工具调用和文件编辑。你可以内联审查差异、接受或拒绝单项变更，并通过后续提示引导对话，在不离开编辑器的情况下完善或扩展工作。

本练习将：

- 实时监控无障碍智能体的工作；
- 审查并接受提议的文件编辑；
- 在会话进行期间引导智能体，在高对比度模式之外添加浅色模式切换开关。

## 场景

你在[练习 4][previous-lesson]中使用的无障碍自定义智能体正在实现高对比度模式。工作进行期间，设计团队提出了额外需求：他们也希望增加浅色模式切换开关，供觉得默认主题太暗的用户使用。与其从头开始新对话，不如引导现有会话扩展工作范围。

## 监控 Copilot 的进度

Copilot Chat 视图会显示智能体执行的每个步骤，包括探索的文件、运行的命令和提出的编辑。每项文件编辑都会在聊天中内联显示差异和 **Keep** / **Undo** 控件。

1. 返回练习 4 中使用的 Copilot Chat 视图。
2. 智能体工作时，滚动聊天记录，查看每次工具调用。你会看到文件读取、文件编辑以及智能体请求运行的终端命令。
3. 智能体提出文件编辑时，差异会内联显示：
   - 选择 **Keep** 接受变更；
   - 选择 **Undo** 还原变更，让智能体重新尝试。
4. 也可以打开聊天顶部的 **Files changed** 指示器，查看智能体在本次会话中修改的所有文件。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），智能体会暂停并显示 **Allow** 提示。只批准你认可的命令。

5. 等待智能体完成高对比度模式。完成后，它会显示总结变更的最终消息。

## 引导智能体添加浅色模式

高对比度模式完成后，可以在同一对话中继续添加浅色模式切换开关。由于仍在同一个聊天会话中，智能体会保留之前工作的上下文，包括修改的组件、使用的样式方案和设置的本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 智能体会继续工作，探索已进行的变更并提出浅色模式相关更新。
3. 像审查高对比度模式一样，检查每项新编辑，并使用 **Keep** 或 **Undo**。
4. 如果智能体的实现方向不符合预期，例如试图以你不喜欢的方式重构切换 UI，可以选择聊天输入框旁的 **Stop** 按钮停止任务，然后发送澄清提示。

> [!TIP]
> 引导正在进行的会话比从头开始更快。可以用后续提示调整工作（“简化 CSS——使用 CSS 变量，不要重复选择器”）、纠正方向（“不要新增第三个开关，把浅色模式集成到现有设置面板”）或扩展范围（“为两个开关添加键盘快捷键”）。

## 审查工作集

提交变更前，快速检查智能体修改的所有内容。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 审查所有变更文件。你应该能看到 Astro 组件、样式和相关测试的更新。
3. 打开几个已变更文件并查看差异。确认其中体现了自定义智能体所要求的无障碍模式，包括 ARIA 属性、键盘导航、语义化 HTML 和通过本地存储持久化设置。
4. 确认满意后，在 Source Control 面板中暂存并提交变更。下一课会发布这些变更。

## 总结和后续步骤

你使用 Copilot Chat 智能体模式监控并引导了正在进行的会话：逐项审查文件编辑、接受或拒绝变更，并发送后续提示来扩展工作，同时保留原有上下文。

本课介绍了以下内容：

- 实时监控智能体工作；
- 接受或拒绝单项文件编辑；
- 使用后续提示引导正在进行的会话。

在[下一课][next-lesson]中，你将把无障碍功能作为拉取请求发布，并审查本地自定义智能体在整个实验中的工作。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
