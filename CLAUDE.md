# Push It Real Good - Project Instructions

## Project Overview

A PyQt6 desktop GUI for publishing HTML content to WordPress via the REST API.
Posts can be published immediately or scheduled; images are uploaded and set as featured media.

**Entry point:** `push_it_ui_mvp.py` (GUI) or `post_pusher.py --config <path>` (CLI)

## Project Structure

```
push_it_real_good/
  post_pusher.py        # WordPress REST API publishing logic (CLI)
  push_it_ui_mvp.py     # PyQt6 GUI front-end
  image_drop_widget.py  # Drag-and-drop image widget
  configs/              # Saved user config profiles (JSON)
  content/              # pre-post/ and posted/ HTML content dirs
  images/               # Local image assets
  push_it_content/      # Additional content area
  tests/                # Pytest test suite (TDD)
  docs/
    projectStatus.md
    archive/checkpoints/
```

## Environment Setup

```cmd
venv\Scripts\activate
pip install -r requirements.txt
pip install -r requirements-dev.txt
pre-commit install --hook-type pre-commit --hook-type pre-push
```

## Running the App

```cmd
venv\Scripts\activate
python push_it_ui_mvp.py
```

## Quality Gate

Run before committing (hooks enforce this automatically):

```cmd
venv\Scripts\python.exe -m ruff check --fix .
venv\Scripts\python.exe -m black .
venv\Scripts\python.exe -m mypy post_pusher.py push_it_ui_mvp.py image_drop_widget.py
venv\Scripts\python.exe -m pytest -q
```

## TDD Approach

- Write tests in `tests/` BEFORE implementing new features.
- Name test files `test_<module>.py`; name test functions `test_<what>_<condition>`.
- Use `pytest-mock` to mock `requests` calls -- never hit the live WP API in tests.
- Pure functions first: add business logic as standalone functions, then wire to UI.
- Keep `post_pusher.py` functions independently testable (no UI imports).

## Security

- `config.json` is gitignored -- it contains the WP app password. Never commit it.
- Use `configs/` profiles for shareable (non-secret) configuration.
- Do not log credentials; the app password must stay out of `post_pusher.log`.

## Pre-commit Hooks

Hooks are managed by the `pre-commit` framework (`.pre-commit-config.yaml`):

| Stage      | Tools                        |
|------------|------------------------------|
| pre-commit | ruff (lint+fix), black, mypy |
| pre-push   | pytest -q                    |

If a hook fails, fix the reported issue and re-run `git commit` -- do NOT use `--no-verify`.

## Checkpoint & Status Docs

- Checkpoints: `docs/archive/checkpoints/CheckPoint-YYYY-MM-DD_HHMM.md`
- Status: `docs/projectStatus.md`
