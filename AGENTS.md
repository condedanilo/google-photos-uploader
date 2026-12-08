# AGENTS.md

Canonical, tool-neutral instructions for AI coding agents. Claude Code and Google Antigravity both read this file directly; it is the only instructions file. See `docs/AGENT_SETUP.md`.

## Project overview

`gphotos-uploader` is a Python CLI (`gphotos`) that bulk-uploads photos/videos from a local drive to Google Photos. It is resumable (SQLite state), deduplicates by SHA-256 content hash, compresses locally before upload, and uploads in parallel. See `README.md` for user docs and `PRD_Photo_Uploader_EN.md` for requirements and roadmap.

## Stack

- Python >= 3.11, packaged with hatchling, managed with `uv` (`uv.lock` is committed)
- CLI: Typer + Rich; HTTP: httpx; auth: google-auth / google-auth-oauthlib
- Media: Pillow, pillow-heif, piexif; `ffmpeg` on PATH for video transcoding (optional)
- Tests: pytest, pytest-cov, respx (HTTP mocking)

## Layout

- `cli/` - Typer entry point (`cli/main.py`, script `gphotos`), `cli/commands/{init,auth,upload}.py`, Rich rendering in `cli/display.py`
- `uploader/` - core logic: `orchestrator.py` (thread pool + serialized batchCreate loop), `worker.py` (per-file upload), `api_client.py`, `auth.py`, `compressor.py`, `config.py`, `state.py` (SQLite, WAL), `scanner.py`, `hasher.py`, `retry.py`, `errors.py` (human-readable error mapping), `models.py`, `notifier.py`
- `tests/unit/`, `tests/integration/` - pytest suites; image fixtures are generated at test time (no binary files in git)
- `config/uploader.example.toml` - example config (the real `uploader.toml` is gitignored)

## Commands

```bash
uv sync --extra dev                      # install incl. dev deps
uv run pytest --no-cov -q                # full test suite (see Gotchas for the coverage gate)
uv run pytest tests/unit/test_hasher.py -v   # single file
uv run gphotos --help                    # run the CLI
```

No linter/formatter is configured in `pyproject.toml`; do not assume one.

## Conventions

- Modules use `from __future__ import annotations` and docstrings explaining design; follow that style.
- Surface API/OS failures through `uploader/errors.py` so users get plain-language messages.
- `StateStore` guards all writes with a lock (shared across worker threads); keep new writes inside it.
- `batchCreate` calls are intentionally serialized on the main thread; only byte uploads run in workers.
- Tests must not need real Google credentials or large binary fixtures; mock HTTP with `respx`.
- Update `README.md` when CLI flags or config keys change.

## Gotchas

- `pyproject.toml` sets `addopts = "--cov=uploader --cov=cli ..."` with `fail_under = 80`. Running a subset of tests, or even the full suite (coverage is well below the 80% gate, about 49% when last measured), exits non-zero on coverage even when all tests pass. Judge by the pass/fail count; use `--no-cov` to silence the gate.
- Linux HEIC needs system `libheif`; video transcoding needs `ffmpeg`.

## Security

- Never commit `client_secret*.json`, `token*.json`, `credentials*.json`, `*.token`, `uploader.toml`, or `*.db` (all gitignored). Never log tokens.
- OAuth scope is deliberately minimal (`photoslibrary.appendonly`); do not widen it without an explicit request.
- Do not run real uploads or the OAuth flow from an agent session.
