---
name: test
description: Run the gphotos-uploader test suite and report results. Use when running tests or verifying code changes.
---

1. Install dependencies: `uv sync --extra dev`
2. Run the suite: `uv run pytest --no-cov -q`. If the user names a path or a `-k` expression, add it to narrow the scope.
3. Report the pass/fail counts and the names of any failing tests, with the relevant traceback lines.
4. Optionally run plain `uv run pytest` to see coverage, and note that the 80% coverage gate currently fails (see the Gotchas in AGENTS.md).
