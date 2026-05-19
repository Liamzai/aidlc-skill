# AI-DLC 方法论 Skill

[English](README.md) · **简体中文**

一个面向 PM 的 **Agent Skill**，把 [AWS AI-DLC](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/)（AI-Driven Development Life Cycle）工作流带进 Claude Code 和 Codex。当你希望 AI 助手帮你**澄清范围、写或评审 PRD、生成问题清单、准备工程交接**，又**不希望它直接冲进代码**时使用。

> 这是一个**独立的、受 AI-DLC 启发的适配实现**，**不是** AWS 官方产物，**未被 AWS 背书**。上游参考：[`awslabs/aidlc-workflows`](https://github.com/awslabs/aidlc-workflows)（MIT-0 协议）。

## 它能做什么

被触发后，Skill 会：

1. 识别请求是新需求、PRD 评审、改写还是实现。
2. 选择**能安全处理请求的最轻工作流**。
3. 当关键决策缺失时，生成**问题清单文件**——而不是把决策散落在聊天里。
4. 使用内置模板产出 **PRD**、**评审报告**或**工程交接**。
5. 在每个主要阶段边界停下来，征求 `请求修改 / 批准并继续`。
6. **仅当用户明确要求时**才进入 Construction（代码规划 + 实现）。

产物写到用户工作区的 `aidlc-docs/` 目录下，使交接可沉淀、可恢复。

## 安装

### Claude Code

把这个目录复制到你的 skills 目录：

```bash
# 全局
cp -R aidlc-methodology ~/.claude/skills/

# 或仅当前项目
mkdir -p .claude/skills && cp -R aidlc-methodology .claude/skills/
```

Claude Code 下次启动会自动识别。用描述你工作的方式触发（如"评审一下这个 PRD"、"用 AI-DLC 帮我梳理这个需求"）。

### Codex

`agents/openai.yaml` 为支持 skill manifest 的 Codex 环境暴露了显示名和默认 prompt。把目录放到你的 Codex 客户端查找 skill 的位置即可。

## 目录结构

```text
aidlc-methodology/
├── SKILL.md                          # Agent 加载的入口与规则（权威源）
├── SKILL.zh-CN.md                    # 人类可读的中文镜像翻译
├── agents/
│   └── openai.yaml                   # 可选的 Codex manifest
├── references/
│   ├── phase-stage-matrix.md         # 何时运行哪个阶段
│   ├── phase-stage-matrix.zh-CN.md
│   ├── pm-workflow.md                # 面向 PM 的模式与默认值
│   ├── pm-workflow.zh-CN.md
│   ├── artifact-contracts.md         # aidlc-docs/ 目录契约
│   ├── interaction-patterns.md       # 问题清单、审批门、续作
│   ├── source-map.md                 # 如何回落到官方规则
│   ├── example-third-party-sso.md    # 完整工作示例
│   └── example-third-party-sso.zh-CN.md
└── templates/
    ├── prd.md / prd.zh-CN.md
    ├── question-file.md / question-file.zh-CN.md
    ├── review-report.md / review-report.zh-CN.md
    └── engineering-handoff.md / engineering-handoff.zh-CN.md
```

## 如何触发

Skill 已针对以下触发词调优（中英文）：

- "Apply AI-DLC to ..."
- "Review this PRD" / "PRD 评审" / "审一下这个 PRD"
- "Shape this requirement" / "需求梳理" / "需求拆解"
- "Prepare an engineering handoff" / "工程交接"
- "Scope this feature" / "划一下范围"
- "Generate a question file" / "出一个问题清单"

Skill 默认采取 PM 姿态。如果你希望它规划或写代码，请明确说明——内置的停止条件会避免它自行漂移到实现阶段。

## 语言行为

Skill 是双语的：

- 输入主要是中文 → 输出使用 `*.zh-CN.md` 模板，产物用中文写。
- 输入是英文 → 使用默认英文模板。
- 输入是混合的 → 起草前问一次。

英文文件是行为权威源；中文文件是本地化输出形状和人类可读的镜像。

## 定制

Skill 故意保持通用。要适配你的团队：

- **模板**（`templates/*.md`、`templates/*.zh-CN.md`）是起始形状——fork 它们以匹配你团队的 PRD 约定、JIRA/Linear 字段或上线检查清单。
- **工作示例**（`references/example-third-party-sso.md`）是第三方 SSO 的演示。在你自己的 fork 中加入你最常做的需求类型作为额外示例。
- **PM 默认值**（`references/pm-workflow.md`）包含语言与提问风格的指南——按你的团队风格调整。

要更高保真，保留一份 [`awslabs/aidlc-workflows`](https://github.com/awslabs/aidlc-workflows) 的本地检出，并把 `AIDLC_WORKFLOWS_DIR` 指到它。Skill 在存在时会加载官方规则，不存在时回落到内置概括。

## 兼容性

- Claude Code（skills）
- Codex（通过 `agents/openai.yaml`）
- 任何遵循 [Agent Skill](https://github.com/anthropics/skills) 约定（`SKILL.md` + 配套文件）的 AI 客户端

frontmatter 只使用 `name` 和 `description`，最大化可移植性。

## License

MIT —— 见 [LICENSE](LICENSE)。

本 Skill 是 AI-DLC 方法论的独立改编。官方上游工作流文件版权归 Amazon Web Services 所有，遵循 MIT-0 协议（MIT No Attribution），见 [`awslabs/aidlc-workflows`](https://github.com/awslabs/aidlc-workflows)。MIT-0 在法律上不要求署名，本项目自愿致谢上游。本 Skill **不是** AWS 官方产物，**未被 AWS 背书**。

## 贡献

欢迎提交 Issue 和 PR。有价值的贡献方向：

- 为非登录场景增加 **工作示例**（支付、导出、通知、搜索筛选、订阅变更等）。
- **更多本地化模板**（如日语 / 西班牙语 PRD 模板）。
- 根据实际使用情况收紧 `SKILL.md` 的触发词。
- 补全尚未翻译的 references（`artifact-contracts`、`interaction-patterns`、`source-map`）。

详见 [CONTRIBUTING.md](CONTRIBUTING.md)。
