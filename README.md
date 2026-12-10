# skillbox
My everyday skills for coding standards, and turning data into fact sheets and quick analyses.

## Using these skills

Each skill lives in `skills/<skill-name>/` with a `SKILL.md`. Claude Code, Antigravity and Cursor all use this same format, so one copy works in every tool. To use a skill, copy its folder into the location each tool reads:

| Tool | Project folder | Personal (all projects) folder |
|---|---|---|
| Claude Code | `.claude/skills/<skill-name>/` | `~/.claude/skills/<skill-name>/` |
| Antigravity | `.agents/skills/<skill-name>/` | `~/.gemini/config/skills/<skill-name>/` |
| Cursor | `.cursor/skills/<skill-name>/` or `.agents/skills/<skill-name>/` | `~/.cursor/skills/<skill-name>/` |

In a project, `.claude/skills/` plus `.agents/skills/` covers all three tools: Cursor also reads `.claude/skills/`, and Antigravity and Cursor both read `.agents/skills/`.

Older Antigravity versions used `~/.gemini/antigravity/skills/` for personal skills.
