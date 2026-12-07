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
