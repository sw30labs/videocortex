# 0006. Isolate upstream workarounds as runtime patches in `patches.py`

**Status:** Accepted (retrospective, inferred 2026-12-10)

## Context
Beyond config, running upstream off CUDA fails in four ways documented in the README/`patches.py`: neuralset's `device` Literal rejects `mps`; Llama-3.2 grouped-query attention (24 query / 8 KV heads) aborts MPSGraph SDPA with an LLVM error and no traceback; `uvx whisperx` is invoked with a hard-coded `--compute_type float16` that faster-whisper refuses on CPU; and unpinned `uvx` follows the newest Python (3.14) and a torchaudio without `list_audio_backends`, while torch 2.6's `weights_only=True` rejects pyannote's VAD pickle.

## Decision
Keep each workaround small, idempotent and reversible in one module:
- `allow_mps_extractors()` widens the Literal on every `HuggingFaceMixin` subclass and rebuilds pydantic models.
- `llama_mps_eager()` wraps `HuggingFaceText._load_model` to force `attn_implementation="eager"` and float32 on MPS.
- `whisperx_cpu_compat()` is a context manager that temporarily replaces `subprocess.run`, rewriting only `uvx|uv ... whisperx` commands (pin `--python` ≤3.12, pin torch/torchaudio 2.6.0 on CPU, `float16`→`int8`, set `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1`), and restores the original even on exceptions. Transcript parsing stays upstream's.

## Consequences
### Positive
- Upstream stays unmodified; each patch is testable (`tests/test_patches.py`) and deletable.
### Negative
- Monkeypatching `subprocess.run` globally during `get_events_dataframe` is process-wide and not thread-safe (relevant if the deck ever ran jobs concurrently; it currently allows one).
- Depends on private-ish upstream names (`neuralset.extractors.*`, `_load_model`, pydantic `model_fields`).
- Float32 eager attention on MPS costs memory/speed (inferred; no measurements in repo).
- Minor doc drift: the `whisperx_cpu_compat` docstring says "Three upstream assumptions" but lists four; `_is_cpu_whisperx` is only used by tests.

## Alternatives considered
- Not stated. (inferred) Upstreaming fixes only; forking upstream; forcing CPU everywhere.

## Evidence
- `src/videocortex/patches.py`, `src/videocortex/pipeline.py` (`with whisperx_cpu_compat()`), `src/videocortex/model.py` (MPS branch), `tests/test_patches.py`, `README.md` macOS notes 3–4
- Commit `b345895`
