# Privacy Logger

[![PyPI version](https://img.shields.io/pypi/v/privacy-logger)](https://pypi.org/project/privacy-logger/)
[![Latest Release](https://img.shields.io/github/v/release/analytics-toolworks/privacy-logger)](https://github.com/analytics-toolworks/privacy-logger/releases)
[![Docs](https://img.shields.io/badge/docs-live-blue)](https://analytics-toolworks.github.io/privacy-logger/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/license/MIT)
[![CI](https://github.com/analytics-toolworks/privacy-logger/actions/workflows/ci-python-zensical.yml/badge.svg?branch=main)](https://github.com/analytics-toolworks/privacy-logger/actions/workflows/ci-python-zensical.yml)
[![Deploy-Docs](https://github.com/analytics-toolworks/privacy-logger/actions/workflows/deploy-zensical.yml/badge.svg?branch=main)](https://github.com/analytics-toolworks/privacy-logger/actions/workflows/deploy-zensical.yml)
[![Check Links](https://github.com/analytics-toolworks/privacy-logger/actions/workflows/links.yml/badge.svg)](https://github.com/analytics-toolworks/privacy-logger/actions/workflows/links.yml)
[![Dependabot](https://img.shields.io/badge/Dependabot-enabled-brightgreen.svg)](https://github.com/analytics-toolworks/privacy-logger/security)

> Privacy-aware logging, path reporting, and environment diagnostics for Python projects.

Part of Analytics Toolworks (small, reusable tools for analytical work).

## Provides

- `get_logger()` for consistent console and file logging
- `log_header()` for a standardized run header
- `log_path()` for privacy-safe path logging
- environment helpers: `detect_shell()`, `detect_os()`, `detect_python()`

Privacy Logger uses only the Python standard library
and has no external runtime dependencies.

It supports Windows, macOS, and Linux,
including local development and automated CI/CD workflows.

Its diagnostic helpers reduce the unintended disclosure
of machine-specific information.
Arbitrary log messages are not automatically sanitized.

## Installation

With uv:

```shell
uv add privacy-logger
uv sync
```

Or with pip:

```shell
pip install privacy-logger
```

## Dependencies

None. Privacy Logger uses only the Python standard library.
It runs locally and makes no network calls.
Each GitHub Release includes a software bill of materials (SBOM)
in SPDX and CycloneDX formats.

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

## Annotations

[.annotations/annotations.md](https://github.com/analytics-toolworks/privacy-logger/blob/main/.annotations/annotations.md)

## Changelog

[CHANGELOG.md](https://github.com/analytics-toolworks/privacy-logger/blob/main/CHANGELOG.md)

## Citation

[CITATION.cff](https://github.com/analytics-toolworks/privacy-logger/blob/main/CITATION.cff)

## Contributing

[CONTRIBUTING.md](https://github.com/analytics-toolworks/privacy-logger/blob/main/CONTRIBUTING.md)

## Documentation

[Documentation](https://analytics-toolworks.github.io/privacy-logger/)

## License

[MIT](https://github.com/analytics-toolworks/privacy-logger/blob/main/LICENSE)

## Packages

- [GitHub Releases](https://github.com/analytics-toolworks/privacy-logger/releases)
  (includes `.whl`, `.tar.gz`, `sbom.spdx.json`, and `sbom.cdx.json`)
- [PyPI](https://pypi.org/project/privacy-logger/)

## Related Tools

[Analytics Toolworks](https://github.com/analytics-toolworks)
