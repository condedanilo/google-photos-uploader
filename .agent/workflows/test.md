---
description: Run the gphotos-uploader test suite and report results
---

1. Install dependencies: `uv sync --extra dev`
2. Run the suite: `uv run pytest --no-cov -q` (add a path or `-k` expression if `$ARGUMENTS` narrows the scope)
3. Report the pass/fail counts and any failing test names with the relevant traceback lines.
4. Optionally run `uv run pytest` to see coverage; note the 80% gate currently fails (see AGENTS.md gotchas).
