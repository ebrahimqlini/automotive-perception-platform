# MVP Roadmap and Acceptance Gates

**Status:** M0 completed as a read-only repository audit. M1 has not started; implementation, model training, detector inference, and performance evaluation have not started. This plan does not authorize M1, package installation, data acquisition, or training. Proceed one milestone at a time; present evidence and wait for the user's confirmation before advancing. Dataset acquisition and training require explicit approval at the relevant gate.

## M0 — Bounded read-only repository audit (completed)

**Prerequisite:** Explicit user authorization; completed.\
**Tasks:** Review repository files and source-code structure, documentation consistency and links, Git branch/status/remotes/history, and the published-versus-untracked file set. Record only repository and Git facts needed for the audit.\
**Forbidden:** Any file mutation; executing local scripts, project code, tests, benchmarks, or notebooks; computational checks or experiments; package/environment inspection; hardware or installed-package inventory; package installation; dataset/weight download; cloud notebook execution; model inference/training; or Git staging/commit/push. Do not collect local CPU, RAM, GPU/VRAM, disk-capacity, or installed-package information.\
**Acceptance:** Read-only repository/Git report with existing changes and documentation gaps identified; no local computational/environment inspection and no modifications. User reviews before M1. M1 separately performs framework compatibility experiments in an approved Kaggle or Google Colab runtime.

## M1 — Kaggle environment and framework compatibility spike

**Prerequisite:** M0 review and separate approval for M1.\
**Tasks:** Inspect actual Kaggle image/runtime and quota/session conditions. Compare candidate CenterPoint implementations/configs. In an isolated environment, test selected candidate install/build, framework imports, compiled CUDA ops, and basic forward/inference with synthetic point-cloud/model input only. Do not require nuScenes data; do not train.\
**Checks:** Record exact OS/Python/PyTorch/CUDA/compiler/driver/GPU/VRAM/RAM/disk and package revisions; repeat clean setup; capture op smoke result, synthetic input/output shapes, latency and peak VRAM. Checkpoint/model provenance if weights are used.\
**Acceptance:** Compatibility evidence or a blocker/alternative comparison is reviewed. Installation alone is not a pass. A passing backend is only the provisional integration candidate for M5/M6B, not the final training selection; M6C decides resource feasibility. If all candidates fail, stop for design review; M2 adapter work may proceed only if explicitly authorized and remains framework-independent.

## M2 — nuScenes mini inspection and canonical dataset adapter

**Prerequisite:** M1 review for any framework-specific preparation. Mini data must already be available or separately approved; no milestone silently authorizes a download.\
**Tasks:** Inspect mini scene/sample/sample_data links, all six camera records needed for QA, `LIDAR_TOP`, calibration, ego poses, timestamps, image dimensions, annotations, files and split identity. Implement the smallest adapter yielding canonical records; never read radar data. Keep SDK traversal in the adapter and framework conversion outside it.\
**Tests:** Synthetic schema and validation cases; selected sample determinism; required LiDAR and camera metadata/file relationships; nullable/missing/stale status behavior; exact category mapping and provenance; no SDK class escapes the public adapter.\
**Acceptance:** Selected mini samples have correct linked data, sample and per-sensor times, calibration/pose provenance, class labels and explicit missing-file results. Mini remains pipeline/geometry data, not training/performance data.

## M3 — Geometry, transforms, and time alignment

**Prerequisite:** M2 adapter accepted.\
**Tasks:** Implement the canonical transform math in `module_contracts.md`: column vectors, `T_destination_from_source`, rigid-transform composition/inversion, quaternion convention, calibrated sensor-to-ego and ego-to-global. Fix detector/overlay reference time to the actual keyframe LiDAR `sample_data` timestamp and retain the parent `sample_token` plus timestamp delta. For multi-sweep configs, transform each sweep at its own time into the reference LiDAR frame; do not concatenate raw coordinates. nuScenes GT ego poses are allowed only for offline transformation/ego-motion compensation and must be labelled GT.\
**Tests:** Identity/inverse/composition, known numeric transform, quaternion normalization/composition, synthetic point projection, devkit comparison, timestamp delta and no-cross-scene tests, no-extrapolation/pose-gap behavior.\
**Acceptance:** Documented transform equations and numeric tolerances pass; frame/time/calibration provenance is complete; unknown pose/calibration blocks transform instead of falling back. Ego-motion compensation does not imply moving-object deskew.

## M4 — LiDAR-to-camera projection and calibration QA

**Prerequisite:** M3 geometry accepted.\
**Tasks:** Project selected mini LiDAR keyframes into associated camera images at their actual acquisition times. Apply camera intrinsics and recorded image transform history; preserve source image dimensions and transform metadata. Produce saved QA overlays/manifest only, not a dashboard.\
**Tests:** Synthetic pixel-boundary/resize/crop projection; invalid depth/behind-camera filtering; selected overlays across scenes and camera channels; missing camera behavior; compare against nuScenes devkit projection utilities.\
**Acceptance:** Human-reviewed overlays are geometrically plausible and reproducible; manifest identifies camera/LiDAR timestamps/offset, sample token, calibration, ego pose and image resize/crop. State static-scene ego-motion compensation limitation; no dynamic-object compensation claim.

## M5 — LiDAR detector integration, real mini inference, and result-format smoke

