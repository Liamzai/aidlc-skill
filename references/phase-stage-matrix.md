# Phase and Stage Matrix

## Default PM Workflow

Use this flow for product managers unless the user asks for implementation:

```text
Intent
→ Scope Clarification
→ Question File
→ Requirements / PRD
→ Review and Risk Check
→ Engineering Handoff
→ Stop for approval
```

## Inception

Purpose: decide what to build and why.

### Workspace Detection

Always run lightly.

Check:

- Is this a new requirement, a PRD review, a rewrite, or implementation?
- Are there existing docs in the workspace?
- Does `aidlc-docs/aidlc-state.md` already exist?
- Is the request greenfield or brownfield?

Output:

- staged workflow recommendation
- optional `aidlc-docs/aidlc-state.md`

### Requirements Analysis

Always run, but depth varies.

Minimal:

- restate intent
- define scope and non-goals
- list assumptions and open questions

Standard:

- create question file
- write PRD sections
- define acceptance criteria
- identify dependencies and risks

Comprehensive:

- add traceability from goals to requirements
- include edge cases, permissions, data model assumptions, rollout, analytics, and support impact

### User Stories

Run when:

- users, personas, or workflows matter
- acceptance criteria are needed
- the PRD will be handed to engineering/design/QA

Skip when:

- task is a narrow review
- output is only a critique
- user explicitly asks for a short rewrite

### Workflow Planning

Always run lightly before handoff or implementation.

Output:

- stages to execute
- stages to skip and why
- depth recommendation
- approval point before Construction

### Application Design

Run when:

- new components, services, auth flows, data models, or integrations are needed
- engineering handoff requires system boundaries

Skip when:

- the request is only PRD writing or review
- implementation details are intentionally out of scope

### Units Generation

Run when:

- work should be split across teams, epics, milestones, or implementation units
- the feature spans multiple modules or systems

## Construction

Purpose: decide how to build and implement.

Enter only when the user explicitly asks for implementation or engineering planning.

### Functional Design

Run for:

- new business logic
- auth/account binding
- data model changes
- API or state transitions

### NFR Requirements and Design

Run for:

- security, compliance, performance, scale, privacy, availability, or monitoring requirements

### Infrastructure Design

Run only when deployment, cloud resources, secrets, queues, scheduled jobs, or platform services change.

### Code Generation

Before editing files:

- create a code generation plan
- list files likely to change
- define tests
- ask for approval

### Build and Test

Always produce a validation plan after implementation planning or code changes.

## Operations

Treat as optional unless the user asks for release, rollout, monitoring, support, or incident readiness.
