# SPEC.md — Gameplay delivery specification

**Status:** proposed development plan; no Greenlight adapter, trained gameplay policy, live performance or qualification is asserted. Documentation alignment comes first. After separate implementation authorization, start at **1.1**. Read [PROJECT.md](PROJECT.md) for rationale and [DATA.md](DATA.md) for data details. The previous audit-only specification is retained as historical material below; it is not the current sequence.

## Invariants and evidence

- Preserve the async `asyncio.gather` capture/infer/control orchestration and the existing shutdown key-press workaround unless replaced by an independently verified safer mechanism. The workaround does not establish downstream neutral. Keep simulated Mac replay isolated from live controller construction, `src/start.py` and all physical output.
- Respect existing `/Volumes/X9 Pro/Dev/FC26` dataset-artifact policy, source read-only restrictions and ignore list recorded in the historical specification below. That policy places dataset working artifacts, including audit reports, externally while allowing small repository summaries/manifests; it does not precisely define the boundary between those categories. Preserved historical documentation is not a new generated dataset artifact. Do not infer a new storage policy or resolve pending storage decisions in this milestone; if a future output's category matters, resolve the ambiguity before writing it. Preserve originals; no source moves or deletes.
- Gamepad state includes simultaneous buttons, both analog sticks, triggers, press/release and hold semantics. Proposals identify producer, stream, frame ID and timestamp, epoch, sequence, expiry and bounded duration.
- The sole owners are `GAMEPLAY`, `MENU`, `NEITHER`; neutral is an override. Serialize ownership validation, command issue and revocation through the sole writer **including the controllable downstream Greenlight queue**. Atomically revoke to `NEITHER`, increment epoch and invalidate leases before clearing work and issuing neutral. Bind epoch at inference start. Reject late, duplicate, reordered, wrong-epoch and expired proposals even after ownership returns.
- Source-frame deadline, action lease and stream-stall timeout are distinct. End a hold at the earliest applicable deadline, using an independent timer; repeating a proposal from one frame cannot extend its source deadline. Bound the gameplay queue to latest work and allow at most one outstanding menu action.
- The gameplay mode supervisor runs independently of slow policy inference. Visible players/ball alone cannot establish control: replays, cutscenes, loading, uncertain screens and initially unsupported set pieces hold `NEITHER`. Require fresh evidence before reentry and reset history. Human handback supports research; full-match qualification needs bounded support for required set pieces.
- Latency target: **p95 <100 ms from verified decoded-frame availability to actual gamepad-command issue**, on the NVIDIA laptop. Before benchmarking, freeze workload, duration, decision cadence and eligibility, including how each scheduled decision selects the freshest available source frame. Every scheduled required decision is one denominator sample: time from its source frame's decoded availability to actual issue, or positive infinity if it has no eligible frame or no command is issued by its deadline. Compute the empirical p95 over all these samples, so enough misses make it infinite; a neutral command can be timely but is not football success. Account for every decoded frame separately as used or intentionally superseded, and report frame coverage, decision coverage, misses and command rate. Do not let repeated proposals extend a source deadline. Use monotonic or calibrated clocks, include conversion, transfer, inference, queueing, supervisor, arbiter and real dispatch; measure cold start and sustained behavior separately. Report successful-only latency as supplemental and external stream, network, game and display delays separately. If the decoder boundary is unavailable, report the measurable substitute and leave the target unverified.
- Published Greenlight v2.4.2's desktop uses `xbox-xcloud-player` 0.2.11; its [video component](https://cdn.jsdelivr.net/npm/xbox-xcloud-player@0.2.11/dist/Component/Video.js) assigns `expectedDisplayTime` to `frameDecodedTimeMs`, and its [input channel](https://cdn.jsdelivr.net/npm/xbox-xcloud-player@0.2.11/dist/Channel/Input.js) queues states on a nominal 16 ms interval. These are version-specific source observations, not measurements of the installed system. Inspect actual installed code and timestamp/send boundaries.
- Split by match/session before windows; group duplicates. Seal an independently checked holdout. Use only observations available at decision time, synchronize the human's actual display and input, correct verified clock offsets, preserve reaction intervals and mask ambiguous alignment. Do not shift labels to improve fit. Train policies on deployment-quality predictions, not only perfect labels.
- Freeze thresholds, eligible starts, exclusions, sample counts and scenario mix before qualification; report all attempts, abstentions, aborts, missing observations, denominators, session variation and uncertainty. Numerical values below are **proposals**, not established results or statistical guarantees. Approve any paid annotation budget beforehand.
- [EA's published FC rules](https://help.ea.com/en/articles/ea-sports-fc/fc-rules/) prohibit in-game bots and automation. Automated live qualification requires an authorized environment. Offline replay, simulation and human recording are distinct from proof of live gameplay.

## Step 1 — Foundation

### 1.1 Verify Greenlight integration
**Inputs:** installed Greenlight/player version, Xbox, laptop, human controller and an authorized test setting. Inspect how frames become accessible, when decoded frames are observable, where human input is sampled, how automated analog states and releases reach the network, and whether transmission/response can be observed. Compare decoder, rendered-video and window-capture routes; record version, OS, clock, limitations and frame/command boundaries. Test supervised input and release only when authorized, including simultaneous axes/buttons and partial triggers.

**Output/check:** capability matrix, chosen adapter candidate and measured or explicitly unknown timing and neutral behavior, with visible response evidence. If unsupported, investigate a bounded integration or report a blocker; do not assume an API, label desktop capture decoder output, or proceed to automated live gameplay.

### 1.2 Establish recording format
With verified boundaries, define original video, dimensions, frame/session/match IDs, monotonic times, clock metadata, game settings, human/model provenance and complete independent gamepad state/edges. Record gaps and mode intervals; reconstruct states through holds. Validate ordering and missing records. Failure: repair contract; do not train from silently incomplete data. Handoff to synchronization and both policy generations.

### 1.3 Verify synchronization
Capture the stream actually watched by the human; measure frame-to-display correspondence at start/middle/end, controller sampling, offsets, drift and uncertainty. Reconstruct action state at each observation; preserve reaction time. Failure: narrow timing resolution or mask ambiguous pairs, not artificially shift targets. Handoff verified alignment report.

### 1.4 Establish isolated Mac replay
Use simulated IO with no live construction, output or shutdown bypass; replay real-time, accelerated and frame-stepped. Reconstruct gamepad overlays. Test disconnect, focus loss, stream stall, recorder failure and cancellation during holds. Two replays agree and show zero physical calls; if disconnected neutral cannot be confirmed, report downstream state unknown.

### 1.5 Capture reference gameplay
Record a short validation passage, then several distinct human-played matches containing loose-ball recovery, carry, passing, shooting, defending, switching, mistakes, half-time and results. Preserve all gaps and measure overhead. Verify two Mac replays; inadequate coverage drives targeted new sessions, not invented labels. Continue recording throughout.

## Step 2 — Control framework

### 2.1 Define gamepad contract
From 1.1–1.3 specify calibrated axes, dead zones, triggers, simultaneous controls and explicit releases, plus proposal metadata above. Round-trip human recordings and reject invalid bounds; repair mappings before control. Handoff common interface to both policy generations.

### 2.2 Establish exclusive ownership
Implement the serialized arbiter and independent deadlines above; fake producers and adapter first, then verified adapter. Flood, revoke mid-hold and inject stale/reordered results across renewed epochs and downstream queues. Check no invalid issue and timely neutral; qualify supervisor/arbiter overhead separately from full-pipeline p95. Failure: retain `NEITHER`, fix race or report unknown downstream state.

### 2.3 Build independent mode detection
Using recorded transitions recognize controllable play, supported menus, loading, replays/cutscenes, set pieces and unknown. Check prompt revocation and conservative restoration independently of blocked inference. False gameplay authority or ambiguous control returns `NEITHER`; expand bounded set-piece capabilities before full match testing.

### 2.4 Establish instrumentation
Timestamp all stages and actual transmission; account for clock uncertainty, queues, coverage, misses, GPU and thermals. Benchmark fake producer/adapter overhead separately; reserve full-path claims for Steps 3–7. Verify clock and event traces with deterministic replay; if decoder time is unavailable, report substitute only.

### 2.5 First safe menu transition
Replay and then, when authorized, test half-time, neutral, Resume and fresh second-half ownership. Inject late first-half results even after control returns, mode changes during holds and disconnects. Zero stale dispatches and fresh history are required. Manual starts remain available if menu work fails. Expand screen-observe/action/new-frame/verify routes alongside Steps 3–5.

## Step 3 — Early purposeful gameplay

### 3.1 Evaluate existing perception
Audit Rush classes, existing checkpoints and labels, domain/provenance, then evaluate on held-out Squad Battles clips with a resident model. Inspect the historical reports in [MODEL_BUILD_SUMMARY_2026-05-01.md](MODEL_BUILD_SUMMARY_2026-05-01.md) and accessible artifacts before repeating work; the reported June spike used another machine and is not current laptop qualification. Report player/caret association, ball recall, false positives, crowded scenes and latency. Compare relevant baselines under the same processing; insufficient perception triggers only necessary Step 4 work.

### 3.2 Build minimum observations
Use frame IDs/timestamps, positions, confidences, missingness, controlled-player/caret association and trailing history in normalized image coordinates. Reset on cuts/gaps; camera movement is not pitch velocity. Replay must be causal and deterministic; uncertain association abstains. Handoff typed vectors and bounded proposals.

### 3.3 Establish player-relative geometry
Compare against existing screen-center rule, including both-left/player-left-of-ball case, both sides, diagonals, moving balls and switches. Unit/replay decisions must aim relative to the controlled player, not the screen center. No homography required; replay alone does not prove closed-loop acquisition.

### 3.4 Evaluate JEV
Identify exact JEV model/interface, availability, cost, context and output constraints before testing. Compare typed valid proposals against geometry and human decisions; measure validity, direction, abstention and latency. Separately assess intermediate-frame annotation, failure review and offline reasoning. If unavailable or late, document and continue without runtime dependence.

### 3.5 Demonstrate acquisition
In an authorized supervised setting, predefine eligible visible loose-ball starts independently of detector success, left/right scenarios and possession outcome. Compare geometry and old rule; report overshoot, oscillation, missed observations, aborts and all scheduled starts. A proposed pilot is 20 starts per side, acquisition in 3 seconds and retention 0.5 seconds; targets remain provisional. Benchmark the complete resident path under sustained load, with misses and thermals. Failure routes to perception, control or timing work, not a claimed success.

## Step 4 — Automated annotation and detection

### 4.1 Audit and reuse
Inventory reachable prior labels/checkpoints and their classes, formats, resolution, provenance and duplicates; inaccessible sources get blockers. Preserve originals and read-only sources. Reuse audited labels, quarantine uncertain ones, and evaluate domain transfer before relabeling.

### 4.2 Define schema
Start with player, referee, ball, goal and caret; separate team, goalkeeper, controlled role, track and caret-to-player association. Distinguish unknown, occluded, missing and no proposal from verified absence. Define observable possession and pass outcomes; proximity alone is insufficient. Seal session-separated holdout with class-negative frames and independent checks; ambiguous associations remain unknown.

### 4.3 Compare labeling routes
On a small diverse keyframe/clip sample compare existing detector/labels, SAM 3 proposals, heavy-model identification using full frames plus numbered overlays, JEV intermediate frames, propagation and specialists. Inspect raw frames for omissions. Measure per-class quality, memory, throughput, human time and approved cost; pick feasible routes per class or defer failed classes. NotebookLM consultation precedes significant model/data decisions; if unavailable, record the limitation and defer affected decisions, continuing independent work without inventing advice.

### 4.4 Quality control and export
Review disagreements, missing balls/carets, broken tracks, implausible jumps and unexpected objects; also independently sample apparent successes. Model self-review is not ground truth. Verify temporal propagation before adoption. Reverse crop/resize/padding to original full-frame boxes and test round trips; maintain provenance and uncertainty. Exclude incomplete class labels from standard YOLO negative examples. Repair transforms or quarantine failures.

### 4.5 Train and qualify YOLO
Train only when justified, compare with Rush on the same held-out sessions, preprocessing and common classes. Report per-class AP/recall, ball localization/false positives, association accuracy/coverage, latency and downstream acquisition. Freeze candidate before final evaluation; prefer existing detector if improvement is unsupported. Keep goal/referee explicit released or deferred; retain class-addition procedure.

## Step 5 — First north star: object vectors to trained policy

### 5.1 Training data
Align causal deployed-quality/out-of-fold detector predictions with synchronized human state at decision time; preserve simultaneous controls and edge timing. Prevent match/duplicate/future leakage; report per-skill coverage and provenance. Inadequate examples drive targeted recording, not unverified labels.

### 5.2 Compare temporal policies
Compare flattened-history feedforward and compact recurrent models, optionally a temporal transformer if justified, with matched budgets/seeds. Against neutral, previous-state and geometry baselines report axis/trigger error, button events, false presses, timing, holds/releases and laptop latency. Neutral-heavy average loss is insufficient. Retain simplest suitable model.

### 5.3 Football curriculum
Develop acquisition, retention, carrying to target, teammate passing, attack toward correct goal (including half change), defensive response, player switching, recovery, shooting and connected play. Pilot each in declared stable-camera scenes; image distance is not pitch distance and camera shifts must be bounded. Calibrated pitch/minimap information is optional when evidence warrants. Outcomes, not appearance of intention, determine progress.

### 5.4 Corrective learning
Record model proposal, observed error and human recovery for overshoot, loss of possession, switches, wrong-team passing, wrong-goal movement and stuck holds. Add reviewed causal demonstrations to training, retain independent holdout and compare next candidate. Agent actions are not automatic labels; failure to improve motivates diagnosis, not hidden threshold changes.

### 5.5 Qualify first north star
Freeze scenarios and thresholds before testing, then report all skill opportunities across sessions, connected possession passages, football outcomes, simple-baseline comparisons, safety, sustained timing, misses and uncertainty. Earlier proposed starting gates of 70% acquisition/carry and 65% passing over 100 opportunities each are provisional, not approved; determine justified values before qualification. Require actual YOLO-vector-trained-policy gameplay with p95 target and zero observed invalid dispatches. On failure retain baseline and collect targeted corrections; complete menus are not required.

## Step 6 — Full-match integration

### 6.1 Complete bounded menu routes
Support hub → Squad Battles → selection → match start, half-time Resume, results and return; identify each intermediate screen, selection, one action, newer frame and expected result, with separate interactive/loading timeouts. Retry only on fresh evidence action did not occur. Unexpected screens stop. Validate repeated recorded routes; preserve manual entry for research.

### 6.2 Handle exceptional gameplay states
Recognize and bound kickoffs, required set pieces, replays, celebrations, pauses and applicable extra time/penalties. Specify cues, allowed actions, holds, exit and timeout for each. Unknown remains `NEITHER`; test replay faults before supervised live trials. Missing required support blocks unattended qualification.

### 6.3 Validate integrated behavior
Replay complete matches with delayed inference, dropped frames, misclassification, late proposals, disconnects and transition races. Verify ownership, actual downstream issue, neutral/unknown state and reset. Faults fail closed; repair affected route without dropping failed evidence.

### 6.4 Evaluate complete matches
With an authorized setting and unchanged candidate, preregister settings and trial counts. Measure route completions, interventions, stale/invalid dispatches, deadline misses and missing time alongside acquisitions, retention, passing, forward progression, defensive recovery, shots and connected play. A proposed operational trial is five matches, at least four unattended, plus football-quality and safety criteria; this is not yet approved. Match completion alone fails.

### 6.5 Freeze baseline
Verify consecutive matches without restart; preserve failures, configuration, hashes, versions, controller mappings, data splits, timing traces, install/replay instructions and rollback. Reproduce replay results. If continuity or evidence fails, repair and rerun a declared qualification; do not combine different candidates.

## Step 7 — True north star: frames to gamepad

### 7.1 Visual training data
Use original synchronized recordings and corrective examples to create trailing causal frame histories, match-separated splits, gap/mode boundaries and action provenance. No future frames; reset model state across interruptions. Repair alignment/coverage before training.

### 7.2 Train direct visual policies
Compare compact image encoders and temporal policies via human imitation, with optional training-only object/caret/possession targets or fallible Step 6 teacher. Test resolution/history under matched budgets. Candidate must output the shared gamepad contract without runtime object vectors.

### 7.3 Optimize deployment
Profile actual laptop throughput, power, GPU memory, temperature and full path. Compare exported/quantized outputs to reference under fixed tolerances; investigate ONNX/TensorRT only if measured useful. Verify gaps, resets and releases; if slow, reduce compute, not secretly restore YOLO.

### 7.4 Compare baseline
Run shadow mode first, measuring shared-GPU contention and candidate alone. Compare human actions and fixed Step 6 baseline, then authorized supervised acquisition/carry/pass/defense trials with same scenarios and arbiter. Failures trigger rollback and targeted human recovery demonstrations.

### 7.5 Qualify direct policy
Disable gameplay YOLO/JEV loading, calls and cached features; prove runtime input manifest contains only recent frames and causal state. Under fixed settings compare repeated supported full matches against frozen baseline, including football quality, safety and deadline misses. Freeze non-regression tolerance before evaluation; insufficient evidence retains baseline. True north star requires purposeful live play, complete supported transitions, safety and p95 target without gameplay object dependencies.

## Historical audit specification (superseded)

The earlier spec below is preserved for source inventory, user-specified storage and source restrictions, research protocols and change history. Its first-run mandate, metrics/sample claims, fixed model choices and rotating final holdout are historical proposals, not current acceptance criteria. Use the current iterations above and [DATA.md](DATA.md); development samples may rotate but the final holdout remains sealed.

<details>
<summary>Previous SAM 3 audit and feasibility specification</summary>

# Dataset Bootstrap: Audit, SAM 3 Feasibility, and Auto-Labeling Pipeline (historical)

This specification defines the first executable buildout for EA FC in-match perception: **audit existing data and models**, **run feasibility spikes** (notably SAM 3 vs. existing manual labels), and from those findings produce a **truly meaningful labeled dataset** plus a **repeatable approach for adding new classes** (e.g. referee) in future iterations.

**TacticalVisionNet is explicitly deferred.** The previous spec (dual-branch ResNet multi-task network) is parked until a real labeled dataset exists. Its notebooks (`03–06`) are left untouched.

---

## 0. Operating Constraints (Read First)

### Storage — space is precious
- **All dataset working artifacts** (extracted frames, normalized images, SAM 3 labels, YOLO datasets, model outputs, reports) MUST be written under: **`/Volumes/X9 Pro/Dev/FC26`**.
- Do NOT write dataset artifacts into the repo or the system disk. The repo holds only notebooks, specs, and small reports/manifests.

### Source data — read-only
- **callisto** (`sftp://callisto/media/jpswaynos/HDD1/Shared/Documents/Projects/FC24` and `.../FC26`) and **OneDrive** (`.../FC-Project`) are **audit-only**: read and inventory, never write, move, or delete.
- The user intends to clean these repositories one day. Record observations (duplicates, junk, reorganization candidates) in a **Cleanup Notes** report — but take no destructive action.

### Ignore list
- `'/Users/jpswaynos/Library/CloudStorage/OneDrive-Personal/Dev/Projects/FC-Project/squad-battles detection'` — UI-element detection; noise for the early object-detection approach. Skip entirely.

---

## 1. Data & Artifact Sources to Audit

| # | Source | Location | Expected content | Access |
|---|---|---|---|---|
| 1 | Rush screenshots | `/Users/jpswaynos/Documents/Rush/2025-02-15` | Rush playthrough stills — good for player, ball, goal/goalie | Local |
| 2 | Rush model | `/Users/jpswaynos/Documents/Rush/fc25-rush.mk1.pt` | Trained YOLO; **classes unknown — must enumerate** | Local |
| 3 | FC-Project archive | `/Users/jpswaynos/Library/CloudStorage/OneDrive-Personal/Dev/Projects/FC-Project` | Many screenshots + prior models WITH manual labels | OneDrive (read-only) |
| 4 | FC-Project screenshots | `.../FC-Project/screenshots` | Bulk raw screenshots | OneDrive (read-only) |
| 5 | Rush video | `/Volumes/X9 Pro/PS5/CREATE/Video Clips/EA SPORTS FC 25/EA SPORTS FC 25_20250222040256.mp4` | Realtime Rush playthrough — sequential frames for SAM 3 video tracking | External drive |
| 6 | callisto FC24 | `sftp://callisto/media/jpswaynos/HDD1/Shared/Documents/Projects/FC24` | More screenshots (possibly duplicate sets) | SSH/SFTP (read-only) |
| 7 | callisto FC26 | `sftp://callisto/media/jpswaynos/HDD1/Shared/Documents/Projects/FC26` | More screenshots (possibly duplicate sets) | SSH/SFTP (read-only) |
| — | squad-battles detection | `.../FC-Project/squad-battles detection` | UI elements | **IGNORE** |

The audit run is expected to reach callisto via `ssh callisto` / sftp (assumes non-interactive auth works; if it does not, document as a blocker and continue with reachable sources).

---

## 2. First @autonomous Run — Deliverables

This run is **audit + feasibility + minimal proof-of-concept**. It does NOT build the full production dataset yet. Concrete deliverables, all written under `/Volumes/X9 Pro/Dev/FC26` (with small summary copies referenced from the repo):

1. **Data Inventory Report** (`audit/data_inventory.json` + readable `.md`):
   - Per source: path, reachable (y/n), file counts by type, resolution(s), rough size, sequential-vs-stills, duplicate-set observations.
2. **Model Inventory Report** (`audit/model_inventory.json`):
   - For `fc25-rush.mk1.pt` and any FC-Project models: enumerate **actual class names**, base architecture, input size, and any accompanying `dataset.yaml`/label files.
3. **Existing-Labels Inventory**:
   - Where manual labels exist, in what format (YOLO/COCO/VOC/Label Studio), which classes, approximate instance counts per class.
4. **SAM 3 Feasibility Spike Report** (`audit/sam3_spike.json` + `.md`):
   - SAM 3 installability/runnability finding (deps, weights, GPU/host; SAM 3.1 considered).
   - SAM 3 vs. existing manual labels comparison (see §4) on a sampled set.
   - Per-class verdict: adopt SAM 3 / keep manual / hybrid / needs fine-tuning.
5. **Minimal SAM 3 PoC**: SAM 3 run end-to-end on a small audited frame set producing YOLO-format labels for the reliable classes, saved to `/Volumes/X9 Pro/Dev/FC26/poc/`.
6. **Cleanup Notes** (`audit/cleanup_notes.md`): observations on callisto/OneDrive for future (non-destructive) cleanup.
7. **Proposed Class Schema** (`audit/proposed_schema.md`): the class list to commit to, derived from audit findings (see §3).
8. **Knowledge Gaps memo** (`audit/knowledge_gaps.md`): what we still need to learn after the audit (per Goal: "what knowledge do we still need").

---

## 3. Class Schema — Audit-Driven

The committed class list is **decided after the audit**, not pre-fixed. The audit enumerates which classes existing data/models already cover and where gaps are.

- **Likely core** (from Rush + FC-Project): `ball`, `player`, `user-controlled-player`, `goal`, `goalkeeper`. To be confirmed by what `fc25-rush.mk1.pt` and the manual labels actually contain.
- **Future-add test case:** `referee`. The schema and pipeline MUST be designed so a new class can be added quickly in a later iteration (Goal 2). The `proposed_schema.md` must include an explicit "how to add a new class" procedure validated conceptually against `referee`.
- **Label format:** YOLO normalized boxes (`class_id cx cy w h`).

---

## 4. SAM 3 vs. Existing Labels — Comparison Protocol

When existing manual labels are available for audited frames, SAM 3 is compared against them quantitatively (grounded in the SAM 3 paper's own methodology; data scientist consult 2026-06-11).

### 4.1 Metrics
- **Primary: classification-gated F1 (cgF1)** = `100 × pmF1 × IL_MCC`:
  - **pmF1** (positive micro F1): localization quality via optimal bipartite matching between SAM 3 and manual boxes, averaged over **IoU thresholds 0.50→0.95 (step 0.05)**.
  - **IL_MCC** (image-level Matthews Correlation Coefficient): binary "is the class present in this frame" capability; robust to class imbalance.
- **Nested boxes** (e.g. active-player marker inside a player box): use **Intersection-over-Minimum (IoM)**, threshold 0.5, for NMS instead of IoU.
- SAM 3 predictions gated at **confidence > 0.5** to mimic downstream use.

### 4.2 Interpreting disagreements fairly
- Manual labels are imperfect. A high-confidence SAM 3 detection that the human missed is a **candidate for manual review**, NOT an automatic false positive.
- Isolate all high-confidence disagreements (SAM FP and FN vs. manual) and produce a small visual audit set so the human can judge whether SAM 3 caught a labeling error.

### 4.3 Spike sample size
- Sample enough frames to capture **≥150–200 instances of the rarest class (ball)** for statistical significance. (50–100 frames is noise for the ball.)
- Random sampling across sources/scenes (both teams, pitch zones, crowded/sparse).

### 4.4 Decision thresholds
- Estimate a human baseline (annotator agreement) where possible.
- **Adopt SAM 3 for a class** if its audited cgF1 reaches **~75–80% of the human baseline** for that class.
- Otherwise: keep manual / specialized YOLO for that class, or fine-tune SAM 3 on a small annotated set for that fine-grained concept.

### 4.5 Per-class breakdown (decoupled adoption)
- Evaluate strictly **per class**. Expected pattern: SAM 3 strong on `player`/`goalkeeper`; weaker zero-shot on `ball` (small) and `user-controlled-player` (UI-indicator, fine-grained).
- `user-controlled-player` evaluated via **visual exemplar prompting** (exemplar crop of the active-player indicator), not text.
- Outcome is a **hybrid adoption map**: SAM 3 for classes where cgF1 clears threshold; manual/YOLO/fine-tune for the rest.

---

## 5. Pipeline Design (Post-Audit, Forward-Looking)

The production pipeline is shaped by audit findings; this is the intended design.

1. **SAM 3 PCS** as primary labeler for adopted classes: text prompts for base classes, visual exemplar for `user-controlled-player`.
2. **SAM 3 video tracking** (memory bank, masklet propagation + suppression) on sequential sources (Rush video #5) for temporal consistency and missed-object recovery. No separate ByteTrack needed.
3. **Existing manual labels reused** for classes where they beat SAM 3.
4. **VLM fallback only** (SAM 3 Agent, Set-of-Marks on full uncropped image — never crops) for fine-grained classes SAM 3 can't isolate.
5. **YOLO student distillation** (`yolo11m`, reuse `src/inference/yolo_object_detector.py` + `parse_rush_model_results`) trained on the combined label set.
6. **Extensibility:** adding a class = define prompt/exemplar (or small fine-tune set) + extend schema + re-run labeling for that class. Documented procedure validated against `referee`.

---

## 6. Eval & Quality

- **Eval set:** small, hand-verified, **rotated** each cycle to avoid eval-set overfitting/leakage. Sized to capture ≥150 ball instances for meaningful ball metrics.
- **Metrics:** mAP@0.5 overall + per-class AP/recall; ball recall tracked as a trend (high variance at small N).
- **Provenance:** every training label carries source (`sam3_pcs` / `manual` / `fine_tuned` / `yolo`). No human relabeling at scale; manual labels are reused-as-found, not regenerated.

---

## 7. Verification (First Run)

```bash
# All artifacts land on the external drive
test -d "/Volumes/X9 Pro/Dev/FC26"

# Audit outputs exist
ls "/Volumes/X9 Pro/Dev/FC26/audit/data_inventory.json"
ls "/Volumes/X9 Pro/Dev/FC26/audit/model_inventory.json"
ls "/Volumes/X9 Pro/Dev/FC26/audit/sam3_spike.json"
ls "/Volumes/X9 Pro/Dev/FC26/audit/proposed_schema.md"
ls "/Volumes/X9 Pro/Dev/FC26/audit/knowledge_gaps.md"
ls "/Volumes/X9 Pro/Dev/FC26/audit/cleanup_notes.md"

# fc25-rush model class list was enumerated (non-empty)
test -s "/Volumes/X9 Pro/Dev/FC26/audit/model_inventory.json"

# Minimal SAM 3 PoC produced YOLO labels
ls "/Volumes/X9 Pro/Dev/FC26/poc/"
```

---

## 8. Acceptance Criteria (First Run)

### AC-1: Audit completeness
- Every source in §1 is either inventoried or explicitly recorded as unreachable with reason. The ignore-listed path is skipped.

### AC-2: Model class enumeration
- `fc25-rush.mk1.pt` actual class names are listed. Any FC-Project model's classes and label formats are listed.

### AC-3: SAM 3 feasibility verdict
- A clear installable/runnable finding for SAM 3 (or SAM 3.1) on this hardware.
- Per-class cgF1 comparison against existing manual labels (where labels exist), using §4 metrics, with a per-class adoption verdict.

### AC-4: Minimal PoC
- SAM 3 runs end-to-end on ≥1 audited sequence/frame set and emits YOLO-format labels for at least the reliable base classes, saved under `/Volumes/X9 Pro/Dev/FC26/poc/`.

### AC-5: Decisions enabled
- `proposed_schema.md` commits a class list with rationale.
- `knowledge_gaps.md` states what remains unknown and what the next run should do.
- Extensibility procedure ("add a class like referee") is documented.

### AC-6: Constraints honored
- No writes outside `/Volumes/X9 Pro/Dev/FC26` for dataset artifacts (repo gets only small summaries/manifests).
- No writes/moves/deletes on callisto or OneDrive. Cleanup observations captured as notes only.

---

## 9. Open Dependencies & Risks

| Item | Status | Notes |
|---|---|---|
| SAM 3 / SAM 3.1 install | Unverified | Weights, deps, GPU/host. Resolve in spike. Repo: `facebookresearch/sam3` (inference + finetune + checkpoints). |
| `ssh callisto` non-interactive | Unverified | If auth blocks, document and proceed with reachable sources. |
| External drive mounted | Required | `/Volumes/X9 Pro` must be mounted for both source #5 and all output. |
| `fc25-rush.mk1.pt` classes | Unknown | Core reason for the model audit. |
| Manual label formats vary | Likely | FC-Project may mix YOLO/COCO/Label Studio; inventory must normalize understanding before comparison. |
| Domain gap (SAM 3 real→rendered game) | Medium | Measured by the spike; fine-tune on small annotated set if a class underperforms. |
| `user-controlled-player` via exemplar | Medium-High | Make-or-break for that class; VLM Set-of-Marks fallback or small fine-tune if exemplar fails. |
| Duplicate sets across callisto/OneDrive | Likely | Note for dedup during dataset assembly + future cleanup. |

---

## 10. Change Log
- 2026-06-12 — Storage working directory updated from `/Volumes/X9 Pro/Dev` to `/Volumes/X9 Pro/Dev/FC26`. All existing artifacts moved. This is permanent — all future runs write to `/Volumes/X9 Pro/Dev/FC26`.
- 2026-06-11 — Rewrote spec around audit + SAM 3 feasibility as the first @autonomous run. Added data/model source inventory, `/Volumes/X9 Pro/Dev/FC26` storage constraint, read-only callisto/OneDrive policy, cgF1-based SAM3-vs-manual comparison protocol, audit-driven schema, and class-extensibility goal (referee). Superseded the TacticalVisionNet-first spec (deferred).

</details>
