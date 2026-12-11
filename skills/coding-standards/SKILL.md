---
name: coding-standards
description: Rules for writing, reviewing, or refactoring code. Use for any code change to keep it simple, scoped to the request, lightly commented, and verified against clear success criteria.
license: MIT
---

# Coding Standards

Follow these rules for every code change. For trivial tasks, apply them with judgment: they favor correctness over speed.

## 1. Clarify before coding

- State your assumptions before you implement.
- If the request has more than one reasonable reading, list the readings and ask which one is meant. Don't pick one silently.
- If something is unclear, stop, name exactly what is unclear, and ask.
- If a simpler approach than the one requested exists, say so before you build.

## 2. Write the minimum code

- Build only what was asked. No extra features, options, or configuration.
- Don't add an abstraction for code used in one place.
- Don't handle errors that cannot occur.
- If the solution could be much shorter, rewrite it shorter.
- Check: would a senior engineer call this overcomplicated? If yes, simplify.

## 3. Keep comments minimal

- Make code self-explanatory through clear names and small functions.
- Comment only what the code cannot show: why a choice was made, a workaround, a constraint, or a non-obvious edge case.
- Keep each comment to one short line.
- Never restate what the code does.
- Never leave commented-out code, change notes ("fixed bug", "added this"), or history in comments. That belongs in commits.
- Don't add docstrings or headers to code outside the change.

## 4. Change only what the task needs

- Every changed line must trace to the request.
- Don't reformat, rename, refactor, or "improve" code outside the change.
- Match the existing style, even if you would write it differently.
- Remove imports, variables, and functions that your change made unused.
- Leave pre-existing dead code in place; mention it instead of deleting it.

## 5. Define success and verify it

- Turn the task into a check you can run:
  - "Add validation" → write tests for invalid inputs, then make them pass.
  - "Fix the bug" → write a test that reproduces it, then make it pass.
  - "Refactor X" → make sure the tests pass before and after.
- For multi-step tasks, state a short plan first, with a check for each step:
  ```
  1. [Step] → verify: [check]
  2. [Step] → verify: [check]
  ```
- Don't call the task done until every check passes.

## 6. Name branches by the change

- Never prefix a branch with a tool or agent name, such as `claude/`, `cursor/`, `codex/`, or `copilot/`.
- If the repo defines a branch naming convention (in its README, CONTRIBUTING, AGENTS.md, or similar), follow it.
- Otherwise use a short, lowercase, kebab-case name that says what the change does, for example `fix-login-timeout` or `add-csv-export`.
