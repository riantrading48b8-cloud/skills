# skills

Private library of agent skills. Copy a skill folder into the agent's skills directory to install it.

## Taste Skill

Adapted library copy of [Taste Skill](https://github.com/Leonxlnx/taste-skill) (`design-taste-frontend`, tasteskill 2.5.1) by Leonxlnx. Use it when building, designing, redesigning, restyling, polishing, or reviewing a landing page or product site.

- Official source: https://github.com/Leonxlnx/taste-skill
- Homepage: https://www.tasteskill.dev
- License: MIT (Copyright (c) 2026 Leonxlnx). See [`taste-skill/LICENSE`](taste-skill/LICENSE).
- Vendored commit: `952435f63acece7d2fcb4b4d3c1786c1c43603e0`

The skill folder is [`taste-skill/`](taste-skill/). It includes `SKILL.md` plus the kit directories `assets/`, `scripts/`, `library/`, and `references/`.

A full install needs **Node.js 22 or newer** and **Chrome, Edge, or Chromium** on the machine that builds the page. ffmpeg is optional. Official Claude Code and Codex Stop hooks do not run from this copy, so run the finish gate yourself with `node taste-skill/scripts/gate.mjs` before handing a page over.

### Install

Copy the `taste-skill` folder into an agent skill directory:

| Agent | User skills | Project skills |
| --- | --- | --- |
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |

```bash
# Cursor
cp -R taste-skill ~/.cursor/skills/taste-skill
cp -R taste-skill .cursor/skills/taste-skill

# Claude Code
cp -R taste-skill ~/.claude/skills/taste-skill
cp -R taste-skill .claude/skills/taste-skill
```

## Hallmark

Adapted library copy of [Hallmark](https://github.com/Nutlope/hallmark) v2.0.0 by Hallmark contributors. Use it when building or designing a new website or page that should look designed rather than generated.

- Official source: https://github.com/Nutlope/hallmark
- Homepage: https://www.usehallmark.com
- License: MIT (Copyright (c) 2026 Hallmark contributors). See [`hallmark/LICENSE`](hallmark/LICENSE).
- Vendored commit: `04977e15f3dfd6ee4b74c887dac3eb52665d6c92`

The skill folder is [`hallmark/`](hallmark/). It includes `SKILL.md`, `references/`, `scripts/`, and `agents/`.

It needs **Node.js 18 or newer**. Browser checks also need **Chrome** and **puppeteer-core**. Official hooks do not run from this copy, so run `node hallmark/scripts/sloplint.mjs <output> --render` before handing a page over when Node and Chrome are available.

Copy `hallmark/` into the same agent skill directories as Taste Skill (`~/.cursor/skills/` or `.cursor/skills/` for Cursor; `~/.claude/skills/` or `.claude/skills/` for Claude Code).

## Jakub's skills

Adapted library copy of [Jakub Krehel's skills](https://github.com/jakubkrehel/skills). This is a collection of interface review and craft skills, not a landing-page generator.

- Official source: https://github.com/jakubkrehel/skills
- Homepage: https://jakub.kr/skills
- License: MIT (Copyright (c) 2026 Jakub Krehel). See any skill's `LICENSE`, for example [`jakub-skills/afk/LICENSE`](jakub-skills/afk/LICENSE).
- Vendored commit: `0a657eaee0c43cbc6ec32ccb92abe9a946c972a6`

The collection lives in [`jakub-skills/`](jakub-skills/). The per-skill list is in [`jakub-skills/README.md`](jakub-skills/README.md). Copy one skill folder, or the whole collection, into `~/.cursor/skills/` or `.cursor/skills/` (Cursor) or `~/.claude/skills/` or `.claude/skills/` (Claude Code).
