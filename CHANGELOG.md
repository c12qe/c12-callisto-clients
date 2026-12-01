# Changelog

## 3.0.0

### Breaking changes

- **Qiskit upgraded to `>=2.6,<3`** (from `>=1.4,<1.5`). Code written against Qiskit 1.x APIs (e.g. `qiskit.execute`, `qiskit.algorithms`, `qiskit.opflow`, `QuantumInstance`) must be updated.
- **Minimum Python version is now 3.11** (dropped 3.10).
- **Removed `c12_callisto_clients.qiskit_back` package.** The legacy backend module has been deleted; use `c12_callisto_clients.qiskit` instead.
- **`C12SimProvider` no longer inherits from `qiskit.providers.ProviderV1`** (removed in Qiskit 2.x).

### Added

- `qiskit-aer`, `matplotlib`, and `pylatexenc` as runtime dependencies (used by the tutorial notebooks).

### Fixed

- `Request.start_job` now sends the `ininoisy` field matching the backend's Pydantic model. Previously the client sent `ininoise`, which Pydantic silently dropped, so `ini_noise=True` had no effect.
- POST requests now set `Content-Type: application/json` via `requests`' `json=` kwarg. Previously the body was sent without the header, causing every `/query` POST to return 422.
- API error messages now include the response body so Pydantic validation failures surface instead of being masked as generic status codes.
- Pyright and ruff are clean across the package.

### Security

- Bumped direct dependencies and refreshed `uv.lock` to resolve known advisories:
  - `requests>=2.33.0` (CVE-2026-25645 — insecure temp file reuse in `extract_zipped_paths`).
  - `urllib3>=2.8.0`, unpinned from `==2.6.3` (CVE-2026-44431/44432, CVE-2026-97687/97688/97689 — header leaks on proxied redirects, decompression-bomb bypass, chunked-deflate infinite loop, HTTPS proxy TLS config ignored, unbounded chunk-size buffering).
  - `pytest>=9.0.3` (CVE-2025-71176 — vulnerable tmpdir handling).
  - `setuptools>=84.1.0` in `[build-system]` (CVE-2026-59890 and GHSA-xmj3-9gf7-h52w — MANIFEST.in exclusion bypass and Windows path escape).
- Transitive upgrades via `uv lock --upgrade`: `certifi` 2026.11.20, `idna` 3.20, `pygments` 2.21.0, `python-dotenv` 1.2.4.

### Internal

- Project toolchain migrated to `uv`.
- Publish-to-PyPI workflow switched from Poetry to `uv build` / `uv publish`.