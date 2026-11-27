# Domain Contracts and Future Module Interfaces

**Status:** Proposed canonical contract specification. M0 is complete as a read-only repository audit; M1 has not started. Implementation, model training, detector inference, and performance evaluation have not started. This is the single source of truth for shared data semantics. Contracts for future modules are design-only until their approved phase; implement only MVP-required records and interfaces.

## 1. Schema evolution and shared conventions

### Versioning and identifiers

- Every serialized public payload has `schema_name` and `schema_version` (`MAJOR.MINOR`). Major changes break compatibility; minor adds optional/backward-compatible fields. The consumer rejects unsupported major versions and ignores unknown optional fields.
- Every record has an `id` scoped by producer and source sample unless explicitly global. `detection_id` is unique within `(producer_id, sample_token)` and reproducible for the same ordered model output/config; it is not an object identity across time.
- `track_id` is unique within `(tracker_id, scene_token, tracker_run_id)`. It is never reused within a scene/run; it may reset between scenes/runs. `source_detection_ids` link back to the producer/sample-scoped IDs.
- Preserve nuScenes `scene_token`, `sample_token`, `sample_data_token`, calibrated-sensor token, ego-pose token where present. External datasets use their own source IDs in the same provenance envelope; do not counterfeit nuScenes tokens.

### Time

- Absolute timestamps are signed integer microseconds since Unix epoch UTC, matching nuScenes metadata. Durations/offsets are signed integer microseconds.
- Every measurement/output has `timestamp_us` and `time_reference` (`sensor_acquisition`, `sample_keyframe`, `state_update`, or `prediction_origin`). Never infer a timestamp from a neighboring record.
- For future online integrations, capture and arrival times are distinct: `received_timestamp_us` is optional, but required for latency/stale-arrival analysis. Offline nuScenes data normally has capture timestamps only; never fabricate arrival time.
- A sensor observation has its acquisition timestamp and `delta_to_reference_us = acquisition_timestamp_us - reference_timestamp_us`.
- `sample_data` is sensor-specific; a shared sample token is association, not proof of simultaneous exposure. Association policy is exact nuScenes sample/channel links for keyframes. Do not silently select a nearest adjacent sample.
- Pose interpolation is **not** used for nuScenes keyframe transforms when an exact ego-pose record is available. For future arbitrary times, interpolation is permitted only between valid same-scene brackets: linear translation plus quaternion SLERP, with max-gap configured and recorded. No extrapolation. If the gap exceeds the bound or a bracket is missing, mark pose unavailable and reject compensation; do not fabricate.
- Future synchronization is configured per run using the `SynchronizationPolicy` contract in §2 below. A policy must explicitly choose the reference-time rule, per-sensor tolerance/maximum age, pose interpolation gap, and each missing/delayed/stale/invalid-input action. A threshold must never be omitted and silently defaulted. The no-cross-scene and no-extrapolation rules are fixed invariants; numeric tolerances are evidence-gated and have no assumed defaults.

### Coordinate frames and rigid transforms

