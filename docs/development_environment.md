# Development and Execution Environments

**Status:** Planning-stage environment policy. This document distinguishes local repository work from cloud computation. It does not select a final detector backend or authorize a milestone.

## Local responsibilities

Local machine use is limited to code editing, Git operations, and project documentation. Do not run project tests, benchmarks, model experiments, inference, training, or computationally intensive evaluation locally. M0 is a read-only repository/Git/documentation review and does not include local hardware or installed-package inventory; see the [roadmap](implementation_roadmap.md).

## Cloud execution responsibilities

Kaggle and Google Colab are the approved cloud platforms for framework compatibility experiments, model experiments, inference, training, and computationally intensive evaluation. The roadmap plans the M1 compatibility spike on Kaggle, but its actual runtime has not been inspected. No final cloud execution environment or detector backend has been selected; M1 compatibility and M6 resource-feasibility evidence are required first. Full trainval acquisition and full training remain separate approval gates.

## GitHub and repository record

The public repository is [automotive-perception-platform](https://github.com/ebrahimqlini/automotive-perception-platform), connected locally through `origin` (`https://github.com/ebrahimqlini/automotive-perception-platform.git`); the local branch is `main`. GitHub CLI is installed.

At the pre-first-commit audit on 2026-11-27, local `main` and `origin/main` both pointed to `47568f5` (`docs: define cloud-only execution policy`). That published commit contains only `docs/architecture/technical_decisions.md`. The remaining architecture/roadmap documents and project configuration were untracked at that audit. This is a historical repository snapshot, not a claim about later Git state.

## Python and ML framework compatibility

`pyproject.toml` currently declares Python `>=3.10`; `uv.lock` records the project’s development tools (`pytest` and `ruff`). The project does not declare PyTorch, CUDA-specific operators, CenterPoint, OpenPCDet, MMDetection3D/OpenMMLab, or the nuScenes devkit as dependencies. Their compatibility with Kaggle or Colab is unverified and remains subject to M1 and later resource gates. CenterPoint remains a candidate only.

## Previously recorded checks

The earlier environment note recorded that Ruff lint and format checks passed, while pytest discovered no tests (`0 items`, exit code 5). These are historical results only; they were not rerun for this update and do not authorize local computation under the current policy.
