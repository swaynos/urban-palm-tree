# Model Build Summary - 2026-05-01

> **Historical report.** The observations and paths below are as reported on 2026-05-01, not a current verification that the artifacts are accessible or that they play football. The RTX 4050, Python 3.11 and CUDA observation applies to that reported environment; the repository currently declares Python 3.10. Proxy/teacher weights are candidates for the Step 3 audit, not qualified Squad Battles detectors. The screenshot policy at the end was the policy for that build, not the present training order: the current plan starts synchronized human demonstrations early, protects held-out sessions, and reuses existing labels and public data where measured useful. See [PROJECT.md](PROJECT.md), [SPEC.md](SPEC.md) and [DATA.md](DATA.md).

## Related June 2026 audit — local historical report

An ignored local `progress.txt` in one checkout reports a subsequent 2026-06-11 audit. It lists Rush classes `ball`, `black-team`, `goalie`, `user-controlled-player`, `white-team`, and reports a SAM 3 run on callisto's RTX 3090 (Python 3.12/CUDA 12.8; community checkpoint and dtype patch), comparing 262 project-14 frames and 155 ball instances at confidence >0.5. It reports weak localization/cgF1 and recommends keeping existing labels for those classes. It also reports generated candidate labels and inventory artifacts.

These are **reported historical observations**, not independently verified here; the ignored file may not exist in another checkout and the cited external artifacts have not been checked in this review. The sample, confidence threshold and prompting limit generalization to other routes, classes or the NVIDIA laptop. The report itself lists lower-threshold and visual-exemplar tests as outstanding; do not accept its domain-gap explanation, best-labeler conclusion or all-criteria-passed claim as established. Its account of installation on callisto does not establish whether it wrote to a protected source directory; the historical restriction covers those directories, not necessarily the whole host, so inspect locations before drawing a conclusion. Step 3/4 should inspect and reuse accessible evidence before repeating work. SAM 3 capability on the target laptop, JEV, artifact availability and gameplay suitability remain unverified.

## Completed Work

- Created and used project-local Python environment via pyenv: `urban-palm-tree-311` (Python 3.11.10).
- Verified GPU acceleration on local hardware:
  - GPU: `NVIDIA GeForce RTX 4050 Laptop GPU`
  - CUDA available in PyTorch: `True`
- Downloaded available Kaggle datasets and extracted into `artifacts/datasets/`.
- Prepared YOLO training configs and dataset YAML files.
- Trained first-buildout detection models on local GPU.

## Model Outputs (Local Paths)

- Minimap crop model:
  - `/home/bendy/.pyenv/runs/detect/artifacts/models/minimap_crop`
  - Best weights: `/home/bendy/.pyenv/runs/detect/artifacts/models/minimap_crop/weights/best.pt`

- Pitch keypoints proxy model:
  - `/home/bendy/.pyenv/runs/detect/artifacts/models/pitch_keypoints`
  - Best weights: `/home/bendy/.pyenv/runs/detect/artifacts/models/pitch_keypoints/weights/best.pt`

- FC26 HUD/object proxy model (trained from FC25 object dataset):
  - `/home/bendy/.pyenv/runs/detect/artifacts/models/fc26_hud_objects_proxy`
  - Best weights: `/home/bendy/.pyenv/runs/detect/artifacts/models/fc26_hud_objects_proxy/weights/best.pt`

- Minimap objects proxy model (trained from player/object dataset):
  - `/home/bendy/.pyenv/runs/detect/artifacts/models/minimap_objects_proxy-3`
  - Best weights: `/home/bendy/.pyenv/runs/detect/artifacts/models/minimap_objects_proxy-3/weights/best.pt`

## Dataset/Config Artifacts Used

- Synthetic minimap crop dataset config:
  - `/home/bendy/Git/urban-palm-tree/artifacts/datasets/minimap_crop_synth/data.yaml`

- Field keypoint dataset config:
  - `/home/bendy/Git/urban-palm-tree/artifacts/datasets/football-field-keypoints/field_yolo/data.yaml`

- FC25 object dataset config:
  - `/home/bendy/Git/urban-palm-tree/artifacts/datasets/fc25-objects/data.yaml`

- Player/object dataset config:
  - `/home/bendy/Git/urban-palm-tree/artifacts/datasets/football-players/football-players-detection/data.yaml`

## Notes

- A direct Roboflow dataset pull for FC24 minimap required a valid API key in this environment, so those specific downloads were blocked.
- Model build-out proceeded using available datasets and completed successfully for all planned first-pass proxy/teacher runs.
- Detailed command history and outcomes are tracked in:
  - `/home/bendy/Git/urban-palm-tree/progress.txt`

This is the historical report's original path claim; the ignored `progress.txt` observed in this checkout instead describes the June audit, so the referenced May command history has not been established here.

## Screenshot Policy (historical, superseded)

- `./screenshots/` is raw gameplay data and should be treated as an inference/evaluation target early on.
- Early-stage training should prioritize labeled public datasets (Kaggle/Roboflow) to establish stronger base models.
- The correct sequence is:
  - train on labeled public datasets,
  - validate on held-out public data,
  - run inference on `./screenshots/` samples to measure transfer quality.
- Direct early training on raw `./screenshots/` is considered a strategy mistake and should be avoided until baseline transfer performance is acceptable.