- Use right-handed 3D frames, homogeneous **column vectors**, and active transforms. `T_A_from_B` maps coordinates represented in frame B into frame A: `p_A = T_A_from_B @ p_B`; composition is left-to-right by destination/source cancellation: `T_A_from_C = T_A_from_B @ T_B_from_C`.
- Frame axes: `EGO` and `LIDAR_TOP`: +x forward, +y left, +z up. Camera optical `CAM_*_OPTICAL`: +x image-right, +y image-down, +z forward. `GLOBAL` uses the nuScenes map/global frame; its origin/axes are those defined by the source scene/log and are not assumed to be a universal geographic ENU frame. Ego/global frames are time-indexed (`EGO@t`, `GLOBAL` with scene/log identity).
- A rigid transform record contains `from_frame:string`, `to_frame:string`, `timestamp_us:signed UTC microseconds` or an explicit timeless-calibration marker, `matrix:number[4,4]`, calibration/pose source token references, and provenance. Bottom row is `[0,0,0,1]`; rotation is orthonormal, determinant +1. A time-varying frame ID includes scene/log and time identity.
- Quaternion fields are normalized `[w,x,y,z]`, right-handed active rotation mapping local/object axes into the declared parent frame. Transform quaternion composition uses Hamilton product and the same `q_A_from_B ⊗ q_B_from_C` order as matrix composition. Quaternions `q` and `-q` represent the same rotation; comparisons use rotation distance, not component equality. Reject zero/nonfinite quaternions.
- nuScenes calibrated-sensor translation/rotation encode sensor-to-ego (`T_EGO_from_SENSOR`); ego-pose encodes ego-to-global (`T_GLOBAL_from_EGO`). Never reverse these implicitly. Validate by round trips and against devkit utilities.
- A 3D box is center in meters, dimensions `(length,width,height)` in meters, and object-local-to-record-frame quaternion. Adapters normalize framework convention into this order.
- For LiDAR at `tL` and camera at `tC`, compose `T_GLOBAL_from_LIDAR(tL) = T_GLOBAL_from_EGO(tL) @ T_EGO_from_LIDAR`. Then `T_CAMopt_from_GLOBAL(tC) = inverse(T_GLOBAL_from_EGO(tC) @ T_EGO_from_CAMopt)`, and `p_CAMopt = T_CAMopt_from_GLOBAL(tC) @ T_GLOBAL_from_LIDAR(tL) @ p_LIDAR`. Project with `u_h = K @ p_CAMopt[:3]`, `u=u_h[0]/u_h[2]`, `v=u_h[1]/u_h[2]`; require positive optical z and then apply the recorded image resize/crop transform.
- For a sweep at `ts` transformed into reference LiDAR at `tr`: `p_LIDAR(tr) = inverse(T_GLOBAL_from_EGO(tr) @ T_EGO_from_LIDAR) @ T_GLOBAL_from_EGO(ts) @ T_EGO_from_LIDAR @ p_LIDAR(ts)`. This compensates ego motion only; moving-object points can remain displaced/smeared. Do not claim per-point deskew without point-time data and a separate algorithm.
- **Velocity has three distinct meanings; producers MUST declare which one they emit.** Let `R_G_E(t)` and `t_G_E(t)` be the rotation and translation of `T_GLOBAL_from_EGO(t)`, and use right-handed active rotations as defined above. `v_obj_G` is physical object velocity relative to GLOBAL, in global axes (m/s). `v_obj_E_physical = R_G_E(t)^T @ v_obj_G` is that same physical vector represented in ego axes; conversion is `v_obj_G = R_G_E(t) @ v_obj_E_physical` (no translation term). `v_rel_E = R_G_E(t)^T @ (v_obj_G - v_ego_G)` is physical velocity relative to ego, expressed in ego axes; conversion is `v_obj_G = R_G_E(t) @ v_rel_E + v_ego_G`.
- A different quantity is `p_obj_E(t) = R_G_E(t)^T @ (p_obj_G(t) - t_G_E(t))`, the object-position coordinates in the rotating ego frame. Its coordinate derivative is `d(p_obj_E)/dt = R_G_E^T @ (v_obj_G - v_ego_G) - omega_E × p_obj_E`, where `omega_E` is ego angular velocity in ego axes (rad/s). Thus `v_obj_G = v_ego_G + R_G_E @ (d(p_obj_E)/dt + omega_E × p_obj_E)`. This correction requires ego translational velocity in GLOBAL (m/s) and ego angular velocity in EGO axes (rad/s), both at the detection timestamp, plus object position in EGO at that timestamp. If this alternative conversion is approved for offline nuScenes use, its ego-motion source must be an explicitly identified same-scene sequence of ground-truth ego poses bracketing the timestamp; translational velocity is derived from pose translation in GLOBAL, and angular velocity from the relative pose rotations and represented in EGO axes. The selected bracketing/window method and maximum gap must be validated/configured before use; no pose extrapolation is allowed. Online use would require a separately identified timestamped ego-motion estimate. The MVP does not execute this alternative conversion and must reject outputs that require it until those inputs and method are approved. Do not treat this coordinate derivative as physical relative velocity.
- **MVP detector contract:** canonical `Detection3D.velocity_mps_xyz` means physical/world-relative object velocity represented in the record's `EGO@LIDAR_TOP_keyframe_timestamp` axes, m/s, at the box timestamp. All 3 canonical components must be finite and available for official serialization. A backend that natively predicts a 2D physical velocity in its declared LiDAR x-y plane may be normalized only when its documented target semantics explicitly define that planar vector: `v_obj_E_physical = R_E_L(t_L) @ [vx_L, vy_L, 0]^T`, where the zero is part of the source plane-constrained vector representation, not a missing or estimated z measurement. Then convert by `v_obj_G = R_G_E(t_L) @ v_obj_E_physical`. Preserve the source semantics, plane, transform chain, backend/version and timestamp in provenance. This route is invalid if the backend's 2D output does not assert the source-plane constraint. Use the exact ego pose attached to the selected LiDAR keyframe sample_data and the same `timestamp_us`, `time_reference`, scene and pose token as the box. No neighboring pose interpolation is used when the exact keyframe pose exists. For any other output semantic, apply only its explicitly stated equation above with the required measurements; the MVP does not currently define an ego-velocity estimator. If required values are absent, stale, nonfinite, or semantically unknown, mark velocity unavailable and fail official-result serialization for that detection; never substitute zero or silently reinterpret the model output.
- The serializer emits the first two components `(v_obj_G.x, v_obj_G.y)` in GLOBAL axes, m/s, in the official order `[vx, vy]`. It does not rotate a planar vector through an arbitrary 3D pose unless the transformation is mathematically defined. A backend that cannot provide physical velocity in the specified frame/semantics is not eligible for this official-evaluation path unless a separately validated estimator or the required ego-motion inputs are approved and documented. The selected backend's actual target and output semantics remain a compatibility gate, not an assumption.

### Image coordinates

- Image boxes use a separate `*_IMAGE_PIXELS` coordinate space, not `CAM_*_OPTICAL`. Use continuous `(x_min,y_min,x_max,y_max)` with top-left origin, right/down positive, and half-open bounds `[0,W) × [0,H)`; clip or mark invalid boxes explicitly.
- Include original `image_width_px`, `image_height_px`, camera channel, calibration token/intrinsics, and `image_transform` history (resize scale, crop offset, padding, flip). To project into a transformed image, apply the same recorded image transform to projected pixels. Camera optical 3D points are projected through intrinsics before image transforms.

### Confidence, uncertainty, missing values and provenance

- Detection `score` is finite `[0,1]` ranking confidence from that detector; it is **not assumed calibrated**. Include `score_semantics` (`uncalibrated_score` or `calibrated_probability`) and calibration method/version if calibrated. Do not compare or average scores across sensors as probabilities without a fusion calibration policy.
- Fused-object confidence is separate (`fusion_score`, semantics and fusion-model/version). Preserve source detector scores independently. Fusion must not overwrite sensor-level scores.
- When present, position covariance is 3x3 in declared frame axes (m²); velocity covariance is 3x3 (m²/s²). State covariance ordering is specified below. Covariances must be finite, symmetric within tolerance and positive semidefinite within numeric tolerance; absence is `null`, not a zero matrix. A class-probability vector, when present, follows the official class order below and sums to 1 within tolerance.
- Missing optional numeric values are `null`/`None`, never zero. Each optional value has a status only when relevant: `available`, `not_provided`, `not_observable`, `invalid`, `stale`, `not_estimated`. No `NaN`/infinity in serialized records.
- Sensor availability enum: `available`, `missing`, `delayed`, `stale`, `invalid`, `not_requested`. `file_path` is nullable; every non-available sensor includes a reason/status and does not carry invented samples. Missing required LiDAR blocks that sample's MVP detector call; missing optional camera blocks overlay only; future fusion can degrade only under its configured policy.
- Each output has producer ID/version, input record IDs/timestamps, source sensor/modality list, calibration and pose tokens, ordered transform chain, dataset/split, and whether values are measured, GT, estimated, fused, or predicted. Include run/config/checkpoint hashes in experiment provenance, not in every low-level geometric record if redundant.

