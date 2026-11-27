# Automotive Perception Platform — System Architecture

**Status:** Revised design proposal. M0 is complete as a read-only repository audit; M1 has not started. Implementation, model training, detector inference, and performance evaluation have not started. This document defines component boundaries; detailed schemas and temporal/coordinate conventions have one canonical home in [`module_contracts.md`](module_contracts.md). It does not authorize implementation.

## 1. Scope

### MVP

Build an auditable LiDAR 3D detection pipeline on nuScenes. Use nuScenes mini only to inspect metadata/files, validate the adapter and geometry, create LiDAR-to-camera calibration QA overlays, and validate a real-sample inference/result-serialization path. Do not train on mini or make performance claims from it. Meaningful training and final metrics require trainval train/official validation.

CenterPoint is the first candidate, not an approved dependency. The actual Kaggle Python/PyTorch/CUDA environment, custom operators, basic synthetic forward path, and later training feasibility must pass their gates before adoption. Camera images are used only for geometric QA in the MVP. The MVP does not process radar, run camera detection, fuse sensors, track, estimate object state, predict motion, localize ego, build a World Model, or deliver an integrated dashboard.

### nuScenes sensor rig and data boundary

The standard nuScenes vehicle rig is 6 cameras (`CAM_FRONT`, `CAM_FRONT_LEFT`, `CAM_FRONT_RIGHT`, `CAM_BACK`, `CAM_BACK_LEFT`, `CAM_BACK_RIGHT`), 1 LiDAR (`LIDAR_TOP`), and 5 radars (`RADAR_FRONT`, `RADAR_FRONT_LEFT`, `RADAR_FRONT_RIGHT`, `RADAR_BACK_LEFT`, `RADAR_BACK_RIGHT`). The MVP requests LiDAR and camera QA records only; it does not load radar point files. Do not assume nuScenes supplies IMU data. See the [nuScenes devkit tutorial](https://github.com/nutonomy/nuscenes-devkit/blob/master/python-sdk/tutorials/nuscenes_tutorial.ipynb).

## 2. Modular-monolith flow

```mermaid
flowchart LR
  A[nuScenes files and metadata] --> B[Dataset adapter]
  B --> C[Canonical sample and sensor records]
  C --> D[Time, calibration and geometry validation]
  D --> E[LiDAR-camera projection QA]
  C --> F[Backend-owned data conversion]
  F --> G[LiDAR detector adapter]
  G --> H[Canonical Detection3D outputs]
  H --> I[nuScenes result serializer]
  I --> J[Official devkit evaluator]
  J --> K[Metrics and provenance artifacts]
```

All components run as one Python application/package. There is no message broker, service mesh, distributed runtime, plugin loader, or production tracking/fusion interface registry in the MVP.

## 3. Component ownership and integration boundaries

| Component | Responsibility and current/future boundary | Planned phase |
|---|---|---|
| Dataset adapter | Sole owner of nuScenes SDK/database traversal, tokens, raw paths, sample links, annotations, calibrated sensor records, ego poses and per-sensor times. Returns canonical records. | M2 |
| Backend data converter | Consumes canonical adapter records (not a second SDK traversal), produces the selected framework's info/cache format, and is isolated with that backend. The canonical adapter remains the source of truth. | M5 |
| Calibration/time/geometry | Owns frame IDs, transform composition, sample-to-sensor offsets, projection and any configured stale/missing-data rejection. Uses dataset poses as labelled ground truth for offline geometric transforms. | M3–M4 |
| LiDAR detector adapter | Accepts canonical LiDAR frame/config; contains framework preprocessing, tensors, boxes and CUDA ops; emits canonical `Detection3D` records. No downstream consumer imports the backend. | M1 spike, M5 pipeline, M7 training |
| nuScenes serializer/evaluator | Converts canonical detections to the official result contract, maps outputs to the correct sample tokens, validates complete split coverage, then calls the official devkit evaluator. Does not own model logic. | M5 format smoke, M7 official validation |
| Future synchronizer | Applies the versioned `SynchronizationPolicy` in `module_contracts.md`: reference-time selection, per-channel offset/age bounds, missing/delayed/stale actions, pose interpolation bound and invalid-input handling; emits a status-bearing `TimeAssociatedBundle`. Numeric thresholds remain unset until measured evidence and phase approval. | Future phase F1 |
| Future ego-motion compensation | Re-expresses observations/sweeps at one reference time using an identified pose source; preserves pose and transform provenance. | Future F1; MVP sweep geometry handled in M3 |
| Future camera detector | Produces pixel-space 2D detections per camera frame; must not claim 3D position without a separate estimator. | Future F2 |
| Future Camera-LiDAR fusion | Associates time/frame-aligned camera and LiDAR hypotheses; outputs `FusedObject` while preserving contributing detection IDs and per-sensor provenance. | Future F3 |
| Future radar processor | Parses/filters radar records, normalizes raw velocity/Doppler fields when available and reports compensation/quality state. | Future F4 |
| Future radar fusion | Adds time/frame-aligned radar observations to camera/LiDAR fused hypotheses; retains radial-only constraints, source IDs and uncertainty. | Future F5 |
| Future tracker | Assigns/maintains track IDs over ordered detections or fused objects and emits `TrackAssociation` plus lifecycle events; it may use the prior timestamped state. | Future F6 |
| Future object state estimator | Uses associated observations/history to emit timestamped `ObjectStateEstimate`, separating predicted prior from measurement-corrected posterior and carrying uncertainty. | Future F7 |
| Future motion predictor | Consumes ordered object-state/track history and optional context; outputs timestamped future trajectory modes. | Future F8 |
| Future ego localization / visual odometry | Estimates ego pose from explicitly selected available sensors without nuScenes ground-truth pose as estimator input; compares estimates to GT offline. IMU requires a separately sourced dataset/hardware decision. | Future F9 |
| Future World Model | Maintains a timestamped snapshot of ego state, detections, fused objects, tracks, predictions and sensor health; independent of visualization. | Future F10 |
| Future integrated visualization/evaluation | Views camera, point cloud, detections, fusion, tracks and predictions; reports module and end-to-end metrics with protocol and provenance. | Future F11 |

The stable future-module records, exact I/O fields, synchronization-policy structure, missing-data and uncertainty semantics, and versioning rules are in [`module_contracts.md`](module_contracts.md). They are design contracts only; no future module is implemented or placed as an empty package in the MVP. nuScenes ground-truth ego poses are permitted for offline coordinate transforms/compensation and evaluation; they are not output from, nor inputs to, an implemented localization estimator.

## 4. Dataset/evaluation semantics

nuScenes `sample` records are annotated 2 Hz keyframes; each `sample_data` record has its own acquisition time and calibration/ego-pose links. Keyframe sensor data is close in time to its sample, not guaranteed identical. Annotations and official detection outputs are in global coordinates. The adapter retains both sample and sensor timestamps; the detector output is anchored to the selected `LIDAR_TOP` keyframe record and its `sample_token`.

The serializer transforms `Detection3D` geometry from its declared ego reference frame to GLOBAL using the ego pose attached to that exact keyframe LiDAR `sample_data`, transforms physical velocity by the same frame rotation, then maps canonical `(length,width,height)` to nuScenes `(width,length,height)`. It emits a result entry for every token in the requested eval split, including empty lists. It reports the difference between sample timestamp and LiDAR timestamp as metadata/diagnostic; it does not silently retime boxes. Velocity semantics and the exact official JSON schema are specified in `module_contracts.md` and sourced to the [official nuScenes detection result format](https://github.com/nutonomy/nuscenes-devkit/blob/master/python-sdk/nuscenes/eval/detection/README.md).

## 5. Architecture constraints

- Domain contracts and geometry do not depend on CenterPoint, OpenPCDet, MMDetection3D, or nuScenes SDK runtime classes.
- Only MVP-needed contract types and public backend boundary are implemented initially; future contracts remain documented until their phase.
- Framework converter must consume adapter outputs; direct duplicate nuScenes parsing by the framework converter is disallowed unless a measured framework requirement is documented and covered by a parity test.
- Notebooks orchestrate thin scripts/package APIs; reusable behavior never exists only in notebooks.
- Dataset/checkpoint/artifact paths come from config/environment. Raw data and checkpoints are not committed.
- No framework CUDA import is needed for schema, adapter metadata or geometry unit tests.
