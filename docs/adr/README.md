# Architecture Decision Records

Retrospective ADRs inferred on 2026-12-10 from the repository at commit `b345895` (single commit, 2026-08-29, author Nicolas Cravino). Rationale that is not stated in the repo is marked "(inferred)" and tracked in [`../assumptions.md`](../assumptions.md).

| # | Title | Status |
|---|-------|--------|
| [0001](0001-encoding-direction-average-subject-scope.md) | Scope the tool to the encoding direction and an average subject | Accepted (retrospective) |
| [0002](0002-thin-wrapper-around-upstream-tribev2.md) | Wrap upstream TRIBE v2 rather than fork or re-implement it | Accepted (retrospective) |
| [0003](0003-light-renderer-core-with-optional-predict-extra.md) | Keep the renderer torch-free; model dependencies are an opt-in extra | Accepted (retrospective) |
| [0004](0004-explicit-device-resolution-cuda-mps-cpu.md) | Resolve devices CUDA → MPS → CPU; fail loudly on explicit unavailable devices | Accepted (retrospective) |
| [0005](0005-override-checkpoint-config-for-laptop-use.md) | Rewrite the checkpoint's hard-coded config via dotted-path overrides | Accepted (retrospective) |
| [0006](0006-isolated-runtime-patches-for-mps-and-whisperx.md) | Isolate upstream workarounds as runtime patches in `patches.py` | Accepted (retrospective) |
| [0007](0007-run-wide-shared-colour-limits.md) | Compute colour limits once per run, never per frame | Accepted (retrospective) |
| [0008](0008-persist-predictions-for-free-rerendering.md) | Persist raw predictions and a manifest for free re-rendering | Accepted (retrospective) |
| [0009](0009-doctor-preflight-with-real-gated-repo-probe.md) | A `doctor` preflight that actually tries to fetch gated files | Accepted (retrospective) |
| [0010](0010-pip-overlay-via-dense-cards-and-ffmpeg.md) | PIP overlay from dense per-TR cards composited by ffmpeg | Accepted (retrospective) |
| [0011](0011-spin-globe-with-prebaked-face-id-atlas.md) | Spinning globe from a pre-baked face-ID atlas | Accepted (retrospective) |
| [0012](0012-loopback-only-stdlib-command-deck.md) | Loopback-only, stdlib-HTTP command deck with a single job slot | Accepted (retrospective) |
| [0013](0013-destrieux-region-names-on-plates.md) | Name active regions per TR with the Destrieux surface atlas | Accepted (retrospective) |
| [0014](0014-opt-in-model-bootstrap-script-and-makefile.md) | Bootstrap script that proves the renderer first; model opt-in | Accepted (retrospective) |
| [0015](0015-mit-wrapper-with-explicit-noncommercial-notice.md) | MIT wrapper with explicit upstream non-commercial notice | Accepted (retrospective) |
| [0016](0016-typed-config-dataclasses-and-single-cli-with-six-verbs.md) | Slotted dataclass configs and one six-verb CLI | Accepted (retrospective) |

Related: the sibling repo `sw30labs/videocortex-spark` (NVIDIA DGX Spark port) carries its own ADRs; this repo is the Apple Silicon / laptop variant per that repo's README.
