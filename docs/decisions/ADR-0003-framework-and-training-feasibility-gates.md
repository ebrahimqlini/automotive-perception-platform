# ADR-0003: Detector Backend and Staged Training Feasibility

**Status:** Proposed for review
**Date:** 2026-11-27

## Context

CenterPoint is relevant to LiDAR 3D detection on nuScenes, but implementations depend on version-sensitive frameworks and compiled CUDA ops. Kaggle hardware, session caps, quotas and storage vary. Mini is prohibited for model training under this MVP scope.

## Decision

CenterPoint is a candidate, not a commitment. M1 tests actual Kaggle compatibility and synthetic forward/operator feasibility only; it does not require mini. A passing implementation is provisional for M5/M6B. M2–M4 validate data and geometry. M5 is the first real nuScenes mini inference after adapter acceptance; it validates pipeline/result format only and does not claim quality. M6C decides whether the provisional backend is feasible for full training; any replacement reruns M5 boundary checks. The framework-specific adapter/converter is isolated; the converter consumes canonical adapter records rather than independently traversing the nuScenes SDK.

M6 is staged to avoid circular assumptions: M6A performs estimates and synthetic/checkpoint operations without data acquisition; M6B uses a limited official train-only subset only after separate user approval and only if acquired without silently downloading full trainval; M6C compares measured costs to actual Kaggle quota/session constraints, with an explicit agreed safety margin. Full trainval acquisition and full training each require their own explicit approval. A short run does not guarantee a full schedule.

If CenterPoint fails, compare documented OpenPCDet/MMDetection3D CenterPoint alternatives and a PointPillars baseline for reproducible install, CUDA ops, real-sample inference, required official fields, evaluation, license and resource profile before revising model choice.

## Alternatives considered

- Commit before actual environment test: rejected.
- Benchmark training on mini: rejected.
- Assume an official scene-level partial download exists: rejected.
- Infer full training feasibility solely from synthetic or short-run measures: rejected.
- Let a framework converter independently duplicate SDK traversal: rejected absent documented requirement and adapter parity tests.

## Consequences

Backend selection or training may pause for evidence/user decision. A no-go at M6C means revise compute/model/claim plan; it does not trigger automatic data acquisition or fallback.
