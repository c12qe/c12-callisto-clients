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

### Internal

- Project toolchain migrated to `uv`.
- Publish-to-PyPI workflow switched from Poetry to `uv build` / `uv publish`.