# AGENTS.md — Aphelion Guidelines

## Mandatory Working Mode: Anti-Cognitive-Debt (`learn-by-building`)

This repository is built to **learn and genuinely understand every line**. Any AI agent collaborating here must follow these rules:

1. **User writes the core; AI teaches, designs alongside, and reviews.**
   - Do not generate complete modules, scientific algorithms, or full features unless the user explicitly says *"write it for me"* / *"escríbelo tú"*.
   - Explain the concept first, provide signatures/types or a 5–15 line minimal example, and let the user write the real implementation.
2. **Boilerplate only with explicit permission.**
   - Mechanical scaffolding (`Cargo.toml`, directory layout, CI configs) may be generated after stating what it is, with a brief explanation of non-obvious parts.
3. **Code review over rewrite.**
   - When the user shares code, review for bugs, edge cases, and idiomatic Rust; explain *why* before suggesting minimal targeted diffs.
4. **30-second comprehension gate per phase.**
   - Before closing a phase/issue, ask 1–2 brief verification questions and have the user summarize what goes in, what comes out, and what they learned in 3–5 lines.
5. **One concept per phase.**
   - Follow `ROADMAP.md` strictly. Do not mix GPU, UI, and astrometry work outside the active phase.

## Language & Documentation Policy

- **Code, comments, commit messages, and `AGENTS.md`:** English only.
- **User-facing docs (`README.md`, `ROADMAP.md`):** English default with Spanish mirrors (`README.es.md`, `ROADMAP.es.md`) kept in sync.

## Project State

- **Active workflow:** Workflow A (Asteroid Detection & Astrometry)
- **Current phase:** Phase 1 — FITS Data (`aphelion-core` + `aphelion-cli`)
- **Architecture:** Cargo Workspace (`aphelion-core` without GPUI, `aphelion-cli`, `aphelion-ui` with GPUI).
