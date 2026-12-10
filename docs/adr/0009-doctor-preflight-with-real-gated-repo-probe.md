# 0009. A `doctor` preflight that actually tries to fetch gated files

**Status:** Accepted (retrospective, inferred 2026-12-10)

## Context
Failures in this stack show up late (a 20 GB download, a forty-minute run): gated Llama-3.2-3B access, missing ffmpeg/uvx, wrong-architecture torch, low disk. `HfApi.model_info` answers even for gated repos the user cannot read.

## Decision
`videocortex doctor` runs structured `Check`s (ok/warn/fail/unknown) in about five seconds: python ≥3.11, torch + accelerator, tribev2 importable (with neuralset warnings silenced), render stack, ffmpeg, uvx/uv, fsaverage5, disk ≥ 20 GB, HF token, and per-repo reachability. For gated repos it downloads one small probe file (`config.json` / `config.yaml`) to prove access and distinguishes `GatedRepoError`. Scopes: full model scope, `--offline` (skip network), and `--renderer` (python, nilearn stack, ffmpeg, fsaverage5; torch absence is not a failure). Exit code is non-zero only on `fail`. The deck exposes the same checks (`/api/doctor?scope=`), and `setup_and_run.sh` runs it before fetch/render.

## Consequences
### Positive
- Early, actionable failures with a fix hint per check; tested output format and scopes.
### Negative
- The gated probe downloads a file (side effect; uses default HF cache, not the `--cache-dir`).
- `WEIGHTS_BUDGET_GB = 20` is a rough constant; disk is checked on `$HOME`, not on the HF cache location.
- Check order/names are asserted by tests and by the deck KPI tiles, so renames ripple.

## Alternatives considered
- Metadata-only HF check (rejected in the `check_hf_access` docstring).

## Evidence
- `src/videocortex/doctor.py`, `src/videocortex/cli.py::cmd_doctor`, `src/videocortex/web/runner.py::doctor_report`, `tests/test_doctor.py`, `setup_and_run.sh`
- Commit `b345895`