**Prerequisite:** M2–M4 accepted and backend choice reviewed.\
**Tasks:** Add an isolated adapter for the provisional M1 backend. Any backend converter consumes canonical adapter records and is checked for parity. Run real mini LiDAR sample inference with a license-compatible checkpoint/model. Random/untrained weights may be used only to exercise tensor plumbing and must be labelled as non-semantic; they do not demonstrate detection. Convert outputs to canonical `Detection3D`; serialize to official nuScenes format. M5 does not finalize the training backend; M6C may retain the provisional candidate or require a documented replacement and rerun of M5 boundary checks.\
**Checks:** Box/frame/class/dimension/orientation/velocity conversion; output score semantics and IDs; correct global transform at keyframe pose; `(l,w,h)` to `(w,l,h)`; legal attribute handling; required result fields; all `mini_val` sample tokens covered. Exercise real inference on selected mini samples; if feasible, run the full mini-val inference/evaluator path as a pipeline smoke. Any metrics from mini are labelled non-performance.\
**Acceptance:** Real mini samples traverse adapter → backend → canonical output → serializer with full provenance. Result JSON passes devkit schema/load and full key-coverage checks. If devkit mini-val evaluation is supported, its run time can inform later evaluator-overhead estimates; its metrics are not model-quality claims. No training on mini and no partial result file described as a complete split evaluation.

## M6 — Staged resource feasibility gate

### M6A — Estimates and synthetic/runtime operations (no data acquisition)

Calculate expected raw/extracted/converted/cache/prediction/log/checkpoint storage from official archive layout and selected sweep/config. Measure synthetic runtime/operator and checkpoint save/load operations. Inspect actual Kaggle storage, persistent output, session cap, GPU availability and quota. Record unknowns; this stage cannot prove representative training feasibility.

### M6B — Limited official train-only subset (separate approval required)

Before any acquisition, ask for explicit approval of an identified, limited subset from the official **train** split. Do not use mini or validation for training. Verify that it can be obtained by an officially permitted selective method without silently downloading the full trainval archive. If not, stop and request a separate decision; do not infer permission to download the full dataset. With approval, measure data-loader/preprocessing time, several representative epoch/step timings and variance, peak GPU VRAM and host RAM, checkpoint bytes and save/load duration, and interruption/fresh-session resume correctness. Estimate full-validation evaluator overhead using M5 mini-val end-to-end timing where available, scaling explicitly by sample/box counts and stating uncertainty; if only schema parsing was timed, report evaluator time as unknown rather than extrapolating. A tiny smoke run is not evidence for a full schedule.

### M6C — Feasibility decision

Estimate full trainval total time (all epochs, data prep, validation, checkpointing, restarts/transfers), storage high-water mark, session count, quota use and failure/recovery risk. Include assumptions, confidence/uncertainty, and a numeric safety margin agreed with the user from measured evidence.\
**Acceptance:** A documented go/no-go report. A “go” requires measured representative loader/training/resume data and a schedule that fits actual limits with the agreed margin. User separately approves full trainval acquisition and separately approves full training. A no-go returns alternatives for review; it does not silently change model or claim.

## M7 — Full trainval training and official validation

**Prerequisite:** M6C go decision plus two explicit user approvals: full trainval acquisition and training.\
**Tasks:** Prepare official train/val infos; train only on train; evaluate only on official val using nuScenes devkit/protocol. Save exact code/framework/config/data split/checkpoint/license/hardware/seed and complete predictions. Inspect per-class/errors and failure cases. Resume across Kaggle sessions.\
**Checks:** Split/token integrity, training/validation isolation, checkpoint resume, serializer constraints/full token coverage, official mAP/NDS and supported TP errors.\
**Acceptance:** Reproducible official val results and limitations; no test-set claim. If the actual environment falls short, stop and seek approval for a revised plan.

## M8 — Extensibility contract test and MVP closeout

**Prerequisite:** M5 output contract exists; M7 report is available or project explicitly records a resource no-go.\
**Tasks:** Use a test-only mock consumer shaped like a future Tracking input. Consume a frozen M5 standardized output fixture through the public contract, without detector/framework imports or code changes in the detector. Supplement with synthetic edge cases. Do not create a production Tracking module.\
**Checks:** Contract version, detection ID uniqueness/scope, sample/scene/time/frame, units/dimensions/orientation, optional velocity status, score semantics, sensor/model/calibration provenance, and compatibility on unknown optional fields. Add an import-boundary check proving the consumer uses no backend symbols. Fixture records dataset/split/sample, artifact/checkpoint/config, code/framework version, and source provenance. If redistribution is not allowed, generate and consume the fixture within the approved Kaggle or Google Colab execution environment from the M5 output; do not commit non-redistributable fixture or source dataset content.\
**Acceptance:** Consumer reads actual standardized detector output unchanged; schema checks pass; no backend import or detector modification; compatibility behavior is demonstrated. This verifies an interface boundary only, not tracking quality.

## Future phases (contracts are designed; implementations remain deferred)

Use the I/O, frame, timing, provenance and missing-data contracts in `architecture/module_contracts.md`. Execute only after separate design/implementation approval:

F1 Sensor synchronization and ego-motion compensation → F2 Camera detection → F3 Camera-LiDAR fusion → F4 Radar processing → F5 Radar fusion → F6 Multi-object tracking/association → F7 Object state estimation → F8 Motion prediction → F9 Ego localization/visual odometry → F10 Unified World Model → F11 Integrated visualization/evaluation.

These phases depend on canonical versioned contracts, not framework types. nuScenes GT ego poses remain offline transform/evaluation references; they are not localization output. Any IMU-based localization needs a separately approved data source because IMU is not part of the standard nuScenes rig.
