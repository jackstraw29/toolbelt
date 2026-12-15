# The standard

Every skill and agent in this repo is built the same way, so it can check itself, learn from use and be rolled back.

## Every skill has

1. **A version line** in `SKILL.md`, and an entry in `CHANGELOG.md` for every version.
2. **A self-check** (`references/self-check.md`). After each use it reviews its own work from at least three views: the person it served, a first-time user, a working professional in that trade, and its own maintainer. It always comes out with improvements, marked small or big.
3. **A friction log and local additions.** Small improvements are used right away on that machine and kept in a notes file.
4. **A feedback loop** (`references/feedback-loop.md`). With the user's yes, and with their private details stripped, it reports back here as an issue.
5. **Guardrails** covering money, rights, privacy and honesty about what was not checked.
6. **Model notes.** Written to run in Claude, ChatGPT or Codex. If a step needs a top model, the skill says so. If that model is not available, it uses the best one there is and tells the user what it could not do. Orchestrators hand small tasks to smaller models.
7. **A packaged file** in `dist/` and a tagged release for every version.

## Small and big changes

| | Small | Big |
|---|---|---|
| Examples | Clearer wording, a dead site replaced, a verified reference site added, a better example | A stage added, removed or reordered. Guardrails, privacy, spending or feedback rules. A new required tool. Anything removed. Install files. |
| Who decides | Applied automatically | The owner approves first |
| Version | Patch: 1.2.0 to 1.2.1 | Minor or major: 1.2 to 1.3, or 1 to 2 |
| Where it shows | Changelog and release notes | A pull request labeled `needs-owner` |

## Going back

Every version is a tagged release named `<skill>-v<version>`. The Releases page shows what changed, and each tag holds the exact files and the packaged `.skill` for that version.

## Starting a new skill

Copy `template/` into `skills/<your-skill>/`, then copy `self-check.md` and `feedback-loop.md` from `skills/brand-book-builder/references/` and change the skill name in both.
