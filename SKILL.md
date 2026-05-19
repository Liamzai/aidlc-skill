---
name: aidlc-methodology
description: Use when the user wants to apply AI-DLC (AI-Driven Development Life Cycle) to product requirements, PRD review, staged software planning, engineering handoff, or adaptive inception/construction workflows. Triggers on phrases like "review this PRD", "shape this requirement", "write a PRD", "engineering handoff", "scope this feature", "PRD 评审", "需求梳理", "需求拆解", "工程交接", "scope clarification", "acceptance criteria", "question file". Best for product managers and tech leads who need scope clarification, question files, PRDs, acceptance criteria, risk review, and implementation handoff before any coding begins.
---

# AI-DLC Methodology

## Purpose

Use this skill to run an AI-DLC-inspired workflow for product and software development work. The default posture is PM-friendly: clarify scope, create durable product artifacts, prepare engineering handoff, and only enter implementation when the user explicitly asks.

AI-DLC here means: adaptive workflow, human approval gates, durable artifacts, and traceable decisions. Do not treat it as permission to rush into code.

## Default Mode

Default to **Inception + PM Handoff** unless the user clearly asks to implement code.

The normal flow is:

1. Understand the user's intent and current materials.
2. Clarify feature boundary and non-goals.
3. Create or update question files when decisions are missing.
4. Produce PRD, review report, user stories, acceptance criteria, or handoff artifacts.
5. Ask for explicit approval before moving to engineering planning.
6. Enter Construction only if the user explicitly requests implementation.

## Source Loading

If the task requires official AI-DLC rule fidelity, look for a local `aidlc-workflows` repository in this order:

1. `$AIDLC_WORKFLOWS_DIR`
2. `./aidlc-workflows`
3. `~/aidlc-workflows`

When found, use it as the source of truth and load only the specific rule files needed for the current stage. Never modify files inside the external `aidlc-workflows` repository.

If no local repository is found, use the references bundled with this skill and say briefly that the workflow is using the skill's summarized AI-DLC guidance rather than locally loaded official rules.

For source links and loading notes, see `references/source-map.md`.

## Workflow Selection

Choose the lightest workflow that can safely handle the request.

- **PRD review**: read the target document, identify boundary/logic/risk gaps, produce findings first.
- **PRD rewrite**: clarify scope, generate questions if needed, then write a clean PRD using `templates/prd.md`.
- **New requirement shaping**: create a question file, then synthesize requirements and acceptance criteria.
- **Engineering handoff**: convert approved product requirements into implementation units, dependencies, open questions, and test coverage.
- **Implementation**: only after explicit user approval; create a code generation plan before editing files.

For phase and stage selection, see `references/phase-stage-matrix.md`.

## Artifact Rules

Use `aidlc-docs/` for process artifacts when the user wants a staged workflow or durable handoff:

```text
aidlc-docs/
├── aidlc-state.md
├── audit.md
├── inception/
└── construction/
```

For one-off reviews or lightweight PM writing, it is acceptable to answer directly or create a single Markdown output file if that better fits the user's request.

Application code must stay outside `aidlc-docs/`. Product documents, question files, plans, reviews, and handoff materials belong in `aidlc-docs/` or another user-specified docs location.

For artifact expectations, see `references/artifact-contracts.md`.

## Question Files

When key decisions are missing, create a question file instead of scattering decisions through chat.

Use `templates/question-file.md` and include:

- multiple-choice options when possible
- an `X) Other` option for custom answers
- a `[Answer]:` field for each question
- concise rationale explaining why the question matters

After creating a question file, stop and ask the user to fill it in or answer in chat. When answers are ready, re-read the file before continuing.

## Approval Gates

At important stage boundaries, present two choices:

- Request Changes
- Approve and Continue

Do not proceed into the next major stage unless the user explicitly approves or gives a clear instruction to continue.

## PM-Friendly Review Stance

For product docs, review like a product/engineering handoff reviewer:

- findings first, ordered by severity
- scope drift and non-goals
- missing assumptions
- identity, permission, data, and integration risks
- acceptance criteria quality
- unresolved dependencies and owner questions

Use `templates/review-report.md` when a structured report is useful.

## Language

This skill is bilingual. Detect output language from the user's prompt and the documents being reviewed:

- If the user writes primarily in Chinese, or the PRD being reviewed is in Chinese, prefer the `.zh-CN.md` variants in `templates/` and surface artifacts in Chinese.
- If the input is English, use the default English templates.
- If the input is mixed, ask once before drafting.

For each template, a parallel `*.zh-CN.md` file exists alongside the English version. Reference files (in `references/`) also have `.zh-CN.md` variants where translation adds value. The English files remain the source of truth for behavior; the Chinese files are localized output shapes and human-readable mirrors.

## Worked Example

For a fully worked example showing how to apply the methodology to a real-shaped requirement (a third-party SSO login feature), see `references/example-third-party-sso.md` (or `references/example-third-party-sso.zh-CN.md`). It illustrates scope boundary, identity binding model, question file, and engineering units — adapt the pattern to your own domain.

## Context and Resume

When resuming a staged workflow:

1. Read `aidlc-docs/aidlc-state.md` if it exists.
2. Find the first incomplete stage.
3. Read the corresponding plan or artifact.
4. Continue from that point without regenerating completed work unless requested.

## Open Source Compatibility

Keep this skill compatible with Claude Code and Codex:

- required entrypoint is `SKILL.md`
- use only `name` and `description` as required frontmatter
- keep detailed guidance in `references/`
- keep reusable output shapes in `templates/`
- avoid tool-specific assumptions unless they are marked as optional
