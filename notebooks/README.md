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

These notebook designs are not prerequisites for the first gameplay experiment. Inspect executable code and data dependencies before reusing any result. Existing storage restrictions are in [SPEC.md](../SPEC.md); no new storage decision is made here. Notebooks 01 and 02 write relative `artifacts/` paths; those executable cells are historical and must be adapted to the applicable artifact policy before execution. Do not treat them as compliant run instructions as written.

The former `notebooks/old/` experiments were removed from the working tree and remain available in Git history. Their results are historical evidence, not current qualification.
