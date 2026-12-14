---
title: "课程 3 - 智能体模式：计划和自动驾驶"
description: "使用 Plan 确认方案，使用 Autopilot 根据 issue 实现筛选功能，并在 Interactive 模式下审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们已经在项目中添加了一个小功能，但更大的变更需要更完善的流程。GitHub Copilot CLI 可以融入组织现有的工作流程，帮助我们以正确方式构建正确功能。本课是多个课程中的第一课，将按照典型的智能体驱动开发流程，从 issue 开始实现新功能，确保代码有效、功能符合预期，并最终成功合并到项目中。

> [!NOTE]
> 后续功能开发会继续使用同一对话和分支。通常会为不同类型的文件创建不同分支或 PR，但本研讨会会略过这些步骤，以便专注于核心概念。

本课将：

- 从 GitHub issue 启动新的 Copilot 对话；
- 在 Plan 模式中明确需求；
- 使用 Autopilot 模式实现新功能；
- 审查代码；
- 在转发端口的浏览器中手动验证功能。

接下来还会更新存储库说明、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体并创建功能 PR。

## 场景

Tailspin Toys 的游戏目录不断扩充，访客需要按类别和发行商筛选游戏。待办事项中的 issue 描述了该功能，但组合类别等细节需要在编码前确定。你将使用 Plan 模式解决这些决策，然后授权 Autopilot 执行范围明确的实现。

## 背景

在开发流程中引入 AI 编码智能体并不会改变基本原则，甚至会让这些原则更加重要！大多数开发者的流程大致如下：

1. 从描述待完成工作的 issue 开始。
2. 规划需要构建的内容。
3. 编写并审查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求 (PR)。
7. 代码通过审查且持续集成流程成功后，合并代码。

> [!NOTE]
> 具体流程会因团队和组织而异，但大多数流程都与上述方式类似。

遵循这种标准流程，可以确保 AI 生成的代码满足需求，并像手写代码一样经过审查和验证。

## 对话模式

**对话模式**决定智能体拥有多少自主权。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 可在模式之间切换：

- **Interactive**：你与智能体协作。智能体提出变更建议，并等待你的输入后再继续。
- **Plan**：智能体先创建计划，但不能编辑项目文件。
- **Autopilot**：智能体自主编写代码、运行测试并迭代，直到完成任务。

先使用 Plan 模式审查计划，然后使用 Autopilot 实现计划。

## 从 issue 开始

开始筛选功能前，返回 Codespace，确认存储库和终端已准备就绪。

1. 返回 Codespace。如果已停止，请重新启动后再继续。
2. 确认星级评分 PR 已合并。
3. 如果终端尚未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，然后为筛选功能创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按两次 <kbd>Tab</kbd> 打开 **Issues** 选项卡。
7. 按 <kbd>A</kbd> 显示所有 issues。
8. 使用方向键选中标题为 **Allow users to filter games by category and publisher** 的 issue。
9. 按 <kbd>C</kbd> 将 issue 添加到提示中，并返回 **Session** 选项卡。

提示现在会以 `#7`（或类似编号）开头。使用 `#` 可以将 GitHub issue 或拉取请求 (PR) 添加到上下文中。

## 规划筛选功能

规划可以先明确功能实现方法或任务步骤，再交给 Copilot 执行。对于复杂工作，花些时间规划总是值得的。现在切换到计划模式，请 Copilot 创建计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Plan 模式。确认提示下方的模式指示器显示 **Plan**。
2. 在上一步添加的 issue 引用后输入以下提示：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 会开始创建计划：先探索项目，再确定最佳方案。

3. Copilot 可能会询问筛选功能应该如何工作。根据你的偏好回答，没有标准答案。
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动审查计划。
6. 如果计划中的任何部分不符合你的决定，请要求 Copilot 修改。

## 批准 Autopilot

计划已经编写并审查，现在开始实现。使用 Autopilot 让 Copilot 执行任务。

Autopilot 会让 Copilot 持续迭代，直到它认为问题已经解决。

1. 选择 **Accept plan and build on autopilot (recommended)**，或当前版本中含义相同的选项。
2. 确认提示下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 如何根据计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准计划后，Copilot 可能会立即开始实现，因此请先审查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决设置问题，再将检查视为已完成。

## 审查并验证实现

生成代码后，和其他代码一样，合并前需要审查。检查代码并运行网站，确认一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Interactive 模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`，检查筛选功能实现和测试。
3. 对照 issue 和规划时确定的要求检查结果。
4. 审查代码后，按 <kbd>Esc</kbd> 退出差异视图。
5. 检查项目检查的结果，并让 Copilot 修复任何失败项。

## 体验新功能

代码看起来没问题，但运行是否正常？像之前一样启动应用，然后通过 Codespaces 转发端口访问网站。

1. 让 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 尝试按类别筛选、按发行商筛选，以及计划中确定的组合筛选。
4. 确认重置行为和无结果时的行为符合 issue 和你的决定。
5. 返回 Codespace，让 Copilot 停止它启动的开发服务器。

## 总结和后续步骤

你使用不同的对话模式构建并审查了功能。本课中，你：

- 从 GitHub issue 启动新的 Copilot 对话；
- 在 Plan 模式中明确需求；
- 使用 Autopilot 模式实现功能；
- 审查代码；
- 在转发端口的浏览器中手动验证功能。

接下来，[使用自定义说明][next-lesson]，深入了解如何让代码遵循书面规范。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
