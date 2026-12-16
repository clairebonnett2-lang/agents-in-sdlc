---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "查看仓库指令、添加文档标准，并将其应用到筛选功能代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要按照特定方式完成，就应确保 Copilot 能获取相应指导。[指令文件][instruction-files]不仅说明您希望生成什么代码，也说明代码应该如何组织。现在筛选功能已经完成，接下来将查看 Copilot 使用的指令、添加一项文档标准，并将其应用到代码中。

本课将学习如何：

- 了解仓库指令和按路径限定的指令文件如何传递给智能体。
- 更新指令文件，确保遵循编码标准。
- 查看指令文件对代码的影响。

## 场景

Tailspin Toys 和其他优秀的开发团队一样，制定了一套开发实践指南和要求，包括：

- 注释应解释意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 记录用途、参数和返回值（如果函数有可注入的 `db` 参数，也要记录）。
- 可复用的 Astro 组件应说明其 `Props` 接口；相关代码更改时，注释也应保持更新。
- 应保留现有格式和 lint 指引。

通过使用指令文件，可以确保 Copilot 获取正确信息，并按照这些实践要求完成任务。

## 指令文件

自定义指令可向 Copilot 提供上下文和偏好设置，帮助它更好地理解编码风格和要求。借助这些强大的功能，可以引导 Copilot 提供更相关的建议和代码片段。您可以指定首选的编码约定、库，甚至希望添加的注释类型。指令既可以适用于整个仓库，也可以针对特定文件类型或任务。

指令文件分为两类：

- `.github/copilot-instructions.md` 是一个指令文件，会随该仓库的**每个**请求发送给 Copilot。此文件应包含适用于大多数请求的项目级信息。
- `.github/instructions/*.instructions.md` 文件可为特定语言、文件类型或任务提供指导。

> [!NOTE]
> 其他指令格式及其支持情况会因环境而异。依赖特定格式前，请查阅[自定义指令支持参考][custom-instructions-support]。

## 浏览本项目中的自定义指令文件

为帮助您快速开始，入门项目已包含一组指令文件。在更改之前，先查看现有文件并了解其作用。

1. 返回 Codespace。
2. 在 Codespaces 编辑器中（而不是终端中）打开 `.github/copilot-instructions.md`。
3. 浏览文件，留意项目简介和编码指导。这些指令适用于您在此仓库中与 Copilot 的所有交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。注意其中有针对 Astro 文件、Drizzle 数据层、测试等方面的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它设置了一个 glob，用来确定指令适用的文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，留意其中指向其他指令文件和项目现有文件的链接。这样可以将较大的指令集拆分成更小、可重复使用的文件，也可以在生成代码时让 Copilot 参考具体示例。

## 更新指令文件以符合团队指南

现有文件是不错的起点，但仍有一处不足。我们将修改核心 `copilot-instructions.md` 文件，确保新生成的 TypeScript 代码包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，该部分应位于第 35 行附近。
2. 在此部分最后添加以下项目符号：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存！

## 使用更新后的指导

Copilot CLI 会在启动会话时加载仓库指令。保存更新后的指令后，退出并恢复筛选会话，这样 Copilot 就能在保留功能上下文的同时应用新指导。

1. 如果筛选会话仍处于打开状态，请输入 `/exit` 关闭。Copilot CLI 会自动保存会话。
2. 在仓库根目录的 `game-filters-cli` 分支上，恢复已保存的会话：

   ```bash
   copilot --resume
   ```

   如果系统提示，请选择筛选会话，并确认当前检出的是 `game-filters-cli` 分支。
3. 要求 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff` 并查看已更改的 TypeScript 文件。留意新生成的 TSDoc 注释，并确认其准确说明了代码。

## 总结和后续步骤

您已了解 Copilot CLI 如何从指令文件获取上下文，并将一项新标准应用到功能中。本课中，您：

- 了解了仓库指令和按路径限定的指令文件如何传递给智能体。
- 更新了指令文件，确保遵循编码标准。
- 查看了指令文件对代码的影响。

接下来，[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保 lint 和测试能够一致地运行。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot — 指令文件合集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
