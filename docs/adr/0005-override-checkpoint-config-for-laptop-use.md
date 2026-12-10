# 0005. Rewrite the checkpoint's hard-coded config via dotted-path overrides

**Status:** Accepted (retrospective, inferred 2026-12-10)

## Context
The published TRIBE v2 checkpoint config hard-codes `device: cuda` in each of four frozen feature extractors, and ships `data.batch_size=8`, `data.num_workers=20` tuned for a Slurm node (README macOS note 2).

## Decision
`config.FEATURE_EXTRACTORS` pins, per modality, the HF repo, the exact dotted device key, optional batch key, whether it is gated, and a small probe file. `model.build_config_overrides` maps these onto a flat dict of dotted keys passed as `config_update` to `TribeModel.from_pretrained` (relying on `exca.ConfDict` resolving dotted keys), plus `data.batch_size=1`, `data.num_workers=0`, and per-extractor batch size 1. The same table feeds `weights.py`, `doctor.py` and the manifest.

## Consequences
### Positive
- One source of truth for the extractors; a test fails if an extractor is missed.
- Laptop-safe defaults avoid OOM kills.
### Negative
- Key paths must match the published YAML exactly; an upstream rename breaks loading at runtime (not caught by the offline tests, which only check key shape).
- Batch size 1 / workers 0 trade throughput for memory (inferred: no benchmark in repo).
- `FEATURE_EXTRACTORS` stores `gated` as the strings `"yes"`/`"no"` rather than booleans.

## Alternatives considered
- Not stated. (inferred) Editing a local copy of the checkpoint YAML; rebuilding the config tree.

## Evidence
- `src/videocortex/config.py` (`FEATURE_EXTRACTORS`), `src/videocortex/model.py`, `tests/test_config.py::test_overrides_*`, `README.md` macOS note 2
- Commit `b345895`
