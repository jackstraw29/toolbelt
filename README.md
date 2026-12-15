<p align="center">
  <img src="assets/banner.svg" alt="Toolbelt: skills and agents for Claude, built on real jobs" width="100%">
</p>

# Toolbelt

Skills and agents for Claude that I built for my own work and kept because they held up.

I am a serial entrepreneur and the owner of [Mydland Collective](https://github.com/jackstraw29) and its companies. I run jobs and businesses, not a design studio or a software shop. Everything here started as a real problem on my desk, got used until the rough edges came off, and is written so another owner can pick it up without a manual.

This is where friends and colleagues try my skills and tell me what broke, before those skills go into the AI operating system we are building for construction.

## What is in the belt

| Skill | What it does | Status |
|---|---|---|
| [**brand-book-builder**](skills/brand-book-builder) | Builds your brand as an interview. Claude shows you real logos, fonts, colors and websites. You point at what you like. It turns your picks into rules and hands you a brand book. | Ready |

More get added as they prove themselves.

## Brand Book Builder

Most owners cannot describe the brand they want, but they know it the second they see it. This skill works that way on purpose.

```
 BRIEF  →  STRUCTURE  →  LOGO  →  TYPE  →  COLOR  →  ICONS  →  MOTION  →  WEB PARTS  →  DECKS  →  BRAND BOOK
 questions   you pick     you pick   you pick   you pick    you pick    you pick     you pick      you pick    one file
```

**How a round goes**

1. Claude opens a handful of reference sites for one stage and sends you numbered screenshots.
2. You answer with numbers. "2, 5 and 8."
3. Claude writes down what your picks have in common as a rule and reads it back.
4. For logos and imagery, it generates nine options from those rules and you pick again.

**What you walk away with**

- A brand book: story, voice, logo files and rules, colors, type, icons, photo rules, motion, web components.
- A taste log: every pick you made and the rule behind it.
- One file you can hand to Claude, or any AI tool, so the next ad, page or deck comes out looking like you.

**What it will not do**

- Pick a direction for you.
- Copy someone else's logo.
- Spend money on image generation without telling you the cost first.
- Clear a trademark. It checks for obvious conflicts and tells you to call an attorney before you print anything expensive.

Plan on a few sittings. The brief takes about twenty minutes. Each stage after that is one round of looking and picking.

## What you need

Right now I build mostly on GPT-6.3 Astra and Claude Fable 5.2. These skills use the open Agent Skills format, so you can run them in ChatGPT, Codex or Claude either way.

Some skills and agents name a model for a step, and orchestrators hand small tasks to smaller models. If your plan does not include a model a skill asks for, it uses the best one you have and tells you what it could not do. A higher paid plan, such as Claude Pro, Max or Ultra, gets you the full result.

## Install

**Claude app:** download [`dist/brand-book-builder.skill`](dist/brand-book-builder.skill), upload it under Skills in Settings, then say *"Build a brand book for my company."*

**Claude Code:**

```
/plugin marketplace add jackstraw29/toolbelt
/plugin install brand-book-builder@toolbelt
```

Full steps and options are in [docs/install.md](docs/install.md).

## How this repo is laid out

```
toolbelt/
├── skills/                      one folder per skill
│   └── brand-book-builder/
│       ├── SKILL.md             the instructions Claude follows
│       ├── references/          reference sites and quality checks
│       └── templates/           taste log and brand book outline
├── dist/                        packaged .skill files, ready to upload
├── docs/                        install and usage notes
└── .claude-plugin/              marketplace file for Claude Code
```

## Help sharpen it

Every skill here checks its own work after each sitting and keeps a short list of where it fell short: a dead link, a confusing question, a step that was missing. At the end it thanks you, shows you the improvements it found, and asks if it can email them to me.

- It shows you the exact text first.
- Nothing about your brand or company goes in it.
- Nothing is sent unless you say yes.
- No GitHub account needed. It is one email to bronson@elmcrestmc.com.

Small fixes, like a dead link or a better reference site, are applied automatically. Bigger changes wait for my sign-off. Every version is tagged under [Releases](https://github.com/jackstraw29/toolbelt/releases), so you can see how a skill changed or go back to an older one. The rules are in [docs/skill-standard.md](docs/skill-standard.md).

You can also [open an issue](https://github.com/jackstraw29/toolbelt/issues/new/choose) yourself. Fixes ship in the next version so everyone gets them. See [CHANGELOG.md](CHANGELOG.md) and [docs/maintaining.md](docs/maintaining.md).

## Credit

The show-then-pick method in Brand Book Builder is adapted from Jack Roberts' video *How to Use Claude Design Better Than 99% of People*. The copy checks lean on [Slop Monster](https://github.com/ItsssssJack/SlopMonster) and Steve Krug's *Don't Make Me Think*.

## License

[MIT](LICENSE). Use it, change it, hand it to a friend.
