# Changelog

<!-- markdownlint-disable MD013 (long line) -->
<!-- markdownlint-disable MD024 (repeated sections) -->

All notable changes to this project will be documented in this file.

The format is based on **[Keep a Changelog](https://keepachangelog.com/en/1.1.0/)**
and this project adheres to **[Semantic Versioning](https://semver.org/spec/v2.0.0.html)**.

---

## [Unreleased]

---

## [1.1.0] - 2026-12-31

### Changed

- Added CONTRIBUTING.md and linked it from README.md.
- Corrected README.md and the documentation home page.
- Added a Dependencies section to README.md.
- Corrected the package keywords.
- Updated shared files with pup-up.
- Updated pyproject.toml to the standard order and comments.
- Streamlined CHANGELOG.md.

### Fixed

- Fixed README.md Releases links.
- Log the home directory as `~`, because its name is usually the username.
- `log_path()` accepts text as well as `Path` objects.
- Warn when a log level is not recognized, instead of silently using INFO.

---

## [1.0.0] - 2026-03-06

### Updated

- Declared stable public API
- Updated documentation and examples
- Standardized privacy-safe path logging with `log_path()`

---

## Notes on Versioning and Releases

- We use **SemVer**:
  - **MAJOR** - breaking changes
  - **MINOR** - backward-compatible
  - **PATCH** - fixes, documentation, tooling
- Versions are driven by git tags.
- Push `vX.Y.Z` to start the release workflow.
- Documentation deploys to GitHub Pages on pushes to `main`
  and can also be deployed manually.
- Each GitHub Release includes four attached assets:
  - Python wheel (`.whl`)
  - Source distribution (`.tar.gz`)
  - SPDX SBOM (`sbom.spdx.json`)
  - CycloneDX SBOM (`sbom.cdx.json`)
- PyPI receives the wheel and source distribution through Trusted Publishing.
  The publishing action generates and uploads a PEP 740 attestation for each
  distribution file by default.

## Release Procedure

Follow these steps when creating a new release.

### Task 1. Update release metadata

1. Update `CITATION.cff`: change `version` and `date-released`
2. Update `CHANGELOG.md`: move from unreleased, add entry, update links
3. Update `pyproject.toml`: update `[tool.hatch.version] fallback-version`

### Task 2. Set Up & Validate

NOTE: These commands will update key project support
files to those maintained by the PUP pack projects
and get the project situated for pushing or releasing.
Informational and suppressed security findings are fine.
To run steps one at a time,
see [CONTRIBUTING.md](./CONTRIBUTING.md).

```shell
# Optional - helps with frequent uvx calls.
$env:GITHUB_TOKEN = gh auth token

# Update supporting files.
uvx pup-up@latest --write

# Get project situated for pushing.
uvx pup-sit@latest

# Test the CUSTOM built package.
uv run --isolated --no-project --with (Get-Item dist/*.whl).FullName python -c "import privacy_logger; print(privacy_logger.__file__)"
```

If `pup-sit` stops, fix the problem it shows and run it again.
Optional: Check the docs (CTRL+C to quit).

```shell
uv run python -m zensical serve
```

### Task 3. Commit, push, tag

```shell
git add .
git commit -m "Prepare X.Y.Z"
git push -u origin main
```

Verify actions run on GitHub. After success
the following commands are the equivalent of:

```shell
# git tag vX.Y.Z -m "X.Y.Z"
# git push origin vX.Y.Z
```

```shell
uvx pup-check@latest
if ($LASTEXITCODE -ne 0) { throw "Repository validation failed" }

$version = uv run --no-sync python -c "import tomllib; print(tomllib.load(open('pyproject.toml', 'rb'))['tool']['hatch']['version']['fallback-version'])"
if ($LASTEXITCODE -ne 0 -or -not $version) { throw "Cannot read project version" }

$tag = "v$version"

git tag -a $tag -m $version
if ($LASTEXITCODE -ne 0) { throw "Tag creation failed" }

git push origin $tag
```

### Task 4. Verify Publication

Verify that the GitHub Release and PyPI publication succeeded.

## Delete an Incorrect Tag (Only As Needed)

Use only to correct an erroneous tag, not to retry a failed workflow.
Do not reuse versions already published to PyPI or archived by Zenodo.
Do not delete a tag after its version is on PyPI.
Release a new version instead.

```shell
git tag -d vX.Y.Z
git push origin :refs/tags/vX.Y.Z
```

## Links

[Unreleased]: https://github.com/analytics-toolworks/privacy-logger/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/analytics-toolworks/privacy-logger/releases/tag/v1.1.0
[1.0.0]: https://github.com/analytics-toolworks/privacy-logger/releases/tag/v1.0.0

<!-- markdownlint-enable MD013 (long line) -->
<!-- markdownlint-enable MD024 (repeated sections) -->
