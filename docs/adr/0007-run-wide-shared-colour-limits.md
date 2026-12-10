# 0007. Compute colour limits once per run (robust percentile), never per frame

**Status:** Accepted (retrospective, inferred 2026-12-10)

## Context
Per-frame normalisation makes a quiet moment look as vivid as a loud one. The README calls this "the one design decision worth defending" and "quietly dishonest".

## Decision
`render.compute_limits` takes a symmetric limit `vmax = percentile(|x|, 99)` over the whole prediction (finite values only; falls back to max|x| or 1.0), and `threshold = vmax * threshold_frac` (default 0.25). Every plate, contact-sheet tile, PIP card and spin palette receives these as arguments. Below-threshold vertices stay sulcal grey. A soft-threshold ramp (`ramp_frac`, default 0.5) folds a linear alpha ramp into the colormap (or into the palette in the spin path) so colour fades in instead of popping, which would strobe during spins. The energy ribbon uses sqrt compression on a shared normalised scale.

## Consequences
### Positive
- Comparable frames and clips; one colourbar per contact sheet; a regression test fails if per-frame rescaling returns (`test_colour_scale_is_shared_across_frames`, `slow`).
- Percentile is robust to a single outlier vertex (tested).
### Negative
- Limits depend on the whole run, so cached PIP cards must be invalidated when limits change (they are, via `meta.json`).
- Quiet clips can look nearly empty; the ribbon exists to explain that.
- The colourbar uses the plain `cmap`, not the soft-ramp colormap, so it does not show the fade band (observed; see assumptions register).

## Alternatives considered
- Per-frame min/max or percentile scaling (explicitly rejected in docs). Hard threshold (nilearn default `threshold=`), replaced by the ramp for strobing reasons given in docstrings.

## Evidence
- `src/videocortex/render.py` (`compute_limits`, `soft_threshold_cmap`, `draw_energy_ribbon`), `src/videocortex/spin.py::vertex_palette`, `src/videocortex/config.py`, `README.md` ("One design decision worth defending")
- `tests/test_render.py`, `tests/test_viz_polish.py`
- Commit `b345895`
