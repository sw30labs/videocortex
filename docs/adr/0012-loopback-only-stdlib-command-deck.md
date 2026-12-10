# 0012. Ship a loopback-only, stdlib-HTTP command deck with a single job slot

**Status:** Accepted (retrospective, inferred 2026-12-10)

## Context
Users want to run doctor, launch encodes/overlays and browse runs from a browser, but the tool is a local research instrument whose encode "is not a remote API".

## Decision
`videocortex serve` runs a `ThreadingHTTPServer` (stdlib; "no FastAPI, no extra web deps") on `127.0.0.1:8730` with a single self-contained static page (inline CSS/JS, no external assets; polling every 1.5 s, "no WebSocket"). Security posture implemented in code: bind host must be loopback (otherwise `SystemExit`); `Host` header pinned to loopback names and the listener port (DNS-rebinding defence, 421 otherwise); `/api/` and `/media/` and job POSTs refuse non-loopback peers; POST requires `Content-Type: application/json`, `Content-Length`, ≤64 KB; run ids are single path components resolved inside the runs dir; media is suffix-allowlisted (no `.npy`), traversal-checked, and served with Range support; response headers `nosniff`, `X-Frame-Options: DENY`, `no-referrer`. Jobs run in one daemon worker thread guarded by a non-blocking lock (second job → HTTP 409), progress kept in an in-memory ring (25 jobs, 200 events each); `set_job_handler` is a test hook so tests never load TRIBE.

## Consequences
### Positive
- Zero extra dependencies; tested for traversal, Host pinning, 415/409 behaviour, Range, and that the page only calls real endpoints.
### Negative
- State is in memory only (history lost on restart); one job at a time.
- Render/overlay requests accept arbitrary absolute input and output paths (`out`, `video`) from any loopback client; this is bounded by the loopback+Host+JSON controls but is not sandboxed (observed).
- `_run_render` temporarily swaps the module global `pipeline._progress`, which is safe only because jobs are serialised.
- The deck's render form exposes a subset of CLI options (no `ramp_frac`, checkpoint, batch sizes), and the render job passes none of the laptop batch settings explicitly (they come from `RunConfig` defaults).

## Alternatives considered
- FastAPI/WebSocket stack (rejected in docstrings: "no FastAPI, no extra web deps", "no WebSocket"); job queue (rejected: "not something to queue behind").

## Evidence
- `src/videocortex/web/server.py`, `src/videocortex/web/runner.py`, `src/videocortex/web/static/index.html`, `src/videocortex/cli.py::cmd_serve`, `pyproject.toml` (`package-data` for `web/static/*`)
- `tests/test_web.py`, `tests/test_cli.py::test_serve_*`, `README.md` (deck paragraph)
- Commit `b345895`
