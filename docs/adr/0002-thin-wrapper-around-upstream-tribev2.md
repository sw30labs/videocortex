# 0002. Wrap upstream TRIBE v2 rather than fork or re-implement it

**Status:** Accepted (retrospective, inferred 2026-12-10)

## Context
TRIBE v2 (`facebookresearch/tribev2`) owns the model, checkpoint and feature extractors, but its code assumes an NVIDIA/Slurm environment. The goal is to run it on a Mac and render results nicely.

## Decision
Keep this repo as "the local instrument around" upstream: depend on `tribev2` via a git URL in an optional extra, call `TribeModel.from_pretrained` directly, and return the upstream object **unwrapped** (`model.load_model` docstring: so anything upstream adds later stays reachable). Compensate for upstream assumptions with small, documented overrides and runtime patches (see ADR 0005, 0006) rather than copying upstream code.

## Consequences
### Positive
- Small codebase; upstream model improvements arrive without merging.
- Each patch names the upstream behaviour it works around so it can be deleted later.
### Negative
- Tied to upstream internals (`neuralset` classes, `exca` config keys, `tribev2.demo_utils`, the `uvx whisperx` command shape); upstream refactors can break this silently. `patches.py` states it was written against upstream `main` as of March 2026.
- `tribev2` is installed from an unpinned git URL (no commit or tag), so builds are not reproducible.

## Alternatives considered
- Not stated. (inferred) Forking upstream; vendoring the model; wrapping `TribeModel` in a custom class (the docstring explicitly says "we deliberately don't wrap it").

## Evidence
- `pyproject.toml` (`[project.optional-dependencies].predict`), `src/videocortex/model.py`, `src/videocortex/patches.py` (module docstring), `README.md` intro
- Commit `b345895`
