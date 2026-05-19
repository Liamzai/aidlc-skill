# Contributing

Thanks for considering a contribution. This skill is intentionally small and opinionated — PRs that keep it that way are most likely to land.

## What kinds of contributions are welcome

**High value**

- Additional **worked examples** in `references/` for non-login features. Good candidates: payment method, single-format export, notification channel, search filter, billing plan change. Keep them generic (no real product names).
- **New localized templates** (e.g. `templates/prd.ja.md`, `templates/prd.es.md`). Follow the naming convention `*.<locale>.md` using BCP-47 locale codes.
- **Filling translation gaps**. The following references currently have no Chinese version:
  - `references/artifact-contracts.md`
  - `references/interaction-patterns.md`
  - `references/source-map.md`
- **Trigger-phrase tuning** in `SKILL.md` based on real usage. Open an issue with the prompt that should have triggered the skill but didn't.

**Lower value (likely to be declined)**

- Adding code-generation prompts inside this skill. Construction stays minimal on purpose — implementation belongs in your project, not here.
- Reformatting that changes file structure without behavior or readability gains.
- Adding required frontmatter fields beyond `name` and `description` — that breaks Codex / non-Claude compatibility.

## How to propose changes

1. Open an issue first for anything larger than a doc fix, so we can agree on scope before you write.
2. Keep PRs focused — one example, one template, or one bug fix per PR.
3. If you add a new locale, add it to **all four templates** (`prd`, `question-file`, `review-report`, `engineering-handoff`) at minimum, plus update the `## Layout` section of both `README.md` files.
4. Run the skill against a real prompt before submitting — the AI's actual behavior is the only test that matters here.

## Style

- English files are the source of truth for behavior. Localized files mirror them.
- Markdown only. No code execution, no scripts.
- Keep template fields minimal — every field that's almost always blank is a maintenance burden.
- Avoid product names, internal jargon, and any information that would be embarrassing if your competitor read it. This is a public skill.

## Translations

If you submit a translation:

- Match the section count and order of the English original.
- Translate placeholder text (`[Capability]` → `[能力]`), not the structural markdown.
- Keep code blocks (`provider = ...`, directory trees) untranslated.
- Use the locale code in the filename: `*.zh-CN.md`, `*.zh-TW.md`, `*.ja.md`, etc.

## Releases

This project uses [Semantic Versioning](https://semver.org/). Patch for fixes, minor for new examples/templates/locales, major for changes that break installation or breaking changes to `SKILL.md` behavior.

## Code of conduct

Be excellent. Disagreement is fine; rudeness is not. Maintainers reserve the right to lock or close threads that go off the rails.
