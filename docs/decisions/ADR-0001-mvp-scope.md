# ADR-0001: LiDAR-First MVP Scope and Milestone Order

**Status:** Proposed for review
**Date:** 2026-11-27

## Context

The intended platform spans a 6-camera, 1-LiDAR, 5-radar nuScenes rig and downstream perception/prediction/localization modules. Implementing all of it together would make correctness hard to establish. nuScenes mini is for inspection, visualization, calibration and pipeline validation, not training or performance claims.

## Decision

The MVP is LiDAR 3D detection. Camera data is used only for geometric projection QA. No radar processing, camera detector, fusion, tracking, state estimation, prediction, ego localization, World Model or integrated dashboard is implemented. CenterPoint remains a candidate pending actual Kaggle compatibility and resource gates.

Milestone order is M0 read-only repository/Git audit (completed) → M1 Kaggle synthetic compatibility spike → M2 mini adapter/metadata → M3 transforms/time → M4 camera projection QA → M5 real mini inference and result-format smoke → M6A estimates/synthetic checkpoint ops → separately approved M6B limited official train-only subset → M6C feasibility decision → separately approved full trainval acquisition/training M7 → M8 contract consumer fixture/closeout.

## Alternatives considered

- Implement all rig modalities and downstream modules in MVP: rejected due to scope and validation risk.
- Make M1 depend on nuScenes preparation: rejected because framework feasibility and adapter correctness are separate questions.
- Train on mini or use it for performance claims: rejected; mini is limited to integration/geometry/pipeline validation.
- Assume the official dataset allows partial download: rejected; M6B must verify acquisition method and stop for user decision if it requires full archives.

## Consequences

The MVP is an offline dataset-based detection research/engineering pipeline, not a production vehicle system. Long-term module contracts are defined in `docs/architecture/module_contracts.md` without implementing future modules. No milestone authorizes dataset acquisition or training automatically.
