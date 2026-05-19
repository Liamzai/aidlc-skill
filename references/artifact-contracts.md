# Artifact Contracts

## Directory

Use `aidlc-docs/` for durable process artifacts when running a staged workflow.

```text
aidlc-docs/
├── aidlc-state.md
├── audit.md
├── inception/
│   ├── requirements/
│   ├── user-stories/
│   ├── application-design/
│   └── plans/
├── construction/
│   ├── plans/
│   ├── {unit-name}/
│   └── build-and-test/
└── operations/
```

## aidlc-state.md

Track stage progress:

```md
# AI-DLC State

## Current Objective

...

## Stage Progress

| Phase | Stage | Status | Notes |
| --- | --- | --- | --- |
| Inception | Workspace Detection | COMPLETE | ... |
| Inception | Requirements Analysis | IN_PROGRESS | ... |
| Inception | Workflow Planning | PENDING | ... |
```

Statuses:

- `PENDING`
- `IN_PROGRESS`
- `COMPLETE`
- `SKIPPED`
- `BLOCKED`

## audit.md

Use concise audit entries. Capture important user decisions exactly when feasible.

```md
## Requirements Analysis

Timestamp: 2026-05-19T13:00:00+08:00

User Input:
> ...

Action:
Created question file for missing scope decisions.

Context:
Inception / Requirements Analysis
```

## Question Files

Store under:

```text
aidlc-docs/inception/requirements/
```

Use `templates/question-file.md`.

## PRD

Store under:

```text
aidlc-docs/inception/requirements/requirements.md
```

or a user-specified docs path.

Use `templates/prd.md`.

## Review Report

Store near the reviewed document or under:

```text
aidlc-docs/inception/reviews/
```

Use `templates/review-report.md`.

## Engineering Handoff

Store under:

```text
aidlc-docs/inception/plans/engineering-handoff.md
```

Use `templates/engineering-handoff.md`.

## Code

Never generate application code inside `aidlc-docs/`. Use the existing application structure or the workspace root for new code.
