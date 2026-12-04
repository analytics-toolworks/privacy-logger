# Privacy Logger

The **Privacy Logger** provides privacy-safe utilities for Python projects.

It includes helpers to:

- Locate the project root
- Log paths safely (without exposing full machine paths)
- Detect runtime environment details (OS, shell, Python)
- Emit a standardized logging header

The toolkit is lightweight and works the same locally and in CI environments.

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

## See Also

- [API Reference](api.md)
- [Examples](examples.md)
- [Troubleshooting](troubleshooting.md)
