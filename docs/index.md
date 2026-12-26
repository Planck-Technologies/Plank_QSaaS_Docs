# Planck SDK

The official Python SDK for the **Planck Hybrid Computing Digital Twins Platform**.
Use it to measure and optimize collateral allocation, RFQ execution and portfolio risk
from a notebook or any Python program.

You create a digital twin, run it on your data or on a demo snapshot, and read typed
results. A low-level quantum engine is also available for
[advanced use](api/quantum.md).

## Installation

The SDK requires Python 3.8 or later and has no dependencies.

```bash
pip install planck_sdk
```

## Get an API key

1. Sign in at [www.plancktechnologies.xyz](https://www.plancktechnologies.xyz).
2. Go to **Settings → API Keys** and generate a key. It is only shown once.
3. Store it outside your source code, for example in the environment variable
   `PLANCK_API_KEY`.

## Quick start

```python
import os
from planck_sdk import PlanckUser

user = PlanckUser(api_key=os.environ["PLANCK_API_KEY"])

# The modules that the server offers
for module in user.list_modules():
    print(module["id"], "-", module["name"])

twin = user.create_twin(
    module_id="collateral-liquidity",
    name="My first collateral twin",
)

# Run it on the built-in synthetic demo snapshot
run = user.run_twin(twin_id=twin["id"], use_demo=True)

print(run.status)
print(run.is_synthetic)  # True for demo data
print(run.kpis)
print(run.comparison.baseline_name, "→", run.comparison.planck_result)
print(run.comparison.delta, run.comparison.delta_unit)
```

To use your own data, pass a `snapshot` instead of `use_demo`. Every result says whether
it comes from synthetic demo data or from data that you supplied.

## Limits

The platform accepts one request every 3 seconds per user and up to 1 MB per request. The
SDK waits between requests by itself. It raises an
[`APIError`](api/exceptions.md) if the server still rejects one.

## Quantum-inspired runs

The optional `compute_mode="quantum-inspired"` is classical computation, such as simulated
annealing. No quantum hardware is involved, and `run.solver_actual` names the solver that
was used. Planck does not claim a quantum advantage.

## Next steps

- [Client](api/client.md): manage and run twins
- [Twin results](api/twins.md): what a run returns
- [Migrating from 1.x](migration.md)