## 2. Canonical records

### `SampleRecord`, `SensorObservation`, `CalibrationRecord`, and `LidarFrame`

`SampleRecord`: schema version, source dataset/split, scene/sample tokens, sample timestamp, and references to channel observations/annotation set. `SensorObservation`: `sample_data_token`, channel/modality, nullable file path, acquisition timestamp, optional received timestamp, delta to sample reference, frame ID, calibrated-sensor token, ego-pose token, image dimensions if applicable, and availability status/reason. A sample bundle can retain camera observations without loading image bytes; the MVP reads camera bytes only for selected overlay QA and reads only `LIDAR_TOP` bytes for detection.

`CalibrationRecord`: schema version, calibrated-sensor token, channel, `T_EGO_from_SENSOR` translation/rotation, optional camera intrinsic matrix `K`, native image width/height and provenance/source. nuScenes provides static calibrated-sensor parameters for the vehicle rig; record their source token rather than adding invented validity ranges. Any resize/crop is an image transform, not a new camera calibration.

`LidarFrame`: schema version, sample/sample_data token, scene, acquisition/reference timestamps, source and target frame IDs, `points[N,D]`, named columns and units, sweep source IDs/times, calibration/ego-pose tokens and compensation status. `x,y,z` are meters; other point fields are preserved with source-defined names/units. Each sweep has its own provenance before transformation to the reference frame.

### `Detection3D` — MVP detector output and future neutral detection

Required: `schema_name`, `schema_version`, `detection_id`, `producer_id`, `producer_version`, `sample_token`, `scene_token`, `timestamp_us`, `time_reference`, `frame_id`, canonical class, `score`, `score_semantics`, `center_m[3]`, `dimensions_lwh_m[3]`, `orientation_wxyz[4]`, `source_modalities[]`, `source_sensors[]`, and provenance reference(s). Optional: `velocity_mps_xyz[3]` with nullable components and per-component status, class/attribute probabilities, position/velocity covariance, and `field_status`.

Within a producer/sample, assign IDs after a deterministic output ordering (score descending, then class and lexicographic geometry as tie-break) so IDs do not depend on framework object identity. Do not claim IDs are stable across model/config versions.

MVP geometry is in `EGO@LIDAR_TOP_keyframe_timestamp`; the record also retains the corresponding `LIDAR_TOP` source timestamp/token and ego-pose token. Velocity uses the same declared frame/time with per-component availability. The output cannot claim physical object identity; only the future tracker assigns `track_id`.

### `CameraDetection2D`

Required: schema version, `detection_id`, producer/version, sample/sample_data token, camera channel, acquisition timestamp, `frame_id` such as `CAM_FRONT_IMAGE_PIXELS`, `image_size_px`, `bbox_xyxy_px`, class, detector score/semantics, and image/calibration/transform provenance. Optional: mask/keypoints and a separately estimated 3D hypothesis. A 2D detection alone has no 3D center, orientation, dimension, or velocity.

### `RadarObservation`

Required: schema version, observation ID, sample/sample_data token, radar channel, acquisition timestamp, radar sensor frame, position in meters, and raw-measurement provenance. Preserve exactly the source velocity/Doppler fields, names, units, signs, and frames available; do not assume a scalar raw Doppler field exists. Canonical normalized radial velocity, when derivable, is `radial_velocity_mps`, positive when range is increasing (target receding from sensor), negative when range is decreasing; conversion records source-field/sign convention and line-of-sight derivation. Include explicit `ego_motion_compensation_status` (`not_applied`, `applied`, `unavailable`) and any sensor-velocity compensation status. A radar return does not provide a full 3D object velocity; optional estimated vector/covariance must identify estimator/provenance. Missing elevation, velocity, or quality fields remain null with status. RCS and RMS quality fields, when retained, include their source-defined units.

### `FusedObject`

Required: schema version, `hypothesis_id` unique within `(fusion_producer_id, sample_token, timestamp_us)`, timestamp/reference, explicit frame, canonical class, fused geometry (position/dimensions/orientation), fusion score/semantics, `source_detection_ids[]`, `source_sensor_observation_ids[]`, modality/sensor set, and fusion provenance. Optional: velocity, covariance, source-specific scores, and unmatched/association diagnostics. Fused fields must distinguish direct measurements from inferred values; if observations disagree or are missing, preserve availability/uncertainty rather than silently selecting a sensor.

`SensorAssociation` records matched or unmatched cross-modal hypotheses: schema/version, association ID, timestamp/reference, member detection/hypothesis IDs, modality/sensor set, status (`matched`, `unmatched`, `rejected_stale`, `rejected_gate`), method/version, cost or score with explicit semantics, time offsets, transform/calibration references, and reason/provenance. A `FusedObject` references the association IDs that produced it. Association cost is not confidence; unmatched detections remain available to downstream consumers.

### `TrackAssociation` and `TrackLifecycleEvent`

`TrackAssociation` carries schema version, timestamp/reference/frame, track ID, source detection or fused-hypothesis ID, association method/version, and association cost/score with explicit semantics (cost is not confidence). One source detection maps to at most one active track per update unless a documented split/merge policy is used. `TrackLifecycleEvent` carries track ID, scene/run scope, event type (`created`, `confirmed`, `coasting`, `reacquired`, `terminated`), timestamp, reason, and tracker provenance.

### `ObjectStateEstimate` and `TrackedObject`

`ObjectStateEstimate` is a time-stamped estimate keyed by track ID with frame, position, nullable-component velocity, orientation, dimensions, and optional covariance. Required status distinguishes `predicted_prior` from `measurement_updated`; include state time, last measurement time, measurement/source IDs, estimator/version, and provenance. When covariance is provided, its state ordering and units are explicit; canonical base ordering is `[x,y,z,vx,vy,vz]` in the declared frame, SI units, and covariance symmetry/positive-semidefinite validation. Orientation uncertainty, if modeled, is separate and documented (not appended ambiguously to a 6x6 covariance).

