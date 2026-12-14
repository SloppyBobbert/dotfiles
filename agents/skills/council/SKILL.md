---
name: council
description: Run an independent three-provider review of a specified change or decision. Use only when the user asks for Council.
disable-model-invocation: true
---

# Council

1. Confirm the review target. If it is not clear, ask what change or decision to review. Include known issues and check results so reviewers can focus on open questions.
2. Select one strong model from each of three distinct providers. Use the models the user names. Use high reasoning effort if the host supports it and the user does not specify another level. In T3, check availability with `orchestrator_capabilities`. Follow the host's rules for `delegate_task` and native delegation. If a requested model or a third provider is unavailable, report it and ask before changing the lineup.
3. Start the three reviews in parallel. Give each reviewer the same bounded brief and only the context necessary for the review. Keep the reviews independent and read-only. Do not share secrets. Ask before sending private material to a provider outside the approved scope. Ask for blockers, evidence, and trade-offs, not scores.
4. Check the findings against the source. Report confirmed blockers first, then meaningful disagreements and the recommended next step. Say which reviews did not return.

One review round is the default. Run at most one follow-up after an authorized fix for a confirmed blocker. Recheck that blocker only. Do not change files while a reviewer reads them. Do not edit a PR or wait for unanimous approval.

Adapted from [TStack Council](https://github.com/t3dotgg/tstack/blob/main/skills/council/SKILL.md).
