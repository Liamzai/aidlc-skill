# PM Workflow

## Use Cases

### Requirement Shaping

Use when the user has a raw idea and needs a PRD.

Steps:

1. Restate the product intent.
2. Identify users, business goal, and platform.
3. Define in-scope and out-of-scope.
4. Generate a question file for missing decisions.
5. Draft PRD only after answers are available or assumptions are explicit.

### PRD Review

Use when the user says review, critique, check, or validate a PRD.

Output findings first:

- P0: blocks implementation or changes product meaning
- P1: high implementation or requirements risk
- P2: ambiguity, missing detail, or quality issue
- P3: polish

Do not summarize first unless the user asks for a summary.

### PRD Rewrite

Use when the original framing is off.

Steps:

1. Name the corrected boundary.
2. Preserve useful facts.
3. Remove scope drift.
4. Rewrite cleanly rather than patching a confused narrative.
5. Include non-goals and acceptance criteria.

### Engineering Handoff

Use after PRD approval.

Include:

- implementation units
- dependencies
- open questions
- test scenarios
- analytics and monitoring
- release or rollout notes

## PM Defaults

- Match the output language to the input documents and the user's prompt. If the existing PRD is in Chinese, write outputs in Chinese; if mixed, ask once before drafting.
- Ask only blocking questions; put non-blocking gaps into assumptions or open questions.
- Protect scope boundaries aggressively.
- Make non-goals explicit.
- Keep acceptance criteria testable.
- Separate product requirements from implementation suggestions.

## Stop Conditions

Stop and ask for approval when:

- question file is created
- PRD draft is ready
- review findings require product decision
- engineering handoff is ready
- implementation would begin
