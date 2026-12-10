# 0001. Scope the tool to the encoding direction and an average subject

**Status:** Accepted (retrospective, inferred 2026-12-10)

## Context
The repo wraps Meta's TRIBE v2, a model that predicts fMRI responses to stimuli. Brain-imaging demos are easy to misread as "mind reading" (the README names MinD-Vis / MinD-Video as the opposite, decoding, direction). The project is shown with slides, overlays on film, and a UI, so the output can be misinterpreted.

## Decision
Position and build the project strictly as an **encoding** instrument: stimulus in, predicted average-subject cortical response out (fsaverage5, 20,484 vertices, no subcortex, TR ≈ 1.49 s, upstream 5 s haemodynamic offset). The "not a decoder / not your cortex" framing is repeated in the README, quickstart, deck UI ("Encoding, not decoding" panel, side footer and page footer) and the server banner, and a test asserts the UI contains it.

## Consequences
### Positive
- Consistent, honest framing across CLI, docs and UI; reduces risk of over-claiming.
- Scope is narrow, which keeps the renderer and model wrapper simple.
### Negative
- No subcortical structures, no per-subject prediction, and no temporal structure finer than a TR are offered.
- Honesty copy is duplicated in several files and can drift.

## Alternatives considered
- Not stated in the repo. (inferred) Presenting results without disclaimers, or a decoding feature, were implicitly rejected; the README only explicitly distinguishes the decoding direction.

## Evidence
- `README.md` ("What this is not", "Read it honestly"), `examples/quickstart.md` §4
- `src/videocortex/web/static/index.html` (`.honesty` block), `src/videocortex/web/server.py` (startup banner)
- `tests/test_web.py::TestWebAssets::test_index_says_encoding_not_decoding`
- Commit `b345895`
