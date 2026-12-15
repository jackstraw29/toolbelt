# Install

Pick the one that matches how you use Claude. All three give you the same skill.

## Claude app (desktop or web)

1. Download [`brand-book-builder.skill`](../dist/brand-book-builder.skill).
2. In Claude, open Settings, find Skills and upload the file.
3. Start a new chat and say: **"Build a brand book for my company."**

Skills need to be turned on for your plan. If you do not see Skills in Settings, check with whoever runs your account.

## Claude Code

```
/plugin marketplace add jackstraw29/toolbelt
/plugin install brand-book-builder@toolbelt
```

## Codex

Copy the folder `skills/brand-book-builder` into `~/.agents/skills/`, then restart Codex.

## ChatGPT

The ChatGPT desktop app reads the same skill format. Add the `skills/brand-book-builder` folder as a skill there. I have not tested this one on ChatGPT yet, so tell me how it goes.

## By hand (Claude Code)

Copy the folder `skills/brand-book-builder` into `~/.claude/skills/` (every project) or `.claude/skills/` (one project).

## What helps, but is not required

- **A browser tool**, so Claude can pull up the reference sites and send you screenshots. Without it you get links and reply with what you like.
- **An image generator** connected to Claude, for the logo and imagery rounds. Without it Claude draws options as SVG.

## Update

Claude Code: `/plugin marketplace update toolbelt`. Claude app: download the new `.skill` file and upload it again.
