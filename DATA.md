# Data, annotation and learning strategy

This is the planned data strategy; the new synchronized-demonstration and gameplay-policy pipeline has not been verified. Earlier proxy training and a later audit were reported, with limitations described in [MODEL_BUILD_SUMMARY_2026-05-01.md](MODEL_BUILD_SUMMARY_2026-05-01.md). [PROJECT.md](PROJECT.md) describes the architecture; [SPEC.md](SPEC.md) specifies the steps and checks. Historic public dataset rankings below remain an inventory, not the present training order.

## Record demonstrations first

Record the Greenlight stream the human actually watches together with independently timestamped full controller states and edges, including both analog sticks, triggers, simultaneous buttons, holds and releases. Preserve source video, frame dimensions/IDs/times, session/match IDs, capture/display and input clock metadata, game settings, software/mapping versions, mode intervals, interruptions, dropped frames and whether commands came from a human or a model. Use replayable video and structured events; don't retain only minimap crops. Reconstruct every input state and flag gaps.

Measure clock offset, drift, display correspondence and uncertainty. Align each decision to observations already available and the human controller state at that time. Correct verified clock offsets only; preserve reaction intervals. Mask ambiguous pairs rather than shifting inputs to improve fit. Recording on the NVIDIA laptop and simulated replay on the Mac are planned, not verified.

Gather distinct human-played sessions with loose-ball recovery, carries, passes, player switching, defensive play, possession loss, shots, half-time and mistakes. Keep collecting throughout the project. Track per-skill coverage: total footage duration alone does not establish adequate rare-action examples.

## Source audit and splits

Audit existing Rush/FC-Project labels and checkpoints before relabeling; record class mappings, formats, model provenance, source domain, availability, duplicates and quality. [SPEC.md](SPEC.md) retains the source list, read-only conditions and existing artifact policy. Do not move, delete or write source data. Public datasets below are supplemental candidates whose licenses, quality, provenance and transfer to EA FC must be checked. The [2026 model report](MODEL_BUILD_SUMMARY_2026-05-01.md) records proxy runs and a locally reported June SAM 3 audit on different hardware, not qualified gameplay; inspect available prior evidence before repeating the audit.

Split by match and recording session **before** producing frame windows, detector predictions, normalization or training examples. Keep exact/near duplicates together and uncertain provenance quarantined. Freeze an independently audited final holdout, including class-negative frames; use development samples for iteration. Never reuse acceptance examples for training without declaring a new protocol.

## Object and relationship schema

Start with player, referee, ball, goal and identifying caret. Represent team, goalkeeper, controlled-player role, proposed track and caret-to-player association separately. Unknown, occluded, missing localization, no proposal and verified absence are distinct. Do not infer control from team or distance, or possession solely from proximity. Define independently observable possession and pass outcomes. Detect unexpected objects, disagreements, missing proposals and broken tracks for review.

## Automated annotation

Compare existing labels and detectors, SAM 3 segmentation, a heavy vision model identifying numbered segment overlays on the original full-frame keyframes, JEV on intermediate frames, temporal propagation and per-class specialists. JEV identity/capabilities, SAM 3 access, cost, hardware fit and latency are unverified. Adopt each route only after a bounded measured experiment and approved paid budget; no automatic costly retries. SAM 3 is not a prerequisite if another route is sufficient.

Review raw frames independently for missed proposals, temporal discontinuities and surprising objects; inspect both disagreements and a sparse independent sample of apparent successes. Model self-review is not ground truth. Maintain small independently human-audited benchmarks without a large new manual tagging campaign. Track class-negative cases, denominators, confidence, provenance, review time and per-class recall/false alarms. If a class is incompletely labeled, don't export its unlabeled instances as ordinary YOLO negatives.

Reverse every crop, resize and padding transform before exporting full-frame boxes; normalize against original dimensions, clip bounds and test conversion round trips. Retain model/prompt versions, original dimensions, source frame, transforms, uncertainty and review status. Freeze release criteria before qualification and withhold failed classes rather than silently tuning on the holdout. Adding a class requires a documented schema, labeling route, audit and export procedure.

## Learning and corrective data

Train the first policy on rolling observations produced by deployment-quality detectors, using out-of-fold predictions when needed, with confidence, age and missingness. Compare compact temporal policies to neutral, previous-state and player-relative geometry baselines, measuring action edges, release timing and closed-loop football outcomes as well as aggregate loss.

Behavioral cloning can drift into states absent from successful human footage. Capture targeted human recovery demonstrations after overshoot, player switches, failed passes, lost possession, wrong attacking direction or other observed errors; record the model proposal, outcome and human correction. Do not label the model's own action as correct by default. Keep corrective examples out of the sealed evaluation sessions.

