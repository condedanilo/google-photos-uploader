# Agent setup (Claude Code + Google Antigravity)

One set of instructions, two tools.

| Path | Purpose | Read by |
|------|---------|---------|
| `AGENTS.md` | Canonical project instructions (single source of truth) | Antigravity (native), Claude Code (via `CLAUDE.md`) |
| `CLAUDE.md` | Contains only `@AGENTS.md` (Claude Code import) | Claude Code |
| `GEMINI.md` | One-line pointer to `AGENTS.md` for tools/versions that look for it | Antigravity / Gemini |
| `.agent/workflows/` | Antigravity workflows (slash commands), the shared source | Antigravity |
| `.claude/commands/*.md` | Relative symlinks to `.agent/workflows/*.md` | Claude Code |

## Adding things

- Instructions: edit `AGENTS.md` only.
- Workflow / slash command: create `.agent/workflows/<name>.md` (YAML frontmatter with `description`, then numbered steps), then `ln -s ../../.agent/workflows/<name>.md .claude/commands/<name>.md`.
- Rules (Antigravity): `.agent/rules/<name>.md`. For Claude, prefer putting the rule in `AGENTS.md`, or symlink into `.claude/rules/`.
- Skills: put `SKILL.md` folders in `.agent/skills/<name>/` and symlink the folder to `.claude/skills/<name>`.

Keep symlinks relative so they work on any checkout. Local-only files (`.claude/settings.local.json`, `CLAUDE.local.md`, `.gemini/`) are gitignored.