`TrackedObject` is the assembled persistent-object view: `track_id`, tracker/run/scene scope, class, current `ObjectStateEstimate`, first/last observation times, contributing detection/fused-object IDs, and lifecycle status (`tentative`, `confirmed`, `coasting`, `terminated`). Track policy thresholds are tracker config, not schema. A missing sensor observation does not itself terminate a track. The tracker emits `TrackAssociation` records (detection/hypothesis ID → track ID, timestamp, association method/score) and lifecycle events; the state estimator emits state records; the World Model joins them to form `TrackedObject`. This avoids a tracker/state-estimator circular dependency.

### `PredictedTrajectory`

Required: schema version, track ID and input-state timestamp, prediction origin timestamp, explicit fixed coordinate frame, producer/version, ordered positive future offsets in microseconds, and one position per offset in meters. Optional velocity/covariance per point; multi-modal predictions use separate mode IDs and probabilities summing to 1 within numerical tolerance. For ego-relative output, the frame is fixed at `EGO@prediction_origin`; do not rotate the frame forward with the ego vehicle unless explicitly requested and encoded. A trajectory is a prediction, never a measurement or GT. Evaluation horizons and ADE/FDE/miss-rate protocol belong to the prediction experiment config.

### `EgoPoseEstimate`

Required: estimate ID, producer/version, timestamp, `GLOBAL_from_EGO` pose (or explicitly declared map frame), frame identities, covariance/quality when available, input sensor/observation IDs, and provenance. GT pose is a distinct source/type and may be used by the MVP only for offline coordinate transforms/compensation. A future localization estimator cannot consume GT pose as input; it can compare output to GT offline. nuScenes standard rig does not include IMU; an IMU-based approach requires additional authorized data/hardware and a revised ADR.

### `WorldModelSnapshot`

Required: schema version, snapshot timestamp/reference frame, ego estimate/source status, lists of detections/fused objects/tracks/predictions, sensor-health/age summaries, and provenance references. Every contained item retains its own observation/state/prediction timestamp; World Model snapshot time is not a substitute. The World Model is a domain snapshot/API, not a dashboard storage format.

### `EvaluationReport`

Required: schema version, task/metric protocol and devkit version, dataset/version/split, expected and evaluated sample counts or token checksum, model/config/checkpoint provenance, class map, metrics, hardware/runtime, and limitations. Distinguish a schema/format smoke from computed metrics; any mini metrics generated for plumbing checks are marked non-performance and are not compared as final trainval results.

### Field-level type and nullability rules

The following table is normative where the prose above summarizes a record. Types refer to JSON-compatible serialized values (`string`, `integer`, `number`, `boolean`, `object`, `array<T>`); fixed-size vectors have exactly the stated length. In memory, an implementation may use equivalent typed objects/arrays but serialization must preserve these meanings. “Required” means the key is present; nullable values are explicitly JSON `null` and retain their status where specified. Numeric values must be finite. All `*_token` values are opaque nuScenes token strings; IDs are opaque strings scoped as defined in §1. Frames and units are mandatory whenever a numeric spatial quantity appears.

