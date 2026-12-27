# Changelog

Releases of the Python SDK. All versions are on
[PyPI](https://pypi.org/project/planck_sdk/#history).

## 2.0.2 (2026-12-26)

- The links on the PyPI page lead to this documentation.
- `install.py` installs from PyPI only.

The platform changed at the same time, for all 2.x versions:

- Demo runs work without a `scenario` for every module.
- Amounts have the currency of your snapshot. Before, they were always labeled EUR.
- RFQ snapshots accept an optional `currency`.

## 2.0.1 (2026-12-25)

- Corrected the package description on PyPI.

## 2.0.0 (2026-12-25)

- `run_twin()` returns a typed [`TwinRun`](api/twins.md) instead of a dictionary. This can
  break existing code, see [Migrating from 1.x](migration.md).
- `list_modules()` reads the available modules from the platform.
- `run_twin()` accepts `scale` to express results as yearly amounts.
- The quantum engine moved to `user.quantum`. The old methods still work but are deprecated
  and will be removed in 3.0.

## 1.1.0 (2026-12-17)

- Added `run_twin()` and the methods for managing twins.
- Added the modules for collateral, RFQ execution and portfolio risk.
- Added `compute_mode="quantum-inspired"` and `seed`.

## 1.0.0 (2026-01-25)

- First release, with circuit simulation, transpilation and visualization.
