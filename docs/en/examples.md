# Examples

Typical usage patterns for the Privacy Logger.

## Example: Logging a Run Header

```python
from privacy_logger.logger import get_logger, log_header

logger = get_logger("my-project", level="INFO")
log_header(logger, "my-project")

logger.info("Starting analysis...")
```

Example output:

```text
=== RUN START ===
project=my-project
repo_dir=my-project
python=3.14.1
os=Windows 11
shell=pwsh
cwd=src
github_actions=False
```

## Example: Logging Paths Safely

```python
from pathlib import Path
from privacy_logger.logger import get_logger, log_path

logger = get_logger("my-project")

ROOT_PATH = Path.cwd()
DATA_PATH = ROOT_PATH / "data"

log_path(logger, "ROOT_PATH", ROOT_PATH)
log_path(logger, "DATA_PATH", DATA_PATH)
```

Example output:

```text
ROOT_PATH = .
DATA_PATH = data
```

## Example: Environment Diagnostics

```python
from privacy_logger.diagnostics import detect_shell, detect_os, detect_python

print(detect_shell())
print(detect_os())
print(detect_python())
```

Example output:

```text
pwsh
Windows 11
3.14.1
```

---

[◄ Back to Home](index.md)
