---
name: correct
description: Prevent one recurring mistake with the smallest check that can catch it. Use only when asked to run Correct.
disable-model-invocation: true
---

# Correct

Use the user's examples or the current project's evidence to identify one recurring mistake. If you cannot show that it recurs, propose a check instead of adding a new rule.

Pick the smallest effective check. Start with an existing test, type, or lint rule that you can extend. Do not redesign the project to enforce one rule. Add prose only when the decision cannot be checked automatically.

Show that the check fails for the old behavior and passes for the corrected behavior. Use a fixture or an isolated reproduction. Preserve unrelated changes. If you cannot prove the check catches the old behavior, report the limit.

Stop after this one mistake. Do not add a global rule or change other repositories.

Adapted from [pstack correct](https://github.com/backnotprop/pstack/blob/dc94ac8e82547383d997359742240076e43cf474/skills/correct/SKILL.md).
