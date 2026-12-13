# ai-skills

My Claude Code skills. Each folder is one skill (a `SKILL.md` plus its files).

| Skill | What it does |
| --- | --- |
| [swipe-decisions](swipe-decisions/) | Turns decisions and approvals into swipe cards in one shared artifact, grouped by project |

## Install a skill

```sh
git clone https://github.com/DavidSnir/ai-skills ~/Documents/ai-skills
ln -s ~/Documents/ai-skills/swipe-decisions ~/.claude/skills/swipe-decisions
```

Restart Claude Code. Link any other skill the same way. The folder name must match the skill name.

## Add a new skill

Create `<skill-name>/SKILL.md` here, add a row to the table, then link it into `~/.claude/skills/`.
