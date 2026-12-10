# skillbox
My everyday skills for coding standards, and turning data into fact sheets and quick analyses.

## Install in Claude Code

This repo is a Claude Code plugin marketplace. Install the skills with:

```
/plugin install skillbox --marketplace AmitBisht14/skillbox
```

On Claude Code versions before 2.1.275, use two steps:

```
/plugin marketplace add AmitBisht14/skillbox
/plugin install skillbox@amit-skills
```

Skills are then available as `/skillbox:<skill-name>`, for example `/skillbox:coding-standards`, and load automatically when a task matches their description.

For Claude Code cloud sessions, add the marketplace `AmitBisht14/skillbox` at claude.ai/customize/plugins, then start a new session.

## Using these skills in other tools

Each skill lives in `skills/<skill-name>/` with a `SKILL.md`. Claude Code, Antigravity and Cursor all use this same format, so one copy works in every tool. To use a skill without installing the plugin, copy its folder into the location each tool reads:

| Tool | Project folder | Personal (all projects) folder |
|---|---|---|
| Claude Code | `.claude/skills/<skill-name>/` | `~/.claude/skills/<skill-name>/` |
| Antigravity | `.agents/skills/<skill-name>/` | `~/.gemini/config/skills/<skill-name>/` |
| Cursor | `.cursor/skills/<skill-name>/` or `.agents/skills/<skill-name>/` | `~/.cursor/skills/<skill-name>/` |

In a project, `.claude/skills/` plus `.agents/skills/` covers all three tools: Cursor also reads `.claude/skills/`, and Antigravity and Cursor both read `.agents/skills/`.

Older Antigravity versions used `~/.gemini/antigravity/skills/` for personal skills.
