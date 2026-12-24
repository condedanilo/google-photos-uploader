# Agent setup (Claude Code + Google Antigravity)

`AGENTS.md` is the only instructions file. Claude Code (>= 2.1.277, or >= 2.1.281 on Bedrock, third-party providers, or with telemetry disabled) reads it when no `CLAUDE.md` exists, and Antigravity reads it natively. For older Claude Code versions, add a one-line `CLAUDE.md` containing `@AGENTS.md`.

- Skills: real files live in `.agents/skills/<name>/SKILL.md` (needs `name:` and `description:` frontmatter). `.claude/skills/` is a real directory containing per-skill symlinks (e.g. `.claude/skills/test -> ../../.agents/skills/test`), because Claude Code documents symlink support for individual `<skill-name>` entries rather than a directory-level `.claude/skills` symlink. Skills double as slash commands in Claude Code (e.g. `/test`).
- Rules: scoped rules go in `.agents/rules/*.md` and need `trigger:` frontmatter (`always_on`, `model_decision`, `glob` or `manual`). Never duplicate `AGENTS.md` text there.
- Size: Antigravity truncates each instructions/rules file above 24,000 bytes. Keep `AGENTS.md` below that (`wc -c AGENTS.md`).
- Tool-specific config (hooks, permissions in `.claude/settings.json`, subagents) stays in `.claude/`.
- Local-only files (`.claude/settings.local.json`, `CLAUDE.local.md`) are gitignored.
- Windows: set `git config core.symlinks true` so the `.claude/skills/*` symlinks check out correctly.

Docs: https://antigravity.google/docs/rules/ , https://antigravity.google/docs/customization-discovery/ , https://code.claude.com/docs/en/memory
