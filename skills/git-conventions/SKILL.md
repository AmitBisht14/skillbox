---
name: git-conventions
description: Naming and writing rules for git branches, commit messages, and pull request titles and descriptions. Use this whenever you create or rename a branch, write or amend a commit, squash commits, or open or edit a pull request, even if the user only says "commit this", "push it" or "make a PR".
license: MIT
---

# Git Conventions

These rules keep history readable in `git log --oneline`, in GitHub's lists, and
in changelogs generated from commits. If the repo has its own convention
(CONTRIBUTING, AGENTS.md, a PR template, a commitlint config), follow it instead.

## Limits

| Item | Aim for | Never over |
| --- | --- | --- |
| Branch name, including prefix | 30-40 chars | 50 chars |
| Commit header (first line) | 50 chars | 72 chars |
| Commit body line | 72 chars | 72 chars (URLs and logs excepted) |
| PR title | 60 chars | 72 chars |

Git tools and GitHub cut off longer text, so the important words get hidden.

## Branches

Format: `<type>/<description>`, or `<type>/<issue>-<description>`.

- Types: `feat`, `fix`, `hotfix`, `docs`, `refactor`, `test`, `chore`, `release`.
- Lowercase letters, digits and single hyphens only (dots only in versions).
- 2-5 words that say what the change does.
- Don't use a tool or agent name as a prefix (`claude/`, `cursor/`, `codex/`):
  the branch should say what changed, not who typed it.

Good: `feat/csv-export`, `fix/123-login-timeout`
Bad: `Feature/CSV_Export`, `fix-stuff`, `claude/thread-4fjsfw`

## Commits

Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), so
tools can build changelogs and pick version bumps:

```
<type>(<optional scope>): <summary>

<optional body: what changed and why, wrapped at 72>

<optional footers>
```

- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`,
  `ci`, `chore`, `revert`.
- Summary: imperative ("add", not "added"), lowercase, no final period. It
  should complete "If applied, this commit will ...".
- Add a body only when the why isn't obvious from the header. The diff already
  shows the how.
- Breaking change: `feat(api)!: ...` plus a `BREAKING CHANGE: <migration>` footer.
- Link issues in a footer: `Closes #123`.
- One logical change per commit. If the summary needs "and", split it.
- No AI or tool credit lines (`Co-Authored-By:` an AI, "Generated with ...").

```
fix(auth): refresh token before it expires

Tokens were refreshed only after a 401, so the first request after
expiry always failed.

Closes #123
```

## Pull requests

**Title:** same format as a commit header. With squash merge it becomes the
commit on the main branch, so it must read well in history. Avoid "WIP",
"Fixes" or a copy of the issue title.

**Description:** fill in the repo's PR template if it has one. Otherwise:

```markdown
## Summary
1-3 sentences: what this does and why.

## Changes
- 3-7 bullets of the main changes

## How to test
Steps or commands, and the expected result.

## Notes
Risks, follow-ups, screenshots. Leave out if empty.

Closes #123
```

Keep a PR to one goal so it can be reviewed in one sitting. Never credit an AI
or coding tool in the title or description.