| Record / field | Type, shape, unit or frame | Requirement and validation |
|---|---|---|
| `SampleRecord.schema_name`, `schema_version` | string, string `MAJOR.MINOR` | Required; supported major version only. |
| `SampleRecord.source_dataset`, `split`, `scene_token`, `sample_token` | string | Required; preserve exact dataset split and tokens. `sample_token` is the sample identity; unique in dataset. |
| `SampleRecord.timestamp_us` | signed integer, UTC microseconds | Required sample timestamp. |
| `SampleRecord.sensor_observations`, `annotation_refs` | array of `SensorObservation`, array of opaque token strings | Required; can be empty only where source sample has no corresponding record/annotations. No SDK object escapes. |
| `SensorObservation.sample_data_token`, `channel`, `modality`, `frame_id` | string | Required identity and declared source frame; token unique for source record. |
| `SensorObservation.sample_token`, `scene_token`, `calibrated_sensor_token`, `ego_pose_token` | string or nullable string for absent source link | Required keys; tokens non-null for MVP LiDAR and linked camera records, nullable only when source truly has no link and status/reason says why. |
| `SensorObservation.acquisition_timestamp_us`, `delta_to_reference_us` | signed integer microseconds | Required; delta is acquisition minus explicit reference timestamp. |
| `SensorObservation.received_timestamp_us` | nullable signed integer UTC microseconds | Optional offline; required for an online observation when measuring arrival latency/staleness. Never fabricated. |
| `SensorObservation.file_path` | nullable string | Required key; null only if no readable file, paired with availability status/reason. |
| `SensorObservation.image_size_px` | nullable integer `[width,height]` | Required key; non-null positive values for camera images. |
| `SensorObservation.availability`, `reason` | enum string, nullable string | Required. Availability is `available`, `missing`, `delayed`, `stale`, `invalid`, or `not_requested`; every non-available value has a reason. A delayed record is not usable until it meets policy or is explicitly accepted by a configured late-data rule. |
| `CalibrationRecord.T_EGO_from_SENSOR.translation_m`, `.rotation_wxyz` | number `[3]` m, number `[4]` unit quaternion | Required; calibrated-sensor token/channel and provenance required. Quaternion maps sensor axes to ego axes. |
| `CalibrationRecord.intrinsic_K`, `native_image_size_px` | nullable number `[3,3]`, nullable positive integer `[width,height]` | Required keys; non-null only for camera calibration. |
| `LidarFrame.points`, `named_columns`, `column_units` | number array `[N,D]`, string array `[D]`, string array `[D]` | Required; `N>=0`, lengths agree; xyz columns are meters. |
| `LidarFrame.sample_token`, `sample_data_token`, `scene_token`, `timestamp_us`, `time_reference`, `source_frame_id`, `target_frame_id` | strings plus signed integer UTC microseconds | Required; explicit source/reference identity; frame IDs include time where the frame moves. |
| `LidarFrame.sweep_sources`, `calibration_tokens`, `ego_pose_tokens`, `compensation_status` | array of source records/tokens, enum string | Required; each contributing sweep retains its own timestamp and provenance. Compensation status states whether ego motion was applied; never implies dynamic-object deskew. |
| `Detection3D.detection_id`, `producer_id`, `producer_version`, `sample_token`, `scene_token` | strings | Required; detection ID unique within `(producer_id,sample_token)`. |
| `Detection3D.timestamp_us`, `time_reference`, `frame_id` | signed integer UTC microseconds, enum string, string | Required. MVP: LiDAR keyframe time and `EGO@LIDAR_TOP_keyframe_timestamp`. |
| `Detection3D.class_name`, `score`, `score_semantics` | canonical class string, finite number `[0,1]`, enum string | Required; score semantics is `uncalibrated_score` or `calibrated_probability`; calibrated form requires method/version. Class is one of the 10 canonical detection names in §4. |
| `Detection3D.center_m`, `dimensions_lwh_m`, `orientation_wxyz` | finite number `[3]` m, positive finite number `[3]` m, finite number `[4]` | Required; frame is `frame_id`; quaternion normalized and object-local-to-record-frame. |
| `Detection3D.velocity_mps_xyz` | nullable components, exactly 3 finite numbers or nulls; m/s in `frame_id` axes | Optional record field; when present, `velocity_semantics` is required and canonical serialized meaning is `physical_world_relative`; per-component status required when null. MVP official-serialization eligible output requires complete available physical velocity as specified in §1. A planar backend vector can be normalized only under the declared source-plane rule in §1, with that conversion recorded in provenance. |
| `Detection3D.position_covariance_m2`, `velocity_covariance_m2_s2` | nullable finite number `[3,3]` | Optional; same declared frame axes; symmetric and positive semidefinite within configured numeric validation tolerance. |
| `Detection3D.source_modalities`, `source_sensors`, `provenance_refs` | non-empty arrays of strings, non-empty arrays of strings, array of provenance IDs/records | Required. Provenance identifies producer/model/config, input IDs/times, sensor/calibration/pose tokens, transform chain, dataset/split, and whether values are measured/GT/estimated/fused/predicted. |
| `CameraDetection2D` IDs and time fields | strings; acquisition timestamp signed integer UTC microseconds | Required sample/sample_data/scene identity, camera channel, producer/version, and uniqueness within producer/sample. |
| `CameraDetection2D.frame_id`, `image_size_px`, `bbox_xyxy_px` | string pixel frame, positive integer `[width,height]`, finite number `[4]` pixels | Required. Box uses continuous top-left coordinates and half-open image bounds; class and finite score `[0,1]` with score semantics/provenance are required. |
| `RadarObservation.observation_id`, `producer_id`, sample/sample_data tokens, `radar_channel`, `timestamp_us`, `frame_id` | scoped string IDs, channel/frame strings, signed integer UTC microseconds | Required; one observation ID per source radar return within `(producer_id,sample_data_token)`. Preserve the source record identity and calibration/pose provenance. |
| `RadarObservation.position_m`, `raw_measurements`, `radial_velocity_mps`, `ego_motion_compensation_status` | finite number `[3]` m in radar sensor frame; source-preserving object; nullable finite number m/s; enum | Position, raw measurement provenance, and compensation status are required. Radial velocity is optional and positive when range increases. Raw Doppler/velocity field names, units, signs, frames and source schema are preserved; normalized radial velocity requires conversion provenance. |
| `RadarObservation.quality_fields`, estimated velocity/covariance | source-preserving mapping with unit metadata; nullable finite number `[3]` m/s and nullable covariance | Optional; missing source fields stay null with status. An estimated vector is explicitly identified as an estimate and never implied by one radial measurement. |
| `FusedObject.hypothesis_id`, `fusion_producer_id`, `sample_token`, `timestamp_us` | strings, signed integer UTC microseconds | Required; ID unique within `(fusion_producer_id,sample_token,timestamp_us)`. |
| `FusedObject.frame_id`, `class_name`, `center_m`, `dimensions_lwh_m`, `orientation_wxyz` | string; canonical class string; finite `[3]` m; positive finite `[3]` m; normalized finite `[4]` | Required geometry in declared frame, at declared timestamp. |
| `FusedObject.fusion_score`, `score_semantics`, `source_detection_ids`, `source_sensor_observation_ids`, `association_ids`, `provenance_refs` | finite `[0,1]` number, string, arrays of scoped IDs | Required; fusion score is not a source detector score; preserve each source score and distinguish measured from inferred fields. Optional velocity/covariance follow `Detection3D` units/frame rules. |
| `SensorAssociation.association_id`, `timestamp_us`, `time_reference`, `member_ids`, `status`, `method`, `method_version` | string, signed integer, enum/string, array of scoped IDs, enum, strings | Required; status is `matched`, `unmatched`, `rejected_stale`, or `rejected_gate`. Cost/score is nullable finite number with explicit semantics; time offsets and calibration/transform provenance are required. |
| `TrackAssociation.track_id`, `source_id`, `timestamp_us`, `frame_id`, `method`, `score_or_cost` | scoped string IDs, signed integer, string, string, nullable finite number | Required fields; scope is `(tracker_id,scene_token,tracker_run_id)`. Score/cost semantics required; one source maps to at most one active track/update absent a declared split/merge policy. |
| `TrackLifecycleEvent.track_id`, `scene_token`, `tracker_run_id`, `event_type`, `timestamp_us`, `reason`, `provenance_ref` | strings, enum, signed integer, nullable string, string | Required; event type is `created`, `confirmed`, `coasting`, `reacquired`, or `terminated`. |
| `ObjectStateEstimate.track_id`, `timestamp_us`, `last_measurement_timestamp_us`, `frame_id`, `position_m`, `velocity_mps_xyz`, `orientation_wxyz`, `dimensions_lwh_m`, `status` | scoped string, signed integers, string, finite vectors in stated SI units, enum | Required; velocity components may be null with per-component status; status is `predicted_prior` or `measurement_updated`. Measurement/source IDs, estimator/version and provenance required. |
| `ObjectStateEstimate.covariance` | nullable finite number `[6,6]` | Optional; state order is `[x,y,z,vx,vy,vz]`; positional block m², velocity block m²/s² and cross terms have corresponding SI products; symmetric/PSD. Orientation uncertainty is a separate field/schema. |
| `TrackedObject.track_id`, scope, `class_name`, `state`, first/last timestamps, source IDs, lifecycle status | scoped string, strings, canonical class, `ObjectStateEstimate`, signed integers, ID arrays, enum | Required; lifecycle is `tentative`, `confirmed`, `coasting`, or `terminated`. A missing sensor alone does not terminate a track. |
| `PredictedTrajectory.track_id`, state/origin timestamps, `frame_id`, producer/version, `future_offsets_us`, `positions_m` | scoped string, signed integers, strings, positive strictly increasing integer array, finite number array `[K,3]` m | Required; exactly one point per positive future offset. Optional per-point velocity/covariance must share the declared frame and SI units. Each multimodal record has required `mode_id:string` unique within `(producer_id,track_id,prediction_origin_timestamp_us)` and `mode_probability:number[0,1]`; probabilities sum to 1 within numeric tolerance. |
| `EgoPoseEstimate.estimate_id`, `producer_id`, `timestamp_us`, `T_GLOBAL_from_EGO`, frame IDs, source type, provenance | strings, signed integer, finite translation/quaternion, strings/enum, provenance refs | Required; transform at timestamp, normalized quaternion, and source type distinguishes `ground_truth` from `estimated`. Covariance/quality may be null with status. Localization estimates must not use GT as estimator input. |
| `WorldModelSnapshot.timestamp_us`, `reference_frame`, `ego_status`, entity arrays, sensor-health/age, provenance | signed integer, string, enum/status, arrays of versioned records, array of health records, refs | Required. Each item retains its own timestamp/frame; snapshot time never overwrites observation/state/prediction time. |
| `EvaluationReport` protocol/dataset/split/counts, provenance, class map, metrics, hardware/runtime, limitations | strings, nonnegative integers/checksum, provenance refs, mapping, finite metric mapping, records, string array | Required; distinguish format smoke from computed metrics and identify the exact protocol/devkit version. |