The direct visual policy reuses original synchronized footage and causal frame histories. Object labels and fallible teacher outputs may supervise training but are not required gameplay inputs at deployment. Minimap and pitch calibration are optional where measured task value warrants them, not dependencies of early tests. Consult the project NotebookLM before significant model/data decisions as described in [AGENTS.md](AGENTS.md); if the tool is unavailable, report the limitation and defer affected decisions while continuing independent work. Do not fabricate advice.

## Historical public dataset inventory

<details>
<summary>Earlier tactical-vision ranking and training order (superseded; dataset links retained)</summary>

The historical ranking and mandatory minimap-first language below describe an earlier proposal only. Use the strategy above and SPEC's current sequence.

# Public Dataset Summary for the EA FC26 Tactical Vision Project (historical)

## Dataset Priority

| Priority | Dataset                                     | Type                             | Primary Use                                                                 |
| -------: | ------------------------------------------- | -------------------------------- | --------------------------------------------------------------------------- |
|        1 | **FC24 Minimap Dataset**                    | Minimap object detection         | Detect tactical minimap objects: ball, active player, allies, enemies       |
|        2 | **FIFA Minimap Dataset**                    | Minimap localization / detection | Pull the minimap from the full screenshot                                   |
|        3 | **Soccer Field Keypoints Detection**        | Pitch keypoint detection         | Detect soccer pitch landmarks for field geometry and homography             |
|        4 | **Football Field Keypoints Dataset**        | Pitch keypoint detection         | Additional pitch-landmark data and camera-angle diversity                   |
|        5 | **FC26 Roboflow Dataset**                   | FC26 object detection            | FC26-specific screenshots, HUD/object detection, field markings, indicators |
|        6 | **FIFA 25 / FC25 Object Detection Dataset** | FC25 object detection            | Additional game-domain screenshots and object labels                        |
|        7 | **QuantigoAI Soccer Dataset**               | Soccer segmentation              | Auxiliary scene understanding and segmentation support                      |
|        8 | **Football Players Detection Dataset**      | Player detection                 | Auxiliary player/occlusion detection                                        |
|        9 | **Football Players Dataset**                | Player/object detection          | Auxiliary player, referee, or ball detection support                        |

---

## 1. FC24 Minimap Dataset

