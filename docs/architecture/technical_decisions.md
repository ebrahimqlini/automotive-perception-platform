# Technical Decisions and Feasibility Register

**Status:** Proposed design decisions. M0 is complete as a read-only repository audit; M1 has not started. Implementation, model training, detector inference, and performance evaluation have not started. The full field-level contract is maintained only in [`module_contracts.md`](module_contracts.md); decisions below summarize gates and point to their ADRs. No item authorizes implementation or data acquisition.

## Decision index

| ADR | Decision | Current gate |
|---|---|---|
| [ADR-0001](../decisions/ADR-0001-mvp-scope.md) | Keep MVP LiDAR-only; mini is for inspection/QA/integration, trainval for meaningful metrics | M1–M8 sequence in roadmap |
| [ADR-0002](../decisions/ADR-0002-data-contracts-and-time-frames.md) | One versioned domain contract with explicit time, frames, IDs, uncertainty and provenance | MVP implements only required records; future contracts are design-only |
| [ADR-0003](../decisions/ADR-0003-framework-and-training-feasibility-gates.md) | CenterPoint candidate gated by actual Kaggle compatibility and staged resource feasibility | M1 synthetic smoke; M6A/B/C; M5 real sample inference |
| [ADR-0004](../decisions/ADR-0004-extensibility-test.md) | Prove output decoupling using a test-only consumer and an M5 output fixture | M8 |

## Backend feasibility

CenterPoint has nuScenes configs in OpenMMLab/MMDetection3D and OpenPCDet; framework/operator compatibility is version sensitive. Sources: [MMDetection3D CenterPoint](https://github.com/open-mmlab/mmdetection3d/tree/main/configs/centerpoint), [OpenPCDet](https://github.com/open-mmlab/OpenPCDet), [CenterPoint upstream](https://github.com/tianweiy/CenterPoint).

M1 records actual Kaggle OS/image, Python, GPU/VRAM, driver/runtime, PyTorch/CUDA, compiler, RAM, disk, quota and session caps. It tests an isolated candidate environment, custom-op build/import and basic model forward/inference using synthetic input only; no mini data preparation or training. A passing backend is provisional for M5/M6B; M6C makes the final training-backend decision. If no candidate passes, compare documented alternatives and return for design review rather than silently switching.

The backend boundary accepts/returns only canonical contracts. Converter ownership is explicit: the nuScenes adapter alone traverses SDK/tokens; a framework converter consumes adapter outputs. If a backend requires separate SDK parsing, it must be justified and parity-tested against adapter records.

## Cloud-Only Execution Policy

All model training, model experiments, inference workloads, and computationally intensive evaluation must run in the cloud on Kaggle or Google Colab. Local machine training and local GPU execution are outside this project's execution policy. Local use is limited to code editing, Git operations, and project documentation. Dataset preparation, visualization, or other compute-heavy work must also use a cloud runtime when it requires substantial compute.

Training has not started. Kaggle and Google Colab are the planned execution environments; the specific environment and backend remain subject to the compatibility and resource gates described above. No completed training run or measured model performance is claimed here.

## Staged M6 resource gate (no circular dependency)

- **M6A — no dataset acquisition:** calculate raw/extracted/derived/storage needs from official archive structure; run synthetic runtime and checkpoint save/load tests; inspect actual Kaggle limits; produce a candidate end-to-end estimate and identify unknowns. This is not enough to claim training feasibility.
- **M6B — limited official train-only subset:** only after explicit user approval, acquire/use a limited subset sourced exclusively from the official train split (never mini or validation for training) to measure actual data-loader/training, epoch-time distribution, peak VRAM/RAM, checkpoint size/save time, preprocessing, and fresh-session resume. Estimate full-validation evaluator overhead using M5 mini-val end-to-end timing where available; if only schema parsing was timed, leave evaluator runtime unknown rather than extrapolating. First verify that an officially permitted subset can be obtained without silently downloading the full split. If packaging or access requires full trainval, stop and ask for separate approval; do not proceed by assumption.
- **M6C — feasibility decision:** combine M6A/B measurements with the candidate full trainval configuration and current Kaggle quota/session limits. State total epochs, validation/checkpoint overhead, number/duration of sessions, restart/transfer risks, uncertainty and an explicit safety margin. The required margin is an open decision to agree from evidence before the gate passes. Short smoke/epoch benchmarks alone do not prove the full run will fit.

No limited subset, full trainval archive, or training run is authorized automatically by any milestone. Full trainval acquisition and full training each require explicit user approval after M6C review.

## Resource constraints and risks

Execution resources are cloud-provided. Kaggle hardware/quota/session/output limits and Google Colab hardware/usage limits vary; verify the actual limits in the selected live account/session before planning runs. Official Kaggle notebook documentation describes environment and saved-output constraints but does not guarantee accelerator availability: [Kaggle Notebooks](https://www.kaggle.com/docs/notebooks). No local machine hardware specifications are part of this project plan.

| Risk | Gate |
|---|---|
| CUDA/framework mismatch | M1 isolated install, custom-op and synthetic forward smoke on actual Kaggle image |
| Adapter or annotation linkage error | M2 token/file/class/timestamp validation; M5 real-sample path |
| Frame or timing defect | M3 formula/known-point tests against devkit; M4 overlay QA with timestamp manifest |
| Invalid official result JSON | M5 serializer contract, global conversion, size reorder, valid fields and complete mini-val token keys |
| Training data/profile circularity | M6A/B/C; approval before any train subset or full trainval acquisition |
| Session, quota, storage, RAM/VRAM or resume failure | M6 actual measurements and explicit schedule margin; no short-run guarantee |
| Backend leakage | Canonical contract fixture consumed by M8 mock without framework imports |
| Overengineering | No empty future packages or plugin/distributed infrastructure |

## Remaining decisions

See the explicit list in [`module_contracts.md`](module_contracts.md): backend/checkpoint, training schedule and safety margin, radar raw Doppler conversion details, fusion gates/calibration, tracking/prediction configuration, and any non-nuScenes localization sensors. These are intentionally open and must be decided before the milestone that depends on them.
