# Interaction Patterns

## Exploratory Questions

When the user is exploring, do not update documents unless asked.

Useful phrase:

```text
Do not update any documents. Help me understand the tradeoffs before we decide.
```

## Question File Flow

1. Create question file.
2. Tell the user where it is.
3. Ask the user to fill `[Answer]:` fields or answer in chat.
4. Re-read the file or answers before continuing.
5. Validate contradictions or unanswered blocking questions.

## Approval Gate Language

Use concise options:

```text
Requirements draft is ready.

Choose one:
- Request Changes
- Approve and Continue
```

## Resume Prompt

When resuming:

```text
Go to aidlc-docs/aidlc-state.md, find the first incomplete stage, then read the corresponding plan or artifact and resume from that point.
```

## Independent Critique

For unbiased critique, use a fresh context if possible:

```text
Review this PRD as an independent reviewer. Focus on implementation blockers, scope drift, missing assumptions, and acceptance criteria. Do not rewrite unless asked.
```

## Batching

Batch tightly related decisions together. Split unrelated changes into separate steps.

Good:

- login binding + unbinding rules
- OAuth callback + error handling

Separate:

- login method requirements
- unrelated pricing page redesign
