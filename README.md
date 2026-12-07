# skills

Two agent skills. Install one by copying or cloning its folder into Cursor or Claude Code's skills directory. Each folder needs its `SKILL.md`.

## Skills

- **Grill Me** (`grill-me/`) — start an interview with `GRILL ME` or a message that begins with `///`. The skill file also needs the Grill Me connector at [grill-me.ai](https://grill-me.ai).
- **Prompt Optimizer** (`prompt-optimizer/`, 增强提示词) — optimize a prompt with `prompt optimizer`, `/prompt-optimizer`, or a message that begins with `//`.

## Install

Copy the skill folder into the tool's skills directory:

| Tool | User | Project |
| --- | --- | --- |
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |

```bash
git clone https://github.com/riantrading48b8-cloud/skills.git
cp -R skills/grill-me ~/.cursor/skills/grill-me
cp -R skills/prompt-optimizer ~/.claude/skills/prompt-optimizer
```
