# Maintaining

How feedback turns into a better skill.

## Where it comes in

Each skill asks its user, at the end of a sitting, whether it may send a short report here. Reports arrive as issues with a title like `[brand-book-builder] site change: ...`. People can also file one by hand from the Issues tab.

## The loop

1. **Read.** Open issues, newest first. Add a label: `bug`, `site-change`, `idea` or `what-worked`.
2. **Group.** Three reports of the same thing is a pattern. One report is a note.
3. **Fix.** Change the skill's files. Small, plain edits. If a reference site died, replace it in `references/reference-sites.md`.
4. **Version.** Bump the version line in `SKILL.md` and add a line to `CHANGELOG.md`.
5. **Package.** Rebuild `dist/<skill>.skill` from the skill folder.
6. **Close.** Close each issue with the version that fixed it and a thank you.

## Doing it with Claude

With GitHub connected, say: "Review the open feedback on jackstraw29/toolbelt, group it, and propose changes to the skill." Review the changes before they are committed.

## Versions

- Patch (1.1.x): wording fixes, replaced sites.
- Minor (1.x.0): a new stage, check or template.
- Major (x.0.0): the interview changes shape.
