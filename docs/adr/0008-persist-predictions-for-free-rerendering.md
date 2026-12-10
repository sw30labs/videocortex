# 0008. Persist raw predictions and a manifest so pictures can be re-rendered without the model

**Status:** Accepted (retrospective, inferred 2026-12-10)

## Context
Inference costs minutes to tens of minutes per clip on Metal; changing a colormap, view set or overlay should not repeat it.

## Decision
`pipeline.run` writes, per stimulus, `runs/<stimulus-stem>/predictions.npy` (n_timesteps × 20484 float32), `timestamps.npy`, `manifest.json` (config, versions, timings, model/extractor repos, result summary including `hemodynamic_offset_s` and `tr_s`) plus rendered frames. `draw` re-renders from `predictions.npy`; `overlay` re-renders from the run directory. The run directory is named after the stimulus stem so repeat runs overwrite rather than pile up (`run_dir_for`). `--no-save-predictions` exists as an opt-out.

## Consequences
### Positive
- Cheap iteration; runs are reproducible-ish from the manifest; the deck can list runs by scanning directories (`runner._is_run_dir`).
### Negative
- Two videos with the same filename stem overwrite each other's run directory.
- Overlay requires `timestamps.npy`; runs from before that feature need re-encoding (explicit error message).
- The manifest records the video path as given, so moving the source video breaks `overlay` without `--video`.
- `hemodynamic_offset_s` in the manifest is hard-coded to 5.0 rather than read from upstream.

## Alternatives considered
- Not stated. (inferred) Caching only rendered images; re-running inference each time.

## Evidence
- `src/videocortex/pipeline.py`, `src/videocortex/config.py::write_manifest`, `src/videocortex/overlay.py::load_run/resolve_video`, `README.md` ("Output"), `tests/test_config.py::test_manifest_round_trips`
- Commit `b345895`
