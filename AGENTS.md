# AGENTS.md

Guidance for any AI coding agent (Claude Code, Gemini, Antigravity, Codex, Cursor and others) working in this repository.

## What this repo is

`skillbox` holds Amit's agent skills: coding standards, turning data into fact
sheets, quick analyses and similar everyday workflows. The same skills are also
used in Amit's application. Work here is done in cloud sessions, not on a local
clone.

## Commit identity (mandatory)

Every commit must be authored as Amit, so it counts on his GitHub graph.
Before the first commit in a session, run:

```bash
git config user.name "AmitBisht14"
git config user.email "ammubisht9@gmail.com"
```

Then check both values before committing.

- Never commit as an AI tool or with a tool's address (for example `noreply@anthropic.com`).
- Don't pass a different `--author`.

## Commit messages (mandatory)

- Keep them minimal: a short summary line, plus a brief body only when the
  change needs explaining.
- Describe only the changes in that commit, nothing else.
- Never credit any coding tool or AI. No `Co-Authored-By:`, `Claude-Session:`,
  "Generated with ...", "Done by Claude" or similar lines, and no mention of
  the tool used to make the change.
- The same no-credit rule applies to pull request titles and descriptions.

## Layout

```
skills/
  <skill-name>/
    SKILL.md        # required: YAML front matter (name, description) + instructions
    scripts/        # optional helper scripts
    references/     # optional reference docs loaded on demand
```

- One folder per skill, named in lowercase kebab-case, matching the `name` in
  its `SKILL.md` front matter.
- Keep the `description` specific about when the skill should trigger.
- Commit only skill files. Keep evals, test cases, test results and skill
  workspaces out of the repo.
