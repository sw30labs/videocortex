# 0014. Bootstrap with a script that proves the renderer first and makes the model opt-in

**Status:** Accepted (retrospective, inferred 2026-12-10)

## Context
The model path needs a 20 GB download, a gated licence and `uv`; a new user should first confirm the drawing half works on their machine.

## Decision
`setup_and_run.sh` (bash, `set -euo pipefail`) creates `.venv` (prefers `uv`, can fetch CPython 3.11; recreates an existing venv older than 3.11), installs `.[dev]` (or `.[predict,dev]` with `--predict`), runs pytest, runs `doctor --renderer` (or full `doctor` with `--predict`), and renders the synthetic sample. Flags: `--fetch`, `--render FILE [-- extra]`, `--deck`, `--setup-only`, `--no-tests`, `--no-sample`, `--no-open`; env `VIDEOCORTEX_PYTHON`, `VIDEOCORTEX_NO_OPEN`. It refuses `--fetch/--render` when doctor finds blockers, requires `uv` for the model path (upstream shells out to `uvx whisperx`), and exports `PYTHONPATH` to cover venvs whose editable `.pth` was skipped. A `Makefile` mirrors the common flows. A seeded synthetic prediction (`examples/make_sample.py`, 12 TRs, seed 11) plus a committed contact sheet make the demo reproducible without the model.

## Consequences
### Positive
- Fast first success; clear failure messages; same entry points for humans and CI-like runs.
### Negative
- macOS-centric (`open`, `brew install ffmpeg` hints, VideoToolbox), with partial Linux handling (`xdg-open`).
- `"${RENDER_EXTRA[@]}"` with an empty array under `set -u` can error on bash < 4.4 (macOS ships 3.2) when `--render` is used without extra flags (reading only; not run).
- `make clean` uses `**/__pycache__`, which plain `make`'s `sh` does not glob recursively.

## Alternatives considered
- Not stated. (inferred) Documenting manual steps only; a single always-full install.

## Evidence
- `setup_and_run.sh`, `Makefile`, `examples/make_sample.py`, `examples/sample_run/contact_sheet.png`, `.gitignore` (generated sample files ignored), `README.md` Install
- Commit `b345895`
