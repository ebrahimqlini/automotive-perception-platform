# Automotive Perception Platform

## Project objective

The long-term objective is a modular automotive perception and sensor-fusion platform with explicit sensor timing, coordinate frames, provenance, and stable interfaces between perception modules.

## Current MVP

The MVP is a LiDAR-based 3D object detection pipeline using nuScenes. nuScenes mini is limited to dataset inspection, adapter and geometry validation, visualization, and integration QA; it is not a training set and will not support model-performance claims. Meaningful training and official evaluation are planned for the full nuScenes trainval release, with training restricted to the official train split and final validation performed on the separate official validation split.

CenterPoint is the leading candidate, not a finalized backend. Compatibility with the actual cloud runtime, required operators, inference path, and resource limits must pass the documented gates before selection. Camera data in the MVP is limited to calibration checks and LiDAR-to-camera projection QA.

## Long-term roadmap

Radar processing, sensor fusion, multi-object tracking, state estimation, motion and trajectory prediction, ego localization and visual odometry, a unified World Model, and integrated visualization/evaluation are future phases. They are architectural goals only; they are not implemented in the MVP.

## Execution policy

Framework compatibility experiments, model experiments, inference, training, and computationally intensive evaluation run on Kaggle or Google Colab. Local machine use is limited to code editing, Git operations, and project documentation. The final cloud runtime and detector backend have not yet been selected.

## Current status

This repository is in the planning and documentation stage. M0 is complete as a read-only repository audit; M1 has not started. Implementation, model training, detector inference, and performance evaluation have not started. Nothing in this README authorizes dataset acquisition or training.

## Project documents

- [System architecture](docs/architecture/system_architecture.md)
- [Canonical module contracts](docs/architecture/module_contracts.md)
- [Proposed project structure](docs/architecture/project_structure.md)
- [Technical decisions and feasibility gates](docs/architecture/technical_decisions.md)
- [Implementation roadmap and acceptance gates](docs/implementation_roadmap.md)
- [Development and execution environments](docs/development_environment.md)
- [ADR-0001: MVP scope and milestone order](docs/decisions/ADR-0001-mvp-scope.md)
- [ADR-0002: Data contracts, time, and coordinate frames](docs/decisions/ADR-0002-data-contracts-and-time-frames.md)
- [ADR-0003: Backend and training-feasibility gates](docs/decisions/ADR-0003-framework-and-training-feasibility-gates.md)
- [ADR-0004: Test-only extensibility consumer](docs/decisions/ADR-0004-extensibility-test.md)
