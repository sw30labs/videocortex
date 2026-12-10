# 0003. Keep the renderer torch-free; make model dependencies an opt-in extra

**Status:** Accepted (retrospective, inferred 2026-12-10)

## Context
The model stack is large (torch plus roughly 15–20 GB of encoder weights, and a gated Llama repo). Most iteration (re-drawing, overlays, the deck, tests) does not need it.

## Decision
Split dependencies: base install is numpy/nilearn/nibabel/matplotlib/scipy/pillow/huggingface_hub; `[predict]` adds `tribev2` and `torch>=2.5.1,<2.7`; `[dev]` adds pytest. `render.py` "depends on nilearn alone" (no torch, no VTK; spin globe is matplotlib too). Heavy imports are deferred inside functions (e.g. `pipeline.predict` imports `model` lazily; `cli` handlers import on demand). `RunConfig` (model half) and `RenderConfig` (picture half) are separate dataclasses so `draw` runs without torch. `huggingface_hub` stays in the base set so `doctor` can warn about the gated repo before the heavy install.

## Consequences
### Positive
- `videocortex draw`, `overlay`, `serve` and most tests work on a machine that never installed torch; renderer is testable in CI without a GPU.
- Fast first-run: `setup_and_run.sh` default path installs no torch.
### Negative
- Two install modes to document and test; behaviour differs by what is installed (several tests `importorskip` torch / neuralset).
- `torch<2.7` upper bound mirrors upstream and the whisperx pins; will need revisiting.

## Alternatives considered
- Not stated. (inferred) Single install with everything; separate packages for renderer and predictor.

## Evidence
- `pyproject.toml` comments ("Deliberately light…", "Kept separate on purpose"), `README.md` ("`render.py` deliberately depends on nilearn alone"), `src/videocortex/config.py` docstring, `src/videocortex/render.py` docstring
- `tests/test_patches.py`, `tests/test_doctor.py` (`skipif`/`importorskip`)
- Commit `b345895`
