# 0015. License the wrapper MIT and document upstream non-commercial terms separately

**Status:** Accepted (retrospective, inferred 2026-12-10)

## Context
The wrapper code is the author's, but TRIBE v2 code and weights are CC-BY-NC-4.0, Llama-3.2-3B is gated under its community licence, and other encoders have their own terms.

## Decision
`LICENSE` is MIT (copyright 2026 Nicolas Cravino); `pyproject.toml` declares `license = { text = "MIT" }`. `NOTICE.md` states that installing the wrapper does not relicense upstream components, lists each extractor with its licence note, mentions whisperx as an unvendored subprocess, and gives the paper attribution. README, setup script output and the deck UI repeat the "CC-BY-NC / gated" reminder. No model code or weights are vendored; `doctor` and `fetch` surface the gated repo distinctly.

## Consequences
### Positive
- Clear separation of what the repo licenses from what it drives; users are warned before running.
### Negative
- The effective use of the whole pipeline is non-commercial regardless of MIT; MIT could be misread without the notice.
- Licence facts for V-JEPA2 are deferred to "see the model card" (not verified in the repo).

## Alternatives considered
- Not stated. (inferred) A non-commercial licence for the wrapper itself.

## Evidence
- `LICENSE`, `NOTICE.md`, `pyproject.toml`, `README.md` (Licence), `setup_and_run.sh` (CC-BY-NC echo), `web/static/index.html` (footer)
- Commit `b345895`
