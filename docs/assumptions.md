# Assumptions register

Companion to the retrospective ADRs in [`adr/`](adr/) (inferred 2026-12-10 from commit `b345895`). Items are things the ADRs assume but the repo does not state outright, plus read-coverage notes.

| ID | Assumption | Why needed | Evidence/source | How to verify | Confidence | Status |
|----|-----------|-----------|-----------------|---------------|------------|--------|
| A-001 | All decisions are those of the single author, Nicolas Cravino; there are no external contributors or reviewers. | ADRs attribute decisions to "the project". | One commit, author Nicolas Cravino; `LICENSE`, `pyproject.toml` authors. | Ask the owner; check upstream history if the repo was squashed. | high | open |
| A-002 | The single commit (2026-08-29) is a squash/import of earlier work, so the ADR dates cannot be placed on a timeline. | Several comments describe past iterations ("used to tell only half", "previously showed neither"). | Comments in `stimulus.py`, `render.py`, `overlay.py` vs one-commit history. | Owner confirms whether earlier history exists elsewhere. | medium | open |
| A-003 | Alternatives for most decisions (fork vs wrap, FastAPI vs stdlib, other atlases, other licences) were considered only in the sense recorded in docs/comments; the remaining "alternatives" in the ADRs are inferred, not documented. | ADR format requires alternatives. | ADRs 0001, 0002, 0003, 0005, 0006, 0008, 0013, 0014, 0015, 0016 mark them "(inferred)". | Owner review. | medium | open |
| A-004 | Batch size 1 / workers 0 / feature batch 1 are conservative for memory rather than benchmarked optima. | ADR 0005 consequences. | `config.py` comment ("good way to get OOM-killed"); no benchmark files. | Time a run with larger batch sizes on target hardware. | medium | open |
| A-005 | Float32 eager attention for Llama on MPS is slower/heavier than SDPA would be if it worked. | ADR 0006 negative consequence. | `patches.py` docstring (SDPA aborts; eager+fp32 "actually returns"). | Benchmark, or test newer torch where GQA SDPA may be fixed. | medium | open |
| A-006 | `tribev2` is intentionally installed from an unpinned git URL (not an oversight). | ADR 0002 negative consequence. | `pyproject.toml` predict extra; no lockfile in repo. | Ask owner; consider pinning a commit. | medium | open |
| A-007 | `patches.py` workarounds target upstream as of March 2026 (per its docstring) and have not been rechecked against a newer upstream. | ADR 0006 maintenance risk. | `patches.py` module docstring. | Re-run on a current `tribev2` main and check each patch is still needed. | medium | open |
| A-008 | The 87% mesh-edge agreement quoted for Destrieux-on-fsaverage5 was measured by the author; the check script is not in the repo. | ADR 0013 relies on that claim. | `regions.py` docstring. | Re-derive: compare label agreement across mesh edges under correct vs permuted ordering. | medium | open |
| A-009 | The Zoom/screen-record MOV timestamp and AAC edit-list issues described in `overlay.py` comments are real incidents the author hit, not hypotheticals. | ADR 0010 rationale. | Comments in `target_fps`, `_audio_map_args`, `hold_schedule`; ffmpeg regression tests. | Owner confirms; tests cover synthetic cases only. | medium | open |
| A-010 | `lag_mode=stimulus` as the default is chosen because upstream already shifts predictions 5 s into the past; `scanner` adds the delay back for scanner-time fidelity. | ADR 0010. | README ("What this is not", overlay table); `OverlayConfig.hemodynamic_offset_s=5.0`. | Verify upstream `TribeModel` offset behaviour in `facebookresearch/tribev2`. | medium | open |
| A-011 | The deck's port 8730 and the 64 KB request cap are arbitrary choices. | ADR 0012. | `web/__init__.py`, `server.py`. | None needed; owner may confirm. | low | open |
| A-012 | The deck is a single-user local tool; arbitrary loopback-accessible input/output paths are acceptable for that threat model. | ADR 0012 negative consequence. | `runner._existing_file`, `_parse_render(out)`; Host/peer/JSON controls in `server.py`. | Owner confirms threat model; consider restricting `out` to the runs dir. | medium | open |
| A-013 | MIT for the wrapper was chosen for permissiveness; no rationale is stated. | ADR 0015. | `LICENSE`, `NOTICE.md`. | Owner confirms. | low | open |
| A-014 | V-JEPA2 (`facebook/vjepa2-vitg-fpc64-256`) licence terms are as per its model card; NOTICE does not name a licence. | ADR 0015. | `NOTICE.md` ("See the model card"). | Read the HF model card. | low | open |
| A-015 | The sibling repo `sw30labs/videocortex-spark` is a separate project (DGX Spark port) that shares the renderer design; this repo is the Apple Silicon variant. | ADR README cross-reference. | README of `videocortex-spark` (read-only `gh api`): "separate project… the Apple Silicon / laptop port". Sibling code was not read. | Diff the two repos' `render.py`/`overlay.py` if sync matters. | medium | open |
| A-016 | `iter_spin_frames` and `_is_cpu_whisperx` are retained intentionally (tested helpers) though production code does not call them. | ADR 0006 / 0011 negative notes. | `spin.py`, `patches.py`; usage only in `tests/`. | Owner decides keep or delete. | medium | open |
| A-017 | No CI, hooks, Dockerfile or deploy exist for this repo (so adding `docs/` cannot break anything). | PR safety statement. | `git ls-files` (no `.github`, no Dockerfile); `gh api repos/sw30labs/videocortex/pages` → 404; `setuptools` finds `src` only. | Re-check if CI is added. | high | confirmed |

