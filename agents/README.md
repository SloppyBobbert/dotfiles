# Agent settings

These are selected preferences, not full backups. Read and merge them. Do not replace your active files with these examples. Sign in and set up provider instances separately.

- **Pi:** Merge the keys in `pi/settings.json` into `~/.pi/agent/settings.json`. The example uses `ask` for project trust. It does not change existing trust decisions. Use Build for routine work.
- **Codex:** Merge the settings in `codex/config.toml` into `~/.codex/config.toml`. If wanted, add the text in `codex/instructions.md` to your user `AGENTS.md`. Context7 is a documentation service and receives the lookup queries you send to it.
- **T3:** Use `t3/preferences.json` as a checklist for T3 Settings. It combines preferences from different places and is not an import file. Set up the Pi provider before you select it as the default. Keep whitespace changes visible in diffs.
- **Skills:** Compare and copy individual folders from `skills/` to `~/.agents/skills/`. Use `/skill:<name>` in Pi or `$<name>` in Codex. The six skills require explicit invocation. The exports of `grill-me` and `reframe` use portable instructions.

The export does not contain accounts, credentials, provider instance details, trust decisions, sessions, or project data.
