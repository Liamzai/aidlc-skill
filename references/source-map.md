# Source Map

## Official Sources

- AWS overview: https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/
- AWS Chinese whitepaper landing page: https://aws.amazon.com/cn/whitepapers/ai-dlc-methodology-for-isv/
- Open-source workflow announcement: https://aws.amazon.com/blogs/devops/open-sourcing-adaptive-workflows-for-ai-driven-development-life-cycle-ai-dlc/
- Amazon Q walkthrough: https://aws.amazon.com/blogs/devops/building-with-ai-dlc-using-amazon-q-developer/
- Official repository: https://github.com/awslabs/aidlc-workflows
- Working guide: https://raw.githubusercontent.com/awslabs/aidlc-workflows/main/docs/WORKING-WITH-AIDLC.md

## Repository Files To Prefer

When a local `aidlc-workflows` checkout is available, prefer these files over summaries:

```text
aidlc-rules/aws-aidlc-rules/core-workflow.md
aidlc-rules/aws-aidlc-rule-details/common/
aidlc-rules/aws-aidlc-rule-details/inception/
aidlc-rules/aws-aidlc-rule-details/construction/
aidlc-rules/aws-aidlc-rule-details/extensions/
docs/WORKING-WITH-AIDLC.md
```

## Loading Order

1. Load this skill's `SKILL.md`.
2. If the user asks for official-rule fidelity, locate `aidlc-workflows`.
3. Load common AI-DLC rules first.
4. Load only the current phase/stage details.
5. Use bundled references when no local official rules are available.

## Attribution Note

This skill is an AI-DLC-inspired adapter for product and engineering workflows. If publishing publicly, attribute AWS AI-DLC and the `awslabs/aidlc-workflows` repository. Do not imply this skill is an official AWS artifact unless it is accepted by AWS.
