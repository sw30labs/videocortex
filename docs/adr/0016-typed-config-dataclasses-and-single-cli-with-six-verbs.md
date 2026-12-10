# 0016. Plain slotted dataclasses for config and one six-verb CLI over shared handlers

**Status:** Accepted (retrospective, inferred 2026-12-10)

## Context
The same operations are reachable from the CLI, the setup script and the deck; options for model, still rendering, and overlay differ and must not leak into each other.

## Decision
Three `@dataclass(slots=True)` configs ("two dataclasses, no magic" per docstring; a third, `OverlayConfig`, was added): `RunConfig`, `RenderConfig`, `OverlayConfig`, with `OverlayConfig.as_render()` forcing `stride=1, max_frames=0, contact_sheet=False`. `cli.py` exposes `doctor, fetch, render, draw, overlay, serve` via argparse with lazy imports in handlers; `--device` uses `choices`; `render` requires exactly one of video/audio/text (mutually exclusive group plus `RunConfig.stimulus()`); the overlay command inherits cmap/percentile/threshold from the run manifest when not given. The deck reuses the same configs. A comment records a trap: argparse defaults must not be read from slotted-dataclass class attributes (member descriptors).

## Consequences
### Positive
- Clear boundaries; defaults tested (`test_cli.py`, `test_config.py`).
### Negative
- Defaults are repeated in `cli.py`, `config.py` and `web/runner.py` and must be kept in sync by hand; validation is split between argparse and `_parse_*` functions in the deck.
- Manifest inheritance code is duplicated between `cli.cmd_overlay` and `runner._run_overlay`.

## Alternatives considered
- Not stated. (inferred) pydantic/Hydra-style config; a single mega-config.

## Evidence
- `src/videocortex/config.py`, `src/videocortex/cli.py`, `src/videocortex/web/runner.py::_parse_*`, `tests/test_cli.py`, `tests/test_config.py`
- Commit `b345895`
