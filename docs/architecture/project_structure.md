# Proposed Project Structure

**Status:** Proposed for review. This is a target layout, not a request to create all files/directories immediately. Implement only a directory when an approved milestone needs it; do not create speculative empty packages.

```text
automotive-perception-platform/
├── configs/
│   ├── dataset/nuscenes.yaml
│   ├── geometry/lidar_camera.yaml
│   └── detector/<selected-backend>.yaml   # after M1 backend decision
├── docs/
│   ├── architecture/
│   │   └── module_contracts.md             # canonical design-only domain interfaces
│   ├── decisions/                         # ADRs
│   ├── experiments/
│   └── implementation_roadmap.md
├── notebooks/                             # exploration/launch only
├── scripts/                               # small task entry points as needed
├── src/automotive_perception/
│   ├── core/                               # only shared MVP contracts/config/errors
│   ├── data/                               # nuScenes adapter and validation
│   ├── geometry/                           # transforms and camera projection
│   ├── detection/                          # neutral interface, outputs, backend adapter
│   ├── evaluation/                         # nuScenes serialization/evaluation boundary
│   └── visualization/                      # saved calibration QA overlays only
├── tests/
│   ├── unit/                               # synthetic schema/geometry tests
│   ├── integration/                        # optional mini-data checks
│   └── interfaces/                         # mock consumer + frozen M5 output fixture
├── kaggle/                                 # environment/train launch documentation
├── data/                                   # preferred ignored dataset mount; never committed
├── datasets/                               # alternate ignored dataset root
├── nuscenes/                               # alternate ignored nuScenes root
├── artifacts/                              # ignored outputs/checkpoints
├── pyproject.toml
├── .env.example
├── .gitignore
└── README.md
```

## Rules

- No `radar/`, `fusion/`, `tracking/`, `prediction/`, `localization/`, `world_model/`, or dashboard package is created during the MVP. `system_architecture.md` describes the overall architecture; it does not replace detailed contracts.
- `module_contracts.md` is the canonical detailed interface and data-contract specification, including shared record fields, synchronization policy, and semantics. ADRs record architectural decisions and their rationale. Do not duplicate full schemas in other docs.
- `core` contains only contracts needed now plus stable MVP output records. Future types are documented; do not implement them until their phase is approved.
- `data` owns nuScenes tokens/SDK interaction. Its public adapter returns project-owned records.
- `detection` defines the standardized input/output boundary. Framework imports, data conversion, configs and result conversion live in a backend-specific subdirectory selected after M1.
- `geometry` does not depend on the model framework. Frames, transform direction, timestamps and units are explicit.
- `evaluation` is independent from model internals and uses nuScenes official protocol after trainval evaluation is authorized.
- The extensibility test uses a test-only mock consumer and a small, license-compatible frozen M5 output fixture; it must not cause a production Tracking module or unused abstraction to be added. If a fixture cannot be redistributed, generate and consume it within the approved Kaggle or Google Colab execution environment from M5 output. Preserve dataset/split/sample, source, code/framework version, model/checkpoint, and configuration provenance; do not commit non-redistributable fixture or source dataset content.
- All downloaded and extracted datasets must be stored under the ignored repository-root `data/`, `datasets/`, or `nuscenes/` mount. Keep them outside the source package and configure their roots. These three roots and `artifacts/` are ignored by Git; do not store loose dataset files elsewhere inside the repository.
- Notebooks call package functions/scripts and never become the only location of reusable logic.
