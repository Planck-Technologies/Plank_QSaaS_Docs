# Planck SDK

The official Python SDK for the **Planck Hybrid Computing Digital Twins Platform**.
Use it to measure and optimize collateral allocation, RFQ execution and portfolio risk
from a notebook or any Python program.

You create a digital twin, run it on your data or on a demo snapshot, and read typed
results. A low-level quantum engine is also available for
[advanced use](api/quantum.md).

## Install

```bash
pip install planck_sdk
```

You also need an API key. [Installation](installation.md) explains how to get one and how to
use the SDK in notebooks.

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

## Guides

- [Working with twins](guides/twins.md): create, run and manage twins, and read results
- [Collateral and liquidity](guides/collateral.md)
- [RFQ execution](guides/rfq.md)
- [Portfolio risk](guides/risk.md)
- [Errors and limits](guides/errors.md)
- [Benchmarks](benchmarks.md): how the twins and the circuit compiler perform

## Is this quantum computing?

The twins run on classical computers. The optional quantum-inspired mode is classical as well,
and Planck does not claim a quantum advantage. The [quantum engine](api/quantum.md) simulates
circuits and does not use quantum hardware.
