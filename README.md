# urban-palm-tree

`urban-palm-tree` researches an agent that plays purposeful football in EA FC Squad Battles, handles supported menus and transitions, and returns after a match. The original ambition was autonomous play; a smaller keep-alive experiment was not the goal. We will learn from synchronized recordings of human play and controller input, not undertake another large manual labeling campaign.

## Project Scope

- **First north star (planned):** `YOLO → rolling object vectors → custom trained policy → gamepad`. The interpretable intermediate state makes failures easier to diagnose.
- **True north star (planned):** `recent frames → custom trained temporal visual policy → gamepad`, with no gameplay YOLO or JEV dependency. Independent menu supervision and input arbitration remain.
- **Current implementation:** an asynchronous macOS-oriented capture/inference/control prototype, PlayStation keyboard IO, Rush detection and a rule comparing the first ball detection with screen center, without locating the controlled player. Movement and sprint actions are executed sequentially, not as one simultaneous gamepad state. When no intent is present, the flow can issue random in-match actions or a confirmation fallback. An empty Rush detection list does not call the strategy update that clears intent, so an earlier intent may persist and is checked before menu state. The fast-path test supplies synthetic detections, checks the resulting intent and action count with mocked IO; it does not demonstrate acquisition. A Squad Battles selection action branch exists, but menu inference is commented out in the active pipeline, so recognition reaching that branch is not established. This is not the planned safe Greenlight system and has not demonstrated purposeful football or the latency target.
- **Additional legacy risks:** any nonempty Rush detection can set `IN_MATCH`, even if it is not a ball or evidence of controllable gameplay; if no ball is detected, the random fallback can follow. If inference raises an exception, the inference loop logs it without signaling completion or commanding neutral, while the control loop waits on the completion event after executing actions. Neither path establishes downstream neutral or a clean shutdown.
- **Platform (planned):** Xbox and Greenlight on a local subnet, NVIDIA laptop for inference/training, MacBook Air for development and isolated simulated replay. The replay path and actual Greenlight capture, human input, injection and neutral behavior remain unverified.
- **Performance target:** gameplay p95 below 100 ms from verified decoded-frame availability to actual gamepad-command issue; transport/display delays reported separately. No measured result yet.
- **External constraint:** [EA's FC rules](https://help.ea.com/en/articles/ea-sports-fc/fc-rules/) prohibit in-game bots and automation. Automated live qualification requires an authorized environment; replay and human recordings do not establish live performance.

## Delivery route

1. Verify Greenlight and record synchronized human gameplay.
2. Establish safe input ownership, independent mode supervision and replay.
3. Test existing perception and demonstrate player-relative ball acquisition.
4. Evaluate automated labels and improve YOLO where measurements justify it.
5. Train and qualify the object-based gameplay policy: **first north star**.
6. Integrate bounded menus and qualify full matches; freeze a baseline.
7. Train and qualify a direct visual policy: **true north star**.

Recording continues throughout. Menu routes proceed alongside gameplay research and must not block manual-start experiments. SAM 3, heavy keyframe identification and JEV are experimental, not assumed dependencies. See [PROJECT.md](PROJECT.md) for rationale, [SPEC.md](SPEC.md) for all 35 iterations and verification, [DATA.md](DATA.md) for data strategy, and [notebooks/README.md](notebooks/README.md) for actual notebook status. Documentation alignment precedes separately authorized implementation; the next proposed development task is SPEC 1.1.

## Repository Layout

- `PROJECT.md` - objectives, history, architecture and roadmap.
- `SPEC.md` - proposed contracts and executable iteration specifications.
- `DATA.md` - recording, annotation, learning and public dataset inventory.
- `AGENTS.md` - agent instructions and engineering invariants.
- `MODEL_BUILD_SUMMARY_2026-05-01.md` - dated historical model-build evidence.
- `src/` - main application code.
  - `src/start.py` - async runtime entrypoint.
  - `src/inference/` - image and game-state inference steps.
  - `src/controllers/` - game flow and strategy controllers.
  - `src/handlers/` - capture, inference, and control loop handlers.
  - `src/game_state/` - game-state models and trackers.
  - `src/game_action/` - action definitions.
  - `src/utilities/` - platform, IO, config, and helper utilities.
- `tests/` - unit tests.
- `notebooks/` - training and data preparation experiments.

Some source comments are historical: `src/inference/rush_inference.py` names a notebook removed from the working tree, and `src/inference/image_inference_pipeline.py` refers to an absent `IDEAS.md`. The Rush parser accepts balls and `user-controlled-player` detections even at or below its 0.35 threshold; other classes must exceed it. The game-control handler's physical-controller-reading docstring does not describe its action-building loop; `src/utilities/input_capture.py` records keyboard/mouse events, not full analog gamepad states. The inference-handler docstring describes a dedicated thread, but the handler awaits an async pipeline; `SharedProgramData`'s claimed multiprocessing-safe singleton semantics are not established by its class-level instance and asyncio primitives. `SharedObject` uses an `asyncio.Lock`, and its tests do not establish cross-thread safety. The resize comment in `src/utilities/config.py` says the default is false, while the configured default is `True`. `tests/test_tactical_vision_net.py` attributes its synthetic loss weights to an older spec; it tests shapes and gradients, not model quality. Treat the code body and this documentation, not those comments, as the current evidence.

`src/inference/game_state_inference.py` refers to unspecified notes in `Readme.md`; the repository file is `README.md` and that comment does not identify applicable notes. `TacticalVisionNet`'s docstring names normalized pitch-coordinate outputs, but its output heads and placeholder-label experiments do not establish calibrated pitch coordinates or tactical quality.

## Getting Started

The project currently uses Poetry for dependency management and run commands. The repository declares Python 3.10.

1. Clone the repository:

```bash
git clone git@github.com:swaynos/urban-palm-tree.git
cd urban-palm-tree
```

2. Install dependencies (Python 3.10 required):

```bash
poetry install
```

3. **Legacy live-input prototype, not isolated replay:** `src/start.py` constructs real keyboard IO, executes actions and presses keys during its shutdown workaround. Run it only with an authorized environment and appropriate supervision; it is not the planned safe Greenlight adapter. For documentation work or offline review, do not start it.

   The default configured application is Moonlight, not Greenlight. Capture attempts to activate the configured application, but the control loop does not verify that it remains frontmost before issuing actions. Keyboard input can therefore reach an unintended foreground application; supervision is not a substitute for fixing that limitation.

   `CONTROLLER_INPUT_BYPASS` is not a complete IO isolation mechanism: the shutdown handler calls `press` directly. Do not rely on that flag to make the legacy entrypoint safe for replay.

   Its default `SAVE_SCREENSHOTS=True` and `SCREENSHOTS_DIR=./screenshots/` write captured frames outside the retained dataset working-artifact policy. That policy applies to saved legacy gameplay frames too. Before any separately authorized run, disable screenshot saving with `SAVE_SCREENSHOTS=False` or redirect `SCREENSHOTS_DIR` to an **existing directory under the policy location with a trailing path separator**. The capture handler concatenates this value and the filename directly; it does not join paths or create the directory. Verify the actual resulting path before saving captures. Don't assume defaults comply. This documentation task does not change that policy or validate the runtime.

   Model availability is a separate prerequisite: local Rush detection loads the configured `HF_RUSH_DETECTION_PATH` and `HF_RUSH_DETECTION_FILENAME` through Hugging Face. Although inference can use a separately configured remote service, startup's `SharedProgramData` still constructs and loads a local Rush detector unconditionally. The historical service examples expose `/detect`, whereas the configured default URL ends in `/predict`; verify the actual service path. The active pipeline also invokes the configured menu-versus-match classifier when Rush does not terminate the chain. Git ignores `*.pt` files; that does not imply every checkpoint format is ignored. `poetry install` alone does not establish that the required models or service are accessible or cached. Verify the configured dependencies and access before any authorized run.

```bash
poetry run python src/start.py
```

4. Run tests after separately provisioning a compatible `pytest` in the active Poetry environment: `pyproject.toml` and `poetry.lock` do not declare it, so `poetry install` alone does not guarantee the runner. The full suite is not fully isolated: some tests construct platform input-controller objects and `SharedProgramData`, which loads a Rush model and may need platform support, permissions and model cache or network access. Construction alone is not evidence that tests send physical input.

   A passing suite is not proof that every async test body executed: `tests/test_parse_json_response.py` defines an async test on ordinary `unittest.TestCase`, unlike the project's isolated async test cases. Confirm execution when relying on that coverage.

```bash
poetry run pytest
```

## Contributor Guide

- Read `AGENTS.md`, `PROJECT.md`, `SPEC.md` and `DATA.md` to align contributions with the roadmap.
- Prefer focused pull requests tied to one phase or milestone.
- Add or update tests for behavior changes when practical.
- If you add new inference outputs, keep naming and structure consistent with existing game-state and inference modules.

Potential contribution areas **after separate authorization and the relevant roadmap prerequisites** (the next proposed development task is SPEC 1.1):

- Inference pipeline quality and robustness improvements.
- Test coverage fixes and reliability updates.
- Dataset conversion and tooling that aligns with `PROJECT.md` phase priorities.
- Platform/runtime ergonomics in capture and control handlers.

## License

This project is licensed under the GNU General Public License v3.0.