### `SynchronizationPolicy` (future F1 configuration contract; design only)

| Field | Type / allowed values | Requirement |
|---|---|---|
| `schema_name`, `schema_version`, `policy_id` | strings | Required; versioned and recorded with every associated bundle/compensation output. |
| `reference_time.mode` | enum: `selected_lidar_keyframe`, `sample_keyframe`, `explicit_timestamp` | Required. For MVP geometric QA, the selected LiDAR keyframe timestamp is the reference; this does not implement future multi-sensor synchronization. `explicit_timestamp` requires `timestamp_us`. |
| `reference_time.timestamp_us`, `reference_time.sample_token`, `reference_time.scene_token` | nullable signed UTC microseconds; opaque strings | Required keys; values are populated according to mode. Scene identity is always required. |
| `sensors[channel].required`, `.max_abs_offset_us`, `.max_age_us` | boolean; positive integer microseconds; positive integer microseconds or null for offline-only operation | Required for every configured channel. Thresholds have no defaults and must be set from measured timestamp distributions and task/error requirements before F1. Offset is `observation.timestamp_us - reference.timestamp_us`; absolute offset above the bound is stale. `max_age_us` is arrival age `processing_timestamp_us - received_timestamp_us`; it is evaluable only when both online timestamps exist, otherwise status is unavailable (not stale by invention). |
| `sensors[channel].missing_action` | enum: `reject_bundle`, `continue_without_sensor` | Required; `continue_without_sensor` is legal only for optional channels and records the missing state/reason. A missing required channel always rejects the bundle. |
| `sensors[channel].delayed_action` | enum: `wait_until_deadline`, `drop_and_mark_missing` | Required. `wait_until_deadline` additionally requires a positive configured `wait_deadline_ms`; after deadline the record is marked missing/delayed and not silently inserted into an already emitted bundle. A required channel missing after its deadline rejects the bundle. |
| `sensors[channel].stale_action` | enum: `reject_observation`, `reject_bundle`, `continue_without_sensor` | Required; `continue_without_sensor` only for optional channels. A stale required channel rejects the bundle even if the policy records/rejects its observation first. Status/reason and measured offset/age are retained. |
| `invalid_calibration_action`, `unavailable_pose_action` | enum: `reject_dependent_transform`, `reject_bundle` | Required; no identity-transform or neighboring-scene fallback. |
| `pose_interpolation.enabled`, `.max_gap_us`, `.method`, `.extrapolation` | boolean; positive integer microseconds when enabled; fixed `linear_translation_slerp`; fixed `forbidden` | Required. Interpolation is allowed only for same-scene valid bracketing poses, only if gap is within configured bound. No extrapolation under any policy. |
| `cross_scene_action` | fixed enum `reject` | Required invariant; observations and pose brackets from different scenes cannot be matched. |

For offline data without `received_timestamp_us`, delayed-arrival and age-at-processing cannot be measured; only acquisition-time offset can be evaluated. Record those age/latency measures as unavailable instead of fabricating them. A normalized `TimeAssociatedBundle` carries policy ID/version, reference identity/time, each configured channel's observation ID/token, acquisition timestamp, signed offset, age or null, status (`accepted`, `missing`, `delayed`, `stale`, `invalid`, `not_requested`), and reason. Rejection produces an explicit rejection record rather than a partially synchronized bundle that appears valid. Policy validation rejects contradictory combinations (for example, a required channel configured to continue without its observation) before synchronization begins.

Provenance references are opaque string IDs into a run-level provenance manifest. The manifest record type is `object` with required `provenance_id`, producer/model/version, config and checkpoint hashes where applicable, input record IDs/timestamps, dataset/split, calibration and pose token references, ordered transforms, and value-origin labels (`measured`, `ground_truth`, `estimated`, `fused`, `predicted`). Paths and credentials are not provenance fields.

