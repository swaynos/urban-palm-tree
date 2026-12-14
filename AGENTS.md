# Project Instructions

## Purpose

`urban-palm-tree` researches purposeful EA FC gameplay from visual observations and gamepad input. The planned first north star is YOLO → rolling object vectors → custom policy → gamepad; the true north star is recent frames → custom visual policy → gamepad. Menu supervision and safe input arbitration remain independent. These systems are planned, not demonstrated. Read `README.md`, `PROJECT.md`, `SPEC.md`, and `DATA.md` in that order.

The documentation-alignment milestone precedes implementation. Once separately authorized, start with SPEC iteration 1.1: verify the installed Greenlight frame, human-input, and automated-input boundaries on the NVIDIA laptop. Do not infer authorization for live automation, paid model calls, or later milestones from the roadmap. [EA's FC rules](https://help.ea.com/en/articles/ea-sports-fc/fc-rules/) prohibit in-game bots and automation; live automated testing requires an authorized environment.

## Stack

- Language: Python
- Runtime: CPython (3.10 in `pyproject.toml`; local model build has also used 3.11 via pyenv)
- Framework: Asyncio-based custom app architecture; Ultralytics/PyTorch/TensorFlow used for ML work
- Package manager: Poetry (current repo default; may be migrated later)
- Database: None
- Test framework: Pytest

## Commands

- Install: `poetry install`
- Legacy live-input prototype: `poetry run python src/start.py` (not a dev server or simulated replay; sends real keyboard input and presses keys on shutdown, so requires authorization and supervision; see the README's screenshot-policy warning)
- Focused test: `poetry run pytest tests/test_game_control_handler.py -q` (constructs real platform/input-controller objects before substituting IO in some tests; not fully isolated and may require OS support and permissions; this is not evidence that tests send keys)
- All tests: `poetry run pytest` (requires separately provisioning compatible pytest; it is not declared in `pyproject.toml` or the lockfile. Some tests construct platform input-controller objects and `SharedProgramData`/Rush model; they may require platform support, permissions and a model cache or network access. Construction is not evidence that tests send physical input.)
- Syntax/bytecode compilation: `poetry run python -m compileall -q src` (not a static typecheck or distributable-package build; no dedicated typechecker configured)
- Lint: `poetry run pylint src` (pylint is included in dependencies)

## Repo map

- `src/`: runtime application code (capture, inference handlers, strategy/controllers, game-state, IO utilities)
- `notebooks/`: research prototypes; see `notebooks/README.md` for actual capabilities and deferred/legacy status. Notebook 02 currently generates placeholder labels; it is not a SAM 3 pipeline.
- `tests/`: pytest suite for core runtime behaviors and utility modules
- `PROJECT.md`: long-range project plan and architecture direction
- `SPEC.md`: proposed contracts, 35 iterations, verification and failure paths
- `DATA.md`: recordings, datasets, annotation and training strategy
- `artifacts/` (ignored): historical local output location, not authorization to store new dataset working artifacts there; follow the external policy below.
- `/Volumes/X9 Pro/Dev/FC26` (external): ALL dataset working artifacts (frames, labels, YOLO datasets, audit reports, SAM 3 outputs). A repository `.gitignore` does not protect an unrelated external directory.

## Architecture invariants

- Preserve asynchronous orchestration and avoid blocking it: `capture_image_handler`, `infer_image_handler`, and `controller_input_handler` run together via `asyncio.gather` in `src/start.py`. Current local Rush inference constructs/loads a detector in the inference path; non-blocking end-to-end behavior is not established.
- Preserve the existing shutdown workaround until a safer replacement is independently verified: exit handling presses specific keys and sets `shared_data.exit_event`. These actions do not prove the downstream controller is neutral.
- Maintain modular game-flow boundaries: controllers decide flow/strategy; handlers execute loop work; inference steps should remain composable and not hardwire unrelated concerns.
- Keep exploratory work isolated and preserve existing behavior. New runtime work needs separate authorization; do not use the existing live entrypoint for simulated replay.

## Testing rules

- Tests live in `tests/`.
- Test files use `tests/test_*.py`.
- Use existing patterns/helpers from current tests (e.g., `tests/test_inference_step.py`, `tests/test_shared_object.py`) before introducing new scaffolding.
- For bug fixes, add a regression test when practical.
- When behavior, interfaces, status, architecture or acceptance changes, reconcile affected documentation. Separate implemented, verified, planned, experimental, deferred, historical and blocked claims.

## High-risk areas

Be conservative when touching:

- controller IO and key-press behavior (`src/utilities/playstation_io.py`, `src/handlers/game_control_handler.py`)
- runtime shutdown/signal handling (`src/start.py`)
- shared concurrency/state primitives (`src/utilities/shared_thread_resources.py`)
- inference step chaining and decision order (`src/inference/inference_step.py`, pipeline modules)
- config/env loading used across runtime (`src/utilities/config.py`)

## NotebookLM (data-scientist workspace)

The primary NotebookLM for this project is registered in the local library as **"urban-palm-tree Data Science Notebook"**:

- URL: `https://notebooklm.google.com/notebook/de8dcffd-3940-4e36-9e59-5f3d2a30ff23`
- Library ID: `urban-palm-tree-data-science-n`

Use this notebook when working on: TacticalVisionNet architecture decisions, dataset curation and label schema questions, training pipeline design, tactical feature extraction approaches, and SAM 3 auto-labeling design. Query it via the `notebooklm_ask_question` tool before making significant model or data decisions. If the tool is unavailable in the current environment, report that limitation and defer the affected decision rather than claiming a consultation occurred.

## Extra references

Read these only when relevant:

- `README.md`: project overview, current setup, and contributor guidance
- `PROJECT.md`: end-to-end tactical CV/control roadmap
- `SPEC.md`: current buildout scope and acceptance criteria
- `DATA.md`: public dataset links and intended task mapping
