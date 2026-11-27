# ADR-0002: Versioned Domain Contracts, Time, and Coordinate Frames

**Status:** Proposed for review
**Date:** 2026-11-27

## Context

Future camera/radar/fusion/tracking/prediction modules must exchange values without framework or nuScenes SDK dependencies. Implicit axes, time, units, IDs, or missing-value defaults can silently corrupt geometry and associations.

## Decision

`docs/architecture/module_contracts.md` is the single canonical schema and interface specification. Public serialized records carry schema name/version; breaking changes increment the major version. IDs are scoped and linked by producer/sample/scene/run. Timestamps use Unix UTC microseconds, frames are mandatory/time-indexed, vectors are right-handed homogeneous column vectors, transforms are `T_destination_from_source`, and normalized `[w,x,y,z]` quaternions map local/object axes into the declared frame. Units, dimensions, image pixel frames, score semantics, uncertainty, missing data, and provenance are explicit there.

nuScenes sensor-to-ego and ego-to-global transforms are composed from calibrated sensor and ego-pose records using column-vector composition. Sensor times are preserved; keyframe association is token-based, never assumed simultaneous. Pose interpolation is not used when exact records exist; future interpolation requires same-scene bracketing, configured gap, linear translation + quaternion SLERP, and no extrapolation. Ground-truth ego poses can drive offline transformation/compensation, not a localization estimator.

Implement only records used by the MVP now. All future contracts are design-only until their milestone. Camera, radar, fusion, track, state, trajectory, ego estimate, and World Model outputs are specified in the canonical contract.

## Alternatives considered

- Implicit sample-token synchronization: rejected.
- Bare arrays with undocumented frames, or zero to mean unknown: rejected.
- Framework-owned domain types: rejected.
- Implement all future records/modules immediately: rejected.

## Consequences

Adapters normalize external formats at boundaries. Tests must exercise matrix composition, quaternion semantics, timestamp correspondence and missing-value behavior. Contract details should be amended in one canonical file, then ADR/architecture summaries updated as needed.
