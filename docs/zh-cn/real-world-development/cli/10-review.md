---
title: "第 10 课 - 总结和后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义设置和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

您已在 Tailspin Toys 的连续工作流中使用 GitHub Copilot CLI。本系列中，您：

- 准备 Codespace、安装 Copilot CLI、探索项目并找到已创建的筛选问题。
- 添加星级评分、在转发的浏览器中审查结果，并手动合并了第一个拉取请求（PR）。
- 从筛选问题开始，在 Plan 模式中确定方案、在 Autopilot 模式中构建功能，并在 Interactive 模式中审查代码。
- 使用自定义指令引导智能体，然后自定义现有的 `quality-checks` 技能，并使用它运行单元测试、lint 和类型检查。
- 添加 Playwright Model Context Protocol (MCP) 服务器，并用它在真实浏览器中探索筛选功能。
- 创建并选择质量保证（QA）自定义智能体，评估需求、覆盖率、技能运行结果和浏览器验证证据。
- 审查完整的筛选功能更改，并授权 Agent Merge 合并筛选 PR。
- 探索用于上下文、模型、会话共享和可选云委派的斜杠命令。

## 交付的更改

本研讨会有两个 PR 阶段，每个阶段都基于更新后的 `main` 分支创建独立分支：

1. **星级评分：** 在游戏卡片上显示现有的 `starRating` 和明确的未评分状态。
2. **筛选和质量工作流：** 实现筛选功能、更新指令并将其应用于功能、自定义 `quality-checks` 报告、创建 QA 配置，并添加相关测试。

从规划筛选功能到创建 PR，您一直使用同一个会话和分支。为简化本研讨会流程，所有这些工作都合并在一个 PR 中。

## 不同类型的验证

您通过多种方式检查代码：自动化测试、亲自在浏览器中检查，以及使用 MCP 让 Copilot 探索浏览器。`quality-checks` 技能运行单元测试、lint 和类型检查，并按您新配置的格式报告结果。QA 会将这些结果与需求和测试覆盖率审查结合起来，再交付 PR。

新增测试应解决实际存在的缺口；QA 运行后不需要新增测试也可能是正确结果。授权合并前，请审查代码和验证证据。更改代码后，应重新生成受影响的验证证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作方式。在本研讨会中，您更新了指令、自定义技能、创建 QA 配置并设置 MCP 服务器。这些自定义设置可以在不同会话之间重复使用，也可以根据团队需求调整。指令定义标准，技能描述可重复执行的任务，自定义智能体定义专用角色，MCP 服务器连接外部工具。请检查实际更改和工具结果，而不只是智能体的总结。

根据任务选择合适的**模式和模型**。使用 **Plan** 先制定方案，使用 **Interactive** 参与范围明确的更改，使用 **Autopilot** 处理范围清晰的任务。日常编辑可选择更快的模型，复杂任务则选择能力更强的模型。

上下文仍然和基础设施一样重要。清晰说明要构建**什么**、**为什么**构建，以及**如何**构建，会显著影响输出结果。

## 继续探索

您已完成核心工作流。还可以进一步了解以下 CLI 功能：

- `/review`：让代码审查智能体分析更改。
- `/rubber-duck`：讨论问题并获得另一种思路。
- `/fleet`：并行协调相互独立的子任务。
- `/worktree`：隔离单独任务。
- `/delegate`：将任务交给 Copilot 云智能体。

## 后续步骤

要提升对任何工具的熟练度，最好的办法就是持续使用！可以用它编写生产代码、兴趣项目代码，或实现一个多年来一直想做却没时间开始的小应用。与团队分享经验，也向团队成员学习。和往常一样，别忘了探索文档。

如果想继续从终端扩展 Tailspin Toys，可以学习可选的 [Foundry Backer Concierge 系列][foundry]。要比较其他环境，可以探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
