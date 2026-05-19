# Changelog

All notable changes to this skill will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/).

## [0.1.0] - Initial public release

### Added

- `SKILL.md` entrypoint with PM-friendly AI-DLC workflow defaults.
- Phase / stage matrix covering Inception, Construction, and Operations.
- PM workflow guide for requirement shaping, PRD review, PRD rewrite, and engineering handoff.
- Artifact contracts for the `aidlc-docs/` directory.
- Interaction patterns for question files, approval gates, and workflow resume.
- Source map showing how to fall back to the official `awslabs/aidlc-workflows` rules when available.
- Worked example for a third-party SSO login feature.
- Four bundled templates: PRD, question file, review report, engineering handoff.
- **Bilingual (English + Simplified Chinese) support.**
  - `SKILL.zh-CN.md` human-readable mirror.
  - `README.zh-CN.md`.
  - Chinese variants of all four templates.
  - Chinese variants of `pm-workflow`, `phase-stage-matrix`, and the worked example.
- Optional Codex manifest at `agents/openai.yaml`.
- MIT license with voluntary attribution to upstream `awslabs/aidlc-workflows` (MIT-0).
