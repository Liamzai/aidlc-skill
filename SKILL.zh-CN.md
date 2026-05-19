---
name: aidlc-methodology
description: 当用户希望应用 AI-DLC（AI 驱动开发生命周期）方法论梳理产品需求、评审 PRD、做分阶段软件规划、工程交接，或运行自适应的 Inception/Construction 工作流时使用。触发词包括 "review this PRD"、"shape this requirement"、"write a PRD"、"engineering handoff"、"scope this feature"、"PRD 评审"、"需求梳理"、"需求拆解"、"工程交接"、"scope clarification"、"acceptance criteria"、"question file"。最适合需要在写代码前做范围澄清、问题清单、PRD、验收标准、风险评审与实现交接的产品经理和技术负责人。
---

> **注意**：本文件是 `SKILL.md` 的人类可读中文镜像翻译，**不会被 Agent 加载执行**。Agent 只会读取 `SKILL.md`。修改时请保持两个文件同步。

# AI-DLC 方法论

## 目的

使用本 Skill 运行一个受 AI-DLC 启发的工作流，用于产品和软件开发工作。默认姿态是面向 PM：先澄清范围，产出可沉淀的产品文档，准备工程交接，**只有在用户明确要求时才进入实现阶段**。

这里的 AI-DLC 指的是：自适应工作流、人工审批门、可沉淀的产物、可追溯的决策。不要把它理解为"允许直接冲进代码"。

## 默认模式

除非用户明确要求实现代码，否则默认进入 **Inception + PM 交接**。

正常流程：

1. 理解用户意图与现有材料。
2. 澄清功能边界与非目标。
3. 当存在缺失决策时，创建或更新问题清单文件。
4. 产出 PRD、评审报告、用户故事、验收标准或交接材料。
5. 在进入工程规划前征求明确批准。
6. 仅当用户明确要求实现时才进入 Construction。

## 源加载

如果任务要求严格遵循官方 AI-DLC 规则，按以下顺序查找本地 `aidlc-workflows` 仓库：

1. `$AIDLC_WORKFLOWS_DIR`
2. `./aidlc-workflows`
3. `~/aidlc-workflows`

找到后，以其为权威源，仅加载当前阶段所需的具体规则文件。**永远不要修改外部 `aidlc-workflows` 仓库内的文件**。

如果没有找到本地仓库，则使用本 Skill 内置的 references，并简短说明当前工作流使用的是 Skill 内置的概括版指导，而非本地加载的官方规则。

源链接与加载说明见 `references/source-map.md`。

## 工作流选择

选择**能安全处理请求的最轻量工作流**。

- **PRD 评审**：阅读目标文档，识别边界 / 逻辑 / 风险方面的缺口，先产出 findings。
- **PRD 改写**：先澄清范围，必要时生成问题清单，然后用 `templates/prd.zh-CN.md` 写一份干净的 PRD。
- **新需求梳理**：先创建问题清单，然后综合产出需求与验收标准。
- **工程交接**：将已批准的产品需求转化为实现单元、依赖、待解决问题和测试覆盖。
- **实现**：仅在用户明确批准之后；在编辑任何文件之前必须先产出代码生成计划。

阶段与子阶段选择见 `references/phase-stage-matrix.md`。

## 产物规则

当用户希望走分阶段工作流或可沉淀交接时，将过程产物放入 `aidlc-docs/`：

```text
aidlc-docs/
├── aidlc-state.md
├── audit.md
├── inception/
└── construction/
```

对一次性评审或轻量 PM 写作，可以直接回答，或者只产出一个 Markdown 文件（哪种更贴合用户请求就用哪种）。

**应用代码必须放在 `aidlc-docs/` 之外。** 产品文档、问题清单、规划、评审、交接材料应放在 `aidlc-docs/` 或用户指定的文档路径下。

产物期望见 `references/artifact-contracts.md`。

## 问题清单

当关键决策缺失时，创建一份问题清单文件，而不是把决策散布在聊天里。

使用 `templates/question-file.zh-CN.md`，并包含：

- 尽可能提供多选项
- 每个问题包含一个 `X) 其他` 选项
- 每个问题包含一个 `[Answer]:` 字段
- 简洁的"为什么需要回答"说明问题的重要性

创建问题清单后，停下来请用户填写文件或在聊天中回答。当答案就绪后，在继续之前重新读取文件。

## 审批门

在重要阶段边界，呈现两个选项：

- 请求修改（Request Changes）
- 批准并继续（Approve and Continue）

除非用户明确批准或给出清晰的继续指令，**不要**进入下一个主要阶段。

## 面向 PM 的评审姿态

评审产品文档时，按产品/工程交接评审者的姿态：

- 先列 findings，按严重性排序
- 范围漂移与非目标
- 缺失的假设
- 身份、权限、数据、集成相关风险
- 验收标准质量
- 未解决的依赖与责任问题

需要结构化报告时使用 `templates/review-report.zh-CN.md`。

## 语言

本 Skill 是双语的。根据用户的 prompt 和被评审的文档判断输出语言：

- 如果用户主要使用中文，或被评审的 PRD 是中文，优先使用 `templates/` 中的 `.zh-CN.md` 变体，输出中文产物。
- 如果输入是英文，使用默认的英文模板。
- 如果输入是混合的，在起草前先问一次。

每个模板都有一个并行的 `*.zh-CN.md` 文件。references 中翻译有价值的也提供了 `.zh-CN.md` 变体。**英文文件是行为权威源**；中文文件是本地化输出形状和人类可读的镜像。

## 工作示例

完整的工作示例（第三方 SSO 登录功能）展示了如何把方法论应用到一个真实形状的需求，见 `references/example-third-party-sso.md`（或 `references/example-third-party-sso.zh-CN.md`）。它演示了范围边界、身份绑定模型、问题清单、工程单元——把这种形状改造到你自己的领域即可。

## 上下文与续作

恢复一个分阶段工作流时：

1. 如果 `aidlc-docs/aidlc-state.md` 存在，先读它。
2. 找到第一个未完成的阶段。
3. 读对应的规划或产物。
4. 从该点继续，**不要**重新生成已完成的工作（除非用户要求）。

## 开源兼容性

保持本 Skill 与 Claude Code、Codex 兼容：

- 必需入口是 `SKILL.md`
- frontmatter 仅使用 `name` 和 `description` 两个必填字段
- 详细指导放在 `references/`
- 可复用的输出形状放在 `templates/`
- 避免工具特定的假设，除非显式标记为可选
