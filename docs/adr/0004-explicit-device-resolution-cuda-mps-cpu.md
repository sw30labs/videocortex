# 0004. Resolve devices CUDA → MPS → CPU, and fail loudly on explicit unavailable devices

**Status:** Accepted (retrospective, inferred 2026-12-10)

## Context
Upstream resolves `device="auto"` as CUDA-or-CPU, which on Apple Silicon silently means CPU ("roughly an order of magnitude slower" per `device.py`). Some ops are missing from the MPS backend (as of torch 2.6).

## Decision
`device.select_device` is a pure function (`auto` → cuda if available, else mps, else cpu). Explicitly requested `cuda`/`mps` that is unavailable raises `DeviceError` instead of falling back ("silent fallback is how you end up wondering why it took 40 minutes"). `PYTORCH_ENABLE_MPS_FALLBACK=1` is set with `setdefault` before torch import so missing MPS ops drop to CPU per-op. `probe()` returns a dict rather than raising, and drives both `doctor` and the deck's `/api/health`.

## Consequences
### Positive
- Metal is used by default on Macs; decision logic is unit-tested without torch.
- Misconfiguration is visible (log line `device: mps (Apple arm64 / Metal)`).
### Negative
- Per-op CPU fallback can hide slow ops; the env var is only effective if set before torch import.
- `health()` in the deck re-implements the cuda/mps/cpu priority instead of calling `select_device` (duplicated logic).

## Alternatives considered
- Silent fallback on explicit devices (rejected in code/tests). Delegating to upstream "auto" (rejected, see Context).

## Evidence
- `src/videocortex/device.py`, `src/videocortex/web/runner.py::health`, `tests/test_device.py`, `README.md` macOS note 1
- Commit `b345895`
