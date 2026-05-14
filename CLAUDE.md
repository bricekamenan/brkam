# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

`brkam` is an early-stage Python project. The repository currently contains only a `README.md` and a `LICENSE` (GNU General Public License v3). No source code, build system, or test framework has been added yet.

## License

All code in this repository is under the **GNU General Public License v3** — ensure any new code and dependencies are GPL-v3 compatible.

## Conventions to Follow When Adding Code

Since this is a Python project, follow these conventions when code is introduced:

- Use Python 3 (`python3` / `python3 -m` invocations).
- Prefer a `src/` layout with a top-level `pyproject.toml` (PEP 517/518) for packaging.
- Place tests under `tests/` and use `pytest` as the test runner.
- Format code with `black` and lint with `ruff` (or `flake8`) once those tools are configured.

## Expected Commands (to be set up)

| Purpose | Command |
|---|---|
| Run all tests | `pytest` |
| Run a single test | `pytest tests/path/to/test_file.py::test_name` |
| Format code | `black .` |
| Lint | `ruff check .` |
| Install dependencies | `pip install -e .` |

Update this table once a `pyproject.toml` or `requirements.txt` is committed.