**Link:** [https://universe.roboflow.com/meekee-zikcm/fc24](https://universe.roboflow.com/meekee-zikcm/fc24)

**Purpose:** primary dataset for extracting tactical state from the minimap.

**Known classes:**

* `Ball`
* `Active`
* `Ally`
* `BallAndActive`
* `Enemy`

**Best use:**

* detect ball position on minimap
* detect active player
* detect teammates
* detect opponents
* convert minimap detections into normalized pitch coordinates

**Why it matters:**
The minimap gives a clean top-down proxy for the game state, which is likely more useful for tactical decision-making than relying only on the main gameplay camera.

---

## 2. FIFA Minimap Dataset

**Link:** [https://universe.roboflow.com/fifa/fifa-minimap/images/173edS5gTYWGj0Rh5jwx](https://universe.roboflow.com/fifa/fifa-minimap/images/173edS5gTYWGj0Rh5jwx)

**Purpose:** locate or crop the minimap from a full screenshot.

**Best use:**

* train a minimap bounding-box detector
* identify the minimap region in full screenshots
* feed the cropped minimap into the FC24 minimap object detector

**Pipeline role:**

```text
full screenshot
  → minimap crop detector
  → cropped minimap
  → minimap object detector
  → tactical map state
```

---

## 3. Soccer Field Keypoints Detection

**Link:** [https://universe.roboflow.com/soccer-pitch-u7hw9/soccer-field-keypoints-detection?utm_source=chatgpt.com](https://universe.roboflow.com/soccer-pitch-u7hw9/soccer-field-keypoints-detection?utm_source=chatgpt.com)

**Purpose:** high-quality pitch keypoint detection.

**Best use:**

* detect field landmarks
* estimate field geometry
* support homography estimation
* connect main-view pixels to canonical pitch coordinates

**Why it matters:**
This is one of the most directly relevant datasets for detecting “important pieces of the soccer pitch,” such as corners, intersections, and other pitch landmarks.

---

## 4. Football Field Keypoints Dataset

**Link:** [https://www.kaggle.com/datasets/hamzaboulahia/football-field-keypoints-dataset?utm_source=chatgpt.com](https://www.kaggle.com/datasets/hamzaboulahia/football-field-keypoints-dataset?utm_source=chatgpt.com)

**Purpose:** additional field-keypoint data.

**Best use:**

* supplement the Roboflow soccer field keypoint dataset
* increase camera-angle diversity
* validate whether the pitch keypoint model generalizes
* compare or merge field landmark schemas

**Pipeline role:**
Use this as the secondary pitch-keypoint source after the Roboflow Soccer Field Keypoints Detection dataset.

---

## 5. FC26 Roboflow Dataset

**Link:** [https://universe.roboflow.com/xmlq-3ydiv/fc26](https://universe.roboflow.com/xmlq-3ydiv/fc26)

**Purpose:** FC26-specific object detection and domain alignment.

**Known classes discussed:**

* `goal`
* `black`
* `indicator`
* `namebar`
* `scoreclock`
* `white`

**Best use:**

* adapt models to FC26 visuals
* detect HUD elements
* detect score clock
* detect player indicators
* detect namebars
* detect goals
* potentially use `white` markings for field-line support

**Why it matters:**
This is the closest provided dataset to the actual target environment, EA FC26 screenshots.

---

## 6. FIFA 25 / FC25 Object Detection Dataset

**Link:** [https://www.kaggle.com/datasets/sonielyy/fifa-25-fc25-object-detection-dataset](https://www.kaggle.com/datasets/sonielyy/fifa-25-fc25-object-detection-dataset)

**Purpose:** additional game-domain object detection data.

**Best use:**

* supplement FC26 screenshot data
* improve robustness across recent EA FC visual styles
* train or pretrain object detectors for game screenshots

**Pipeline role:**
Use as secondary game-domain data behind the FC26 Roboflow dataset.

---

## 7. QuantigoAI Soccer Dataset

**Link:** [https://www.kaggle.com/datasets/quantigoai/soccer-dataset](https://www.kaggle.com/datasets/quantigoai/soccer-dataset)

**Purpose:** soccer scene segmentation support.

**Best use:**

* auxiliary segmentation pretraining
* scene understanding
* separating pitch, players, and field markings
* supporting white-line or pitch-region detection

**Caution:**
This is real soccer imagery, not EA FC26 gameplay, so it should support the project but not define the main training target.

---

## 8. Football Players Detection Dataset

**Link:** [https://www.kaggle.com/datasets/hamzaboulahia/football-players-detection-dataset](https://www.kaggle.com/datasets/hamzaboulahia/football-players-detection-dataset)

**Purpose:** player detection support.

**Best use:**

* detect players
* understand player occlusion over field lines
* pretrain auxiliary player detectors
* support main-view object detection

**Caution:**
This helps with dynamic objects, but it is not a pitch-landmark dataset and should not replace field keypoint data.

---

## 9. Football Players Dataset

**Link:** [https://www.kaggle.com/datasets/joopedrogrippa/football-players/data](https://www.kaggle.com/datasets/joopedrogrippa/football-players/data)

**Purpose:** additional football player/object detection support.

**Best use:**

* auxiliary player detection
* possible referee or ball detection support depending on labels
* pretraining or validation for main-view object detection

**Caution:**
Like the other player dataset, this is auxiliary. It should not drive the core pitch geometry or tactical minimap pipeline.

---

## Recommended Use by Task

| Task                                  | Use These Provided Datasets                                        |
| ------------------------------------- | ------------------------------------------------------------------ |
| **Minimap crop detection**            | FIFA Minimap Dataset                                               |
| **Minimap tactical object detection** | FC24 Minimap Dataset                                               |
| **Pitch keypoint detection**          | Soccer Field Keypoints Detection, Football Field Keypoints Dataset |
| **FC26 domain adaptation**            | FC26 Roboflow Dataset                                              |
| **Game-domain object detection**      | FC26 Roboflow Dataset, FIFA 25 / FC25 Object Detection Dataset     |
| **HUD / score clock / indicators**    | FC26 Roboflow Dataset                                              |
| **Player and occlusion detection**    | Football Players Detection Dataset, Football Players Dataset       |
| **Segmentation support**              | QuantigoAI Soccer Dataset                                          |

---

## Practical Training Order

1. **Train minimap crop detector**

   * Dataset: FIFA Minimap Dataset

2. **Train minimap object detector**

   * Dataset: FC24 Minimap Dataset

3. **Train pitch keypoint detector**

   * Datasets:

     * Soccer Field Keypoints Detection
     * Football Field Keypoints Dataset

4. **Train FC26 HUD/object detector**

   * Dataset: FC26 Roboflow Dataset

5. **Supplement with FC25 screenshots**

   * Dataset: FIFA 25 / FC25 Object Detection Dataset

6. **Add auxiliary player/occlusion support**

   * Datasets:

     * Football Players Detection Dataset
     * Football Players Dataset

7. **Add segmentation support only if useful**

   * Dataset: QuantigoAI Soccer Dataset

---

## Final Dataset Ranking

1. **FC24 Minimap Dataset**
2. **FIFA Minimap Dataset**
3. **Soccer Field Keypoints Detection**
4. **Football Field Keypoints Dataset**
5. **FC26 Roboflow Dataset**
6. **FIFA 25 / FC25 Object Detection Dataset**
7. **QuantigoAI Soccer Dataset**
8. **Football Players Detection Dataset**
9. **Football Players Dataset**

</details>
