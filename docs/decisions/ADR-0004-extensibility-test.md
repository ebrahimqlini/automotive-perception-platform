# ADR-0004: Prove Extensibility with a Test-Only Consumer

**Status:** Proposed for review
**Date:** 2026-11-27

## Context

A synthetic schema check proves that records can be constructed but not that actual detector output is independent of CenterPoint/OpenPCDet/MMDetection3D. Real Tracking remains out of MVP scope.

## Decision

At M8, a test-only mock Tracking-shaped consumer reads a frozen standardized output fixture produced by the M5 pipeline through the public `Detection3D` contract. It verifies schema version, detection ID scope/uniqueness, scene/sample/time/frame/units, geometry, optional velocity status, score semantics, and model/sensor/calibration provenance. It imports no detector/backend symbols and does not change the LiDAR detector. Supplement with synthetic missing/optional-field edge cases. Record dataset/split/sample, source, code/framework version, model/checkpoint, and configuration provenance. If the fixture cannot legally be redistributed, generate and consume it within the approved Kaggle or Google Colab execution environment from M5 output; do not commit non-redistributable fixture or source dataset content.

The mock does not associate observations, assign track IDs, estimate state, or ship as a production Tracking module. The test proves interface compatibility/import separation only, not tracking quality or future fusion correctness.

## Alternatives considered

- Implement real Tracking: rejected as outside MVP.
- Test only synthetic schema instances: insufficient to prove actual detector boundary.
- Add plugin/event infrastructure: unnecessary for this modular monolith.

## Consequences

The test is a required M8 gate. Breaking schema changes require version increments and consumer review. Future real tracking still requires its own design and milestone.
