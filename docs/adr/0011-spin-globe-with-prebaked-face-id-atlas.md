# 0011. Render the spinning 3D globe from a pre-baked face-ID atlas, not per-frame plots

**Status:** Accepted (retrospective, inferred 2026-12-10)

## Context
A rotating inflated brain at video frame rate through `nilearn.plot_surf_stat_map` per frame "would be hours" (`spin.py` docstring). The project also avoids VTK (ADR 0003).

## Decision
`spin.bake_atlas` renders the joined inflated fsaverage5 mesh (both hemispheres, midline gap widened to ≥3 mesh units) at K azimuths (`360/az_step`, default 180 poses at 384 px) in matplotlib with antialiasing off, encoding each face's index in its RGB colour; the decoded face-ID buffer plus per-face Lambert shade is saved (`atlas.npz` + `atlas_meta.json` fingerprint). Each output frame is then a numpy lookup: per-vertex palette (sulcal Greys under the cmap at 0.7 alpha) → face colour → pixel, with palettes interpolated between TRs (adjacent TRs correlate ~0.94+ per docstring), poses blended between atlas azimuths, alpha feathered by 1 px blur, frames streamed raw RGBA to ffmpeg via stdin. Yaw only, rate clamped to 12–48°/s (default 24), fps ≥ 8 (default 24). Deck writes `overlay_spin.mp4` so it does not clobber the 2×2 overlay.

## Consequences
### Positive
- Baking is a one-off (cached); per-frame cost is numpy-only; smooth motion; no new dependencies.
### Negative
- Fixed elevation, yaw-only, 384 px atlas; face-averaged vertex colours (no per-pixel interpolation); stair-stepped silhouette needs the alpha blur workaround.
- Atlas memory/disk grows as `1/az_step`; a 180-pose atlas of uint16 IDs is sizeable (inferred, not measured).
- `iter_spin_frames` (coalescing generator) is exercised by tests but not used by the production path in `overlay.py` (observed; possibly leftover from an earlier design — see questions). Its docstring also says it yields RGBA frames while it yields `(key, duration)`.

## Alternatives considered
- Per-frame nilearn rendering (rejected: too slow). VTK/PyVista (rejected by design constraint in the docstring). Whole-second palette holds (rejected: reads as slideshow).

## Evidence
- `src/videocortex/spin.py`, `src/videocortex/overlay.py::_overlay_spin`, `tests/test_overlay.py` (`test_pose_index_*`, `test_composite_*`, `test_bake_atlas_*`), `tests/test_viz_polish.py`, `README.md` spin paragraph
- Commit `b345895`
