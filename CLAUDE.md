# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a community-contributed educational Python examples collection (~570 files across 82 project subdirectories plus 441 standalone scripts at the root). Scripts range from beginner algorithms to full GUI apps, games, web scrapers, and computer vision tools. There is no unified package — each script or subdirectory is independent.

## CI / Linting Pipeline

All checks run via `.github/workflows/lint_python.yml` on every push and PR. The tools and how to run them locally:

```bash
pip install bandit black codespell flake8 flake8-2020 flake8-bugbear flake8-comprehensions isort mypy pytest pyupgrade safety

bandit --recursive --skip B101 .          # security scan (B101 = assert)
black --check .                            # formatting
codespell                                  # spell check
flake8 . --count --select=E9,F63,F7,F82   # hard errors only (syntax/undefined names)
flake8 . --count --exit-zero --max-complexity=10 --max-line-length=88
isort --check-only --profile black .       # import order
mypy --ignore-missing-imports --install-types --non-interactive .
pytest .                                   # falls back to: pytest --doctest-modules .
pyupgrade --py36-plus **/*.py             # modernise syntax
safety check                              # known CVEs in installed deps
```

Line length limit is **88** (Black-compatible). Import order follows the **Black** profile for isort. Target Python version is **3.6+**.

## Running Tests

```bash
pytest .                     # run all tests
pytest path/to/test_file.py  # single file
pytest --doctest-modules .   # fallback: run doctests embedded in source files
```

There is no central test suite. Individual project folders may have their own `requirements.txt` — install it before running tests inside that folder:

```bash
pip install -r <subdir>/requirements.txt
```

## Code Conventions

- **Formatting:** Black (line length 88). Run `black .` to auto-format before committing.
- **Imports:** sorted with `isort --profile black`.
- **Types:** `mypy` is run with `--ignore-missing-imports`; type annotations are encouraged but not enforced.
- **No root-level `setup.py` / `pyproject.toml`:** scripts are standalone; avoid adding package boilerplate unless a subdirectory specifically needs it.
- Each script or project folder should be self-contained. New projects go in their own subdirectory with a `requirements.txt` if they have third-party dependencies.

## Contributing (from CONTRIBUTING.md)

- Discuss changes via issue or email before opening a PR.
- Update `README.md` when adding a new script (add a bullet with a link and one-line description).
- Follow [SemVer](http://semver.org/) for version bumps in example files.
- PRs require sign-off from two developers before merging.
