# 0010. Build the PIP overlay from dense per-TR cards composited by ffmpeg, locked to stimulus time

**Status:** Accepted (retrospective, inferred 2026-12-10)

## Context
The contact sheet samples at most 60 TRs and uses a different geometry; a film overlay needs every TR on the source clock, with audio intact. Source clips (e.g. Zoom/screen-record MOVs, per docstrings) have unreliable timestamps.

## Decision
`overlay` is a second product beside `draw`. It renders every TR (optionally strided; never widen-stride) as a rounded RGBA card with a monitor bezel into `pip/frame_XXXXX.png` using `OverlayConfig` (separate from `RenderConfig` so `max_frames` cannot leak in), writes an ffconcat file with per-card hold durations (`hold_schedule`: gaps become longer holds, last card holds to EOF but not past it), and calls ffmpeg `overlay`. Timing choices: `lag_mode=stimulus` (default) shows each plate at its timestamp; `scanner` delays by 5 s. Robustness choices recorded in code comments: rebuild a constant-frame-rate base clock (`setpts` + `fps`, `target_fps` from frame count), re-encode audio to AAC 48 kHz stereo (never `-c:a copy`), tag output bt709 via `setparams`, optional VideoToolbox encode, PIP size floor on small sources and larger fraction on portrait. Cards are cached with a `meta.json` fingerprint (`pip-v2` layout, limits, config) and rebuilt on mismatch or `--force`.

## Consequences
### Positive
- Frame-accurate, shared-scale overlay; audio no longer drops mid-clip (regression-tested with ffmpeg when available).
### Negative
- Requires ffmpeg/ffprobe on PATH; heavy (one matplotlib 3D render per TR).
- Card cache key omits some options (e.g. `regions`, `monitor`), and in the 2×2 path the `monitor`, `ribbon` and `regions` options appear to have no effect (observed: `render_pip_card` always applies the bezel; see assumptions/questions).
- `-fflags +genpts`, concat-based image input, and `eof_action=repeat` are ffmpeg-version-sensitive (inferred).

## Alternatives considered
- Reusing `frames/` from the contact-sheet run (explicitly rejected in the `overlay.py` docstring and README). `-c:a copy` (rejected in comments). Hard-wiring stimulus-lag only (a `scanner` mode is offered).

## Evidence
- `src/videocortex/overlay.py`, `src/videocortex/render.py` (`render_pip_card`, `render_pip_series`, `apply_monitor_frame`), `src/videocortex/config.py::OverlayConfig`, `README.md` (Overlay table, "Output")
- `tests/test_overlay.py` (`test_hold_schedule_*`, `test_compose_ffmpeg_*`, `test_target_fps_*`)
- Commit `b345895`
