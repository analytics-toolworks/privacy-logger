# Data Analytics Fundamentals: Toolkit

[![PyPI version](https://img.shields.io/pypi/v/privacy-logger)](https://pypi.org/project/privacy-logger/)
[![Latest Release](https://img.shields.io/github/v/release/analytics-toolworks/privacy-logger)](https://github.com/analytics-toolworks/privacy-logger/releases)
[![Docs](https://img.shields.io/badge/docs-live-blue)](https://analytics-toolworks.github.io/privacy-logger/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/license/MIT)
[![CI](https://github.com/analytics-toolworks/privacy-logger/actions/workflows/ci-python-zensical.yml/badge.svg?branch=main)](https://github.com/analytics-toolworks/privacy-logger/actions/workflows/ci-python-zensical.yml)
[![Deploy-Docs](https://github.com/analytics-toolworks/privacy-logger/actions/workflows/deploy-zensical.yml/badge.svg?branch=main)](https://github.com/analytics-toolworks/privacy-logger/actions/workflows/deploy-zensical.yml)
[![Check Links](https://github.com/analytics-toolworks/privacy-logger/actions/workflows/links.yml/badge.svg)](https://github.com/analytics-toolworks/privacy-logger/actions/workflows/links.yml)
[![Dependabot](https://img.shields.io/badge/Dependabot-enabled-brightgreen.svg)](https://github.com/analytics-toolworks/privacy-logger/security)

> Privacy-safe diagnostics, paths, and logging helpers for analytics projects.

## What This Provides

- `get_logger()` for consistent console and file logging
- `log_header()` for a standardized run header
- `log_path()` for privacy-safe path logging
- environment helpers: `detect_shell()`, `detect_os()`, `detect_python()`

This toolkit is designed for reuse.
It works the same locally and in GitHub Actions.

## Install (Choose One)

```shell
uv add privacy-logger
```

```shell
pip install privacy-logger
```

## Example

```python
import logging
from pathlib import Path
from privacy_logger.logger import get_logger, log_header, log_path

LOG: logging.Logger = get_logger("P01", level="DEBUG")

ROOT_PATH: Path = Path.cwd()
DATA_PATH: Path = ROOT_PATH / "data"

def main() -> None:
    """Start the main logic."""
    log_header(LOG, "P01 Pipeline")

    LOG.info("START main()")
    log_path(LOG, "ROOT_PATH", ROOT_PATH)
    log_path(LOG, "DATA_PATH", DATA_PATH)
    LOG.info("Working....")
    LOG.info("END main()")

if __name__ == "__main__":
    main()
```

## Developer Setup

Install tools:

- git
- uv
- VS Code

One-time setup:

```shell
# reset uv cache only after suspected cache corruption or strange dependency errors
# uv cache clean

uv self update
uv python pin 3.14
uv sync --upgrade

uvx pre-commit install

git add -A
uvx pre-commit run --all-files
```

Before starting work:

```shell
git pull
```

After working, run checks:

```shell
uv run ruff format .
uv run ruff check . --fix
uv run python -m pytest --cov=src --cov-report=term-missing

uv run deptry .
uv run bandit -c pyproject.toml -r src
uvx validate-pyproject[all] pyproject.toml
```

Build and serve docs:

```shell
uv run python -m zensical build
uv run python -m zensical serve
```

Hit **CTRL+c** in the VS Code terminal to quit serving.

Save progress frequently (some tools may make changes; you may need to **re-run git `add` and `commit`** to ensure everything gets committed before pushing):

```shell
git add -A
git commit -m "update"
git push -u origin main
```

## Annotations

[ANNOTATIONS.md](./ANNOTATIONS.md)

## Citation

[CITATION.cff](./CITATION.cff)

## License

[MIT](./LICENSE)

## SE Manifest

[SE_MANIFEST.md](./SE_MANIFEST.toml)
