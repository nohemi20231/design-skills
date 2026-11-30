# Changelog

Versions match `plugin.json`, `.github/plugin/marketplace.json` and `.claude-plugin/marketplace.json`.

## 1.3.0 - Refactor check and test coverage (2026-11-29)
- `refactor-proposal`: decides first whether the ask needs a refactor. An ask that goes in at one place gets a sentence and the change, not a proposal. Four signals mean a refactor comes first: a copy with a changed value, a new flag or branch, the same edit in several places, a second meaning for a null or default.
- `refactor-proposal`: reading a refactor pull request by its test diff starts with coverage. Unchanged tests pin behavior only for code that tests exercise; on uncovered code the validation table lands first.
- `refactor-proposal`: a casual how-to question gets a short step plan with the code for each step. The formal template is for a proposal someone will bring to a team or a reviewer.
- `refactor-proposal`: "Benefits" says what the changes buy and "What changes" lists them. A flag means a boolean or mode value in the code's own logic; release toggles are not the target.

## 1.2.0 - Clock rules for tests (2026-11-22)
- `clean-code`: a test may not use the wall clock. Repeatable means a fixed, injected clock; `LocalDate.now()` and `Thread.sleep` in a test are findings.
- `clean-code`: the parameter-object rule has an example. The same four constructor parameters in several classes are one record with the derived values on it.
- `tdd`: how to control time in a Spring scenario test: a `@Primary` fixed clock bean the test advances between steps, and awaiting the row or reply that proves something happened in place of a sleep.

## 1.1.0 - Architecture diagram (2026-10-28)
- New `architecture-diagram` skill: read the repo's living architecture diagram before design, feature or refactoring work, and update it whenever services, modules, data stores or integrations change.
- Ships `scripts/build-viewer.py`, which builds one HTML page showing every Mermaid diagram in the architecture docs, with pan and zoom, the source text and an SVG download.
- `software-architecture` reviews now start from the real structure via `architecture-diagram`. The plugin has six skills.

## 1.0.0 - Copilot plugin (2026-10-19)
- Five skills: `software-design`, `refactor-proposal`, `clean-code`, `tdd`, `software-architecture`. They reference each other by name, so install them together.
- The same `SKILL.md` files work unchanged in GitHub Copilot (frontmatter has only `name` and `description`).
- Packaged as a plugin in the Agent Plugins 1.0 format: skills under `skills/`, `plugin.json` at the root, and `.github/plugin/marketplace.json` so the repo installs with `copilot plugin marketplace add nohemi20231/design-skills`.