## Read coverage notes
- Read in full as text: all `src/`, `tests/`, `examples/*.py|md`, `README.md`, `NOTICE.md`, `LICENSE` (header only; standard MIT text), `pyproject.toml`, `Makefile`, `.gitignore`, `setup_and_run.sh`, `web/static/index.html` (HTML, CSS, JS) and `favicon.svg`.
- Read by structure only: the 8 JPEGs under `docs/assets/` and `examples/sample_run/contact_sheet.png` (2288×726 RGBA PNG): file type/size and how the README references them; image contents were not inspected.
- Git history: one commit, all files added; no later commits to diff.
- Code was read, not executed; test claims are from reading test source, not from running the suite.

## Questions for the owner (judgement calls, not decided here)
1. **Overlay options vs behaviour.** README/CLI/deck advertise `--no-monitor`, `--no-ribbon`, `--no-regions` for the overlay, but the default 2×2 path (`render_pip_card`/`render_pip_series`) always applies the bezel and shows neither ribbon nor region names; only `--spin` honours them. Intended, or should the docs say "spin only"?
2. **Colourbar vs soft ramp.** `_colorbar` draws the plain `cmap`, while plates use the soft-ramp alpha colormap; the "sulcal grey = |x| < threshold" label ignores the fade band. Intended simplification?
3. **Filmstrip timing.** Contact-sheet filmstrip frames are grabbed at `timestamps[i]` (prediction clock) with no 5 s stimulus offset, while the README stresses frame *i* ≈ stimulus at *i* − 5 s. Is the filmstrip meant to show the segment's own start time or the lagged stimulus? (The overlay's default `stimulus` lag mode shows the plate at the same timestamp.)
4. **Dead helpers.** Keep or remove `spin.iter_spin_frames` (test-only; docstring does not match its yield) and `patches._is_cpu_whisperx` (test-only)?
5. **Reproducibility.** Pin `tribev2` to a commit/tag (and consider a lockfile)?
6. **Deck path handling.** Should deck `out`/`video`/`text` paths be constrained (e.g. outputs inside the runs dir)?
7. **`setup_and_run.sh --render` on macOS bash 3.2.** Empty `"${RENDER_EXTRA[@]}"` under `set -u` can fail on bash < 4.4; worth a test or a guard?
8. **Run dir naming.** Same-stem inputs overwrite each other's run directory; acceptable?
9. **Minor doc drift.** `whisperx_cpu_compat` docstring says three assumptions but lists four; `make clean` uses `**` which `sh` does not expand recursively.
