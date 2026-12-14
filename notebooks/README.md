# Notebook research guide

These notebooks are experimental or historical assets, not an implemented Greenlight recording or SAM 3 labeling system. The present roadmap is in [PROJECT.md](../PROJECT.md), its iterations in [SPEC.md](../SPEC.md), and the data rules in [DATA.md](../DATA.md). Consult [AGENTS.md](../AGENTS.md) before significant data/model decisions. No notebook is an instruction to begin implementation or run paid/live experiments without authorization.

## Top-level notebooks

| Notebook | Status and relevance |
|---|---|
| [01_dataset_inventory.ipynb](01_dataset_inventory.ipynb) | Historical scaffold that writes a static five-dataset name/task list; it does not inspect sources or map labels. |
| [02_collate_tactical_dataset.ipynb](02_collate_tactical_dataset.ipynb) | Historical minimap crop/collation prototype. It generates random placeholder possession, zone and ball values; these are not training labels. It does **not** implement the planned SAM 3 pipeline. |
| [03_train_tactical_vision.ipynb](03_train_tactical_vision.ipynb) | Deferred TacticalVisionNet training prototype; its validation simulation reuses the training dataloader and is not independent evaluation. The old internal numbering has been corrected. |
| [04_eval_tactical_vision.ipynb](04_eval_tactical_vision.ipynb) | Deferred per-class metrics helper and visualization scaffold; it does not load a model or dataset, perform inference, or implement the visualization. |
| [05_realtime_inference_gating.ipynb](05_realtime_inference_gating.ipynb) | Deferred gating experiment, not the independent mode supervisor or safe arbiter. |
| [06_derived_tactical_features.ipynb](06_derived_tactical_features.ipynb) | Deferred derived tactical-state experiment; camera/pitch calibration remains unverified. |

The old notebook designs are not prerequisites for the first gameplay experiment. Inspect executable code and data dependencies before reusing any result. Existing storage restrictions are in [SPEC.md](../SPEC.md); no new storage decision is made here. Several notebooks write relative `artifacts/` paths (including 01, 02 and legacy teacher notebooks); those executable cells are historical and must be adapted to the applicable artifact policy before execution. Do not treat them as compliant run instructions as written.

## Legacy notebooks

Everything in `old/` is historical/experimental, not current deployment guidance. Each notebook's own instructions apply to its original environment and can be stale. Model outputs and accuracy must be independently verified before reuse.

| Notebook(s) | Potential research use |
|---|---|
| `02_train_minimap_crop_teacher`, `03_train_minimap_objects_teacher` | Minimap teacher configuration scaffolds; training remains to be connected. |
| `04_train_pitch_keypoints_teacher`, `05_train_fc26_hud_objects_teacher` | Pitch/HUD research-topic scaffolds that set or print configuration, not implemented training or field calibration. |
| `06_infer_screenshots`, `07_validate_predictions`, `08_build_combined_recordset` | Research-topic scaffolds that set or print configuration, not implemented inference, quality checking or collation. |
| `caption-images-with-chatgpt`, `colab`, `create-data-entry-workbook-from-images` | Prior captioning, hosted service and review tooling; check credentials, costs and data use before reuse. |
| `crop-screenshots`, `screenshot-to-jpg` | Prior preprocessing utilities; preserve originals and invert transforms. The latter's claimed 80% storage saving is unmeasured, its paths are relative to the notebook working directory (not necessarily the repo root), and its outputs require policy-compliant redirection. |
| `rush-detection-model-infer-to-label-studio`, `rush-detection-model-inference-analysis`, `rush-detection-model`, `rush-detection-service`, `rush-model-training-colab` | Rush detector training, evaluation, labeling and serving history; verify classes and domain transfer. |
| `squad-battles-selection-detection-model` | Historical UI detection research; current menu routes require observed state and verified actions. |

References to `old/` names above omit `.ipynb`. See each notebook for its original assumptions; outputs are historical evidence, not current qualification.
