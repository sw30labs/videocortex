# 0013. Name the active regions per TR using nilearn's Destrieux surface atlas

**Status:** Accepted (retrospective, inferred 2026-12-10)

## Context
A coloured blob says "something happened here"; a slide needs a claim a reviewer can read.

## Decision
`regions.py` maps each fsaverage5 vertex to a Destrieux label using `nilearn.datasets.fetch_atlas_surf_destrieux`, which ships on fsaverage at 10,242 vertices per hemisphere (same count/order as fsaverage5). The docstring records a verification (≈87% mesh-edge label agreement versus ≈1% for a wrong ordering). Ids are made unique across hemispheres by offsetting the right hemisphere; region 0 (unknown/medial wall) is excluded; top-k (default 3) regions per TR are ranked by mean |signal| and shown as "L/R <name>" in plate titles and PIP/spin footers. Failure to fetch the atlas is non-fatal (warning, labels skipped); `--no-regions` disables.

## Consequences
### Positive
- Readable captions; vectorised via `bincount`; guarded by assertions and tests on completeness/uniqueness.
### Negative
- Requires a possible network fetch (atlas), unlike the bundled fsaverage5 surfaces.
- Ranking by mean |signal| ignores region size and sign; `min_signum` is defined but callers use the default 0.0 (observed).
- Names appear in output as if they were findings; consistent with ADR 0001 only if read as "drives", not "thinks".

## Alternatives considered
- Not stated. (inferred) Other atlases (Glasser, Schaefer) or no labels.

## Evidence
- `src/videocortex/regions.py`, `src/videocortex/render.py::render_series`, `src/videocortex/overlay.py::_overlay_spin`, `tests/test_viz_polish.py` (region tests)
- Commit `b345895`
