---
name: create-verification-skill
description: Create and prove a project-local skill that checks a critical app workflow. Use only when requested.
disable-model-invocation: true
---

# Create Verification Skill

Work in a real project repository. If there is no project or no identifiable critical flow, ask for the missing detail and stop. Read the project instructions. Inspect its startup commands, entry points, and existing tests. Reuse an existing verifier if it already covers the flow.

Choose one critical user flow. Write or extend `.agents/skills/verify-<app>/SKILL.md` in the repository. Include:

- How to start an isolated test instance with disposable data.
- What action to perform through the normal UI, CLI, or API and how to check the result and relevant side effects.
- What evidence to keep and how to stop only the processes the check starts.

Run the instructions once. Use the project’s existing tools. Do not use production or live data. Do not install packages or publish anything without approval. Report what passed and any checks you could not run. Do not call the verifier proven if the run is incomplete.

Adapted from [pstack create-verification-skill](https://github.com/backnotprop/pstack/blob/dc94ac8e82547383d997359742240076e43cf474/skills/create-verification-skill/SKILL.md).
