# Migrating from 1.x to 2.x

Version 2.0 makes digital twins the main API and moves the quantum engine to
`user.quantum`. Most old methods and imports still work, but they emit a
`DeprecationWarning` and will be removed in 3.0.

!!! warning "Breaking change"
    `run_twin()` now returns a typed [`TwinRun`](api/twins.md) instead of a dictionary.
    Replace `run["kpis"]` with `run.kpis`. The original dictionary is in `run.raw`.

| 1.x | 2.x |
|---|---|
| `user.run(data, algorithm=...)` | `user.run_twin(module_id=..., snapshot=...)` (recommended) or `user.quantum.simulate(qasm=...)` |
| `user.simulate(qasm=...)` | `user.quantum.simulate(qasm=...)` |
| `user.generate_circuit(...)` | `user.quantum.generate_circuit(...)` |
| `user.transpile(...)` / `user.visualize(...)` | `user.quantum.transpile(...)` / `user.quantum.visualize(...)` |
| `user.get_recommendations(...)` | `user.quantum.get_recommendations(...)` |
| `user.get_digital_twin(...)` / `user.list_digital_twins()` | `user.quantum.get_digital_twin(...)` / `user.quantum.list_digital_twins()` |
| `run = user.run_twin(...); run["kpis"]` | `run.kpis` (typed `TwinRun`; `run.raw` keeps the dict) |
| `user.list_finance_modules()` | `user.list_modules()` (alias kept) |
| `from planck_sdk import QuantumCircuit, ExecutionResult` | `from planck_sdk.quantum import QuantumCircuit, ExecutionResult` |
| `user.run_finance_twin(...)` | `user.run_twin(...)` |
