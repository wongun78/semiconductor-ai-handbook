# Repository guide

Start with `git status`, confirm the branch is `main`, and read the relevant rules before editing.

- [Scope and voice](rules/scope-and-voice.md) applies to all content.
- [Theory format](rules/theory-format.md) covers `theory/*.md`.
- [Lab conventions](rules/lab-conventions.md) covers `labs/*.ipynb`.
- [Repository and metrics](rules/repo-and-metrics.md) is the single source of truth for Chapter 1 SECOM results. Consult it when updating the [README](README.md) or citing results.

Protect `theory/` and `labs/` by default. Edit only within the scope the user explicitly approves. Preserve verified results, saved notebook outputs, and existing user changes.

## Definition of Done

- Check affected files, links, and applicable rules.
- Compare quoted SECOM results with the reference tables without recomputing them.
- Run targeted checks, `git diff --check`, `git status`, and `git diff --stat`. Review new files and confirm that no raw SECOM data is staged.
- Report changes, checks, and outstanding issues. Wait for user approval before committing or pushing.