## 3. Module I/O and dependency contracts

All modules below are part of the long-term modular monolith. The MVP implements only the marked MVP items. Interfaces are data contracts and callable boundaries, not microservices or a generic plugin architecture.

| Module / milestone | Inputs | Outputs | Timing/frame, missing-data, confidence/provenance requirements | Depends on |
|---|---|---|---|---|
| nuScenes adapter / M2 (MVP) | Dataset root, split, scene/sample/channel selector | `SampleRecord`, `SensorObservation`, `LidarFrame`, GT annotations | Exact token links; preserve sensor timestamps/calibration/ego-pose; missing files have status; SDK classes do not escape | nuScenes SDK |
| LiDAR 3D detection / M1 spike, M5 integration, M7 train (MVP) | `LidarFrame` at explicit keyframe reference; detector config | `Detection3D[]` | Output `EGO@LIDAR_TOP_keyframe_timestamp`; score semantics; stable detection IDs, class map, dims/orientation/velocity availability and backend provenance | Adapter, geometry/preprocessor, selected isolated backend |
| Synchronization + ego-motion compensation / F1 | Timestamped camera/LiDAR/radar observations, versioned `SynchronizationPolicy`, pose source | `TimeAssociatedBundle` and/or points transformed to target frame/time | Enforce explicit per-channel tolerance/age and missing/delayed/stale policy; no cross-scene match or extrapolation; record policy, per-sensor delta/status, pose chain and residual assumptions | Adapter, calibration, ego-pose source |
| Camera 2D detection / F2 | Timestamped camera images, intrinsics and image-transform record | `CameraDetection2D[]` | Pixel frame and original/transformed resolution explicit; calibrated score semantics; missing camera yields unavailable view, not fake detections | Adapter, image preprocessor |
| Camera-LiDAR association/fusion / F3 | Camera 2D detections, LiDAR `Detection3D`/points, timestamps, calibrated transforms | `SensorAssociation[]`, `FusedObject[]` | Convert/project with actual sensor times; stale data rejected or explicitly compensated; preserve source IDs/scores, fusion score semantics and uncertainty; unmatched items retained | Synchronization, geometry, camera and LiDAR detectors |
| Radar processing / F4 | Per-radar calibrated raw records and timestamps | `RadarObservation[]` | Preserve raw Doppler convention; normalized radial velocity positive receding; explicit ego-motion compensation, quality/status, frame and provenance; invalid returns marked/dropped with reason | Adapter, calibration, time policy |
| Radar fusion / F5 | `RadarObservation[]` plus camera/LiDAR hypotheses, poses/calibration | `SensorAssociation[]`, updated `FusedObject[]` | Radial speed is not treated as full velocity; association time/frame explicit; source-level confidence/uncertainty preserved | Synchronization, radar processor, existing fusion |
| Multi-object tracking / F6 | Ordered detections/fused hypotheses and previous track IDs/lifecycle/estimates | `TrackAssociation[]`, lifecycle events | Track IDs scoped to tracker/scene/run; emits links, not hidden box rewrites; gap policy explicit; preserve input IDs/scores/provenance | Detection/fusion and timestamp ordering; prior state may inform association |
| Object state estimation / F7 | Track associations, time-ordered measurements, prior `ObjectStateEstimate`, dt | Updated `ObjectStateEstimate[]` keyed by track ID | Distinguish prior vs corrected, state time vs measurement time, covariance order/units/source IDs; missing measurement predicts/coasts only if configured | Tracking associations and detection/fusion measurements |
| Motion prediction / F8 | Ordered `TrackedObject`/`ObjectStateEstimate` histories and optional context | `PredictedTrajectory[]` | Fixed origin frame/time, positive ordered offsets, mode probabilities and uncertainty; missing history produces no prediction/status, not fabricated path | Tracking/state estimation; optional map/world context |
| Ego localization/visual odometry / F9 | Authorized camera/LiDAR observations; optional separately approved IMU source | `EgoPoseEstimate` | Estimate independent of GT; identify sensor set, initialization, scale observability, frame, uncertainty, provenance; GT used only for offline evaluation | Synchronization, calibration, chosen sensors |
| Unified World Model / F10 | Ego estimate, detections, fused objects, tracks, predictions, sensor health | `WorldModelSnapshot` | Per-item timestamps and frames retained; stale/missing sensors represented; schema version stable; no UI or framework objects | Producers above |
| Visualization/evaluation / F11 | Images/points plus standard outputs and GT; metric protocol | Views/artifacts and evaluation reports | Distinguish GT/estimate/prediction; exact splits/coverage/metrics/hardware/provenance; camera pixel transforms tracked | Adapters, World Model/output contracts, official evaluators |

Per-tick tracking/state flow is acyclic: the tracker at time `t` consumes measurements and prior World Model state from `t-1`, emits associations/lifecycle; the state estimator consumes those associations and measurements and emits updated states for `t`; the World Model assembles `TrackedObject` records for `t`. Those records become prior state only on the next tick.

## 4. nuScenes detection result serialization contract

This serializer is a strict adapter from internal `Detection3D` to the official devkit format; no detector backend writes evaluator JSON directly. The official submission is one JSON object with exactly the top-level `meta` and `results` members (no project-specific wrapper):

| JSON path | Type/shape | Requirement |
|---|---|---|
| `meta` | object | Required; contains exactly the five boolean flags below. |
| `meta.use_camera`, `meta.use_lidar`, `meta.use_radar`, `meta.use_map`, `meta.use_external` | boolean | Required. For this MVP: `false`, `true`, `false`, `false`, `false`, respectively. Set `use_external=true` if external data is actually an inference input; do not change it based solely on a label or visualization source. |
| `results` | object mapping sample-token strings to arrays | Required; one key for every sample token in the requested evaluation split, no omitted token. |
| `results[sample_token]` | array of result objects | Required; empty array means no detections for that sample. |
| result `.sample_token` | string | Required per official sample_result schema and must equal containing map key. |
| result `.translation` | finite number `[3]`, meters | Required; `[x,y,z]` in GLOBAL axes. |
| result `.size` | finite positive number `[3]`, meters | Required order `[width,length,height]`; convert canonical internal `[length,width,height]`. |
| result `.rotation` | finite normalized number `[4]` | Required normalized quaternion `[w,x,y,z]`, box orientation in GLOBAL. Compose `q_GLOBAL_from_EGO(tL) ⊗ q_EGO_from_box`; use same keyframe pose/time as box. |
| result `.velocity` | finite number `[2]`, m/s | Required global planar `[vx,vy]`, taken from converted physical velocity as specified in §1. No NaN, infinity, null, or fabricated zero. |
| result `.detection_name` | string | Required; one of the 10 official detection classes listed below. |
| result `.detection_score` | finite number in `[0,1]` | Required. |
| result `.attribute_name` | string | Required; valid class attribute, or empty string when no attribute applies or the source annotation/prediction has no attribute. Never invent an attribute. |

Valid minimal structural example (the token strings stand for real tokens from the evaluation split; a real result must include every split token):

```json
{
  "meta": {
    "use_camera": false,
    "use_lidar": true,
    "use_radar": false,
    "use_map": false,
    "use_external": false
  },
  "results": {
    "sample-token-with-detection": [
      {
        "sample_token": "sample-token-with-detection",
        "translation": [1.0, 2.0, 0.5],
        "size": [1.8, 4.2, 1.6],
        "rotation": [1.0, 0.0, 0.0, 0.0],
        "velocity": [3.0, 0.2],
        "detection_name": "car",
        "detection_score": 0.8,
        "attribute_name": "vehicle.moving"
      }
    ],
    "sample-token-with-no-detections": []
  }
}
```

1. **Sample/time/frame:** Emit every expected sample token from the exact requested split. The detection's parent sample token is repeated inside each result object. MVP boxes are in `EGO@the selected keyframe LIDAR_TOP sample_data timestamp`. Transform geometry and physical velocity to `GLOBAL` using the ego-pose record attached to that exact LiDAR keyframe. Preserve/report `sample.timestamp - lidar_sample_data.timestamp`; do not apply undocumented temporal correction. Sample and sample_data timestamps are close but need not be identical.
2. **Required values:** If a required field is unavailable or invalid (especially velocity), serialization fails validation for the official result; do not write zero, null, NaN, infinity, or a guessed attribute. The selected baseline/backend must supply the required semantics or an explicitly validated estimator must do so.
3. **Validation:** Check exact split token coverage and per-result token match, no more than 500 detections per sample, known classes/valid attributes, exact shapes and ordering, finite values, positive dimensions, normalized quaternion, score bounds, correct GLOBAL transform, velocity semantics, and exact top-level keys/metadata. Run devkit schema/load smoke separately from a claimed metric evaluation.

This field specification follows the [official nuScenes detection result format and protocol](https://github.com/nutonomy/nuscenes-devkit/blob/master/python-sdk/nuscenes/eval/detection/README.md). Keep experiment hashes, calibration/pose provenance, runtime and diagnostics in a sidecar report; do not add custom fields to official JSON.

Canonical class-vector order is `car`, `truck`, `bus`, `trailer`, `construction_vehicle`, `pedestrian`, `motorcycle`, `bicycle`, `traffic_cone`, `barrier`. Apply this raw-category mapping exactly; all unmapped categories return `None` and are excluded, not guessed:

| nuScenes category | Detection class |
|---|---|
| `vehicle.car` | `car` |
| `vehicle.truck` | `truck` |
| `vehicle.bus.bendy`, `vehicle.bus.rigid` | `bus` |
| `vehicle.trailer` | `trailer` |
| `vehicle.construction` | `construction_vehicle` |
| `human.pedestrian.adult`, `.child`, `.construction_worker`, `.police_officer` | `pedestrian` |
| `vehicle.motorcycle` | `motorcycle` |
| `vehicle.bicycle` | `bicycle` |
| `movable_object.trafficcone` | `traffic_cone` |
| `movable_object.barrier` | `barrier` |

Official attribute vocabulary by class: vehicle classes (`car`, `truck`, `bus`, `trailer`, `construction_vehicle`) use `vehicle.moving`, `vehicle.parked`, `vehicle.stopped`; `pedestrian` uses `pedestrian.moving`, `pedestrian.standing`, `pedestrian.sitting_lying_down`; `bicycle` and `motorcycle` use `cycle.with_rider`, `cycle.without_rider`; `barrier` and `traffic_cone` have no attributes and use empty string. For classes with attributes, use a valid predicted attribute or empty string if unavailable—never invent an attribute. Official sources: [nuScenes result format and protocol](https://github.com/nutonomy/nuscenes-devkit/blob/master/python-sdk/nuscenes/eval/detection/README.md), [official category/attribute mapping](https://github.com/nutonomy/nuscenes-devkit/blob/master/python-sdk/nuscenes/eval/detection/utils.py).

## 5. Decisions intentionally left open

These are explicit decision gates, not silent assumptions:

1. Selected framework/model variant and checkpoint: decide after M1 compatibility and M6 resource review. It must produce all official result fields or document a valid estimator for them; otherwise it is not eligible for the official-evaluation baseline.
2. Training schedule and accepted resource safety margin: decide from measured M6 evidence and actual Kaggle session/quota constraints before full trainval approval.
3. Radar filter thresholds and sensor-specific raw Doppler conversion: decide at F4 from nuScenes point-field docs/validation; keep raw values and conversion version.
4. Fusion association gates, confidence calibration and uncertainty model: decide at F3/F5 using a measured baseline; do not average detector scores as probabilities by default.
5. Maximum sensor skew/age, image overlay tolerance and permitted pose-interpolation gap: set from observed timestamps and task needs before M3/M4; no numeric default is assumed.
6. Tracking lifecycle thresholds and prediction horizons: decide in their own approved configs/ADRs before F6/F8.
7. Localization sensor set: nuScenes GT pose is transform/evaluation reference only; camera/LiDAR odometry can be evaluated on available data; IMU requires an explicitly approved additional source.
