# Working with twins

A **module** is a type of problem, such as collateral allocation. A **twin** is a saved
definition that you create from a module and can run many times. A **run** applies it to a
**snapshot** of data, with a **scenario** of settings.

| Module | Question | Guide |
|---|---|---|
| `collateral-liquidity` | Which accounts should fund which obligations? | [Collateral and liquidity](collateral.md) |
| `execution-rfq` | Which venues should get the order, after fees? | [RFQ execution](rfq.md) |
| `risk-scenario` | How much can the portfolio lose? | [Portfolio risk](risk.md) |

`user.list_modules()` returns the modules that the platform currently offers.

The examples in these guides use a client that is created like this:

```python
import os
from planck_sdk import PlanckUser

user = PlanckUser(api_key=os.environ["PLANCK_API_KEY"])
```

## Run a module directly

You don't need to save a twin to try a module:

```python
run = user.run_twin(module_id="collateral-liquidity", use_demo=True)
print(run.status, run.kpis)
```

!!! note "Your own data needs a scenario"
    Demo runs have default settings. With your own data, `risk-scenario` needs `horizonDays`
    and `confidenceLevel`, and `execution-rfq` needs `decisionTime`. Without them, the
    platform rejects the run with "Invalid scenario".

## Create and run a saved twin

```python
twin = user.create_twin(
    module_id="risk-scenario",
    name="Equity book",
    description="Daily risk check",
)

run = user.run_twin(
    twin_id=twin["id"],
    use_demo=True,
    scenario={"horizonDays": 10, "confidenceLevel": 0.99},
)
```

If a twin was run before, `run.insights["runDiff"]` compares the new run with the previous
one.

## Manage twins

```python
user.list_twins()                  # your twins
user.list_twins(scope="public")    # twins published by others
user.update_twin(twin["id"], name="Equity book EU")
user.publish_twin(twin["id"])      # share the definition
user.unpublish_twin(twin["id"])
copy = user.duplicate_twin(twin["id"])
user.delete_twin(copy["id"])       # also deletes its snapshots and runs
```

Twins are private unless you publish them. Publishing shares the name, description, tags
and configuration, but never data, results or keys.

## Demo data and your own data

| | Argument | `run.is_synthetic` |
|---|---|---|
| Demo data | `use_demo=True` | `True` |
| Your data | `snapshot={...}` | `False` |

The guide of each module describes its snapshot format.

## Read the results

`run_twin()` returns a [`TwinRun`](../api/twins.md). These fields matter most:

| Field | Content |
|---|---|
| `status` | `completed`, `failed` or `capability_unavailable` |
| `kpis` | The main figures of the module |
| `result` | The full result, for example every allocation |
| `comparison` | The result next to a traditional method on the same data |
| `business` | Rows with a `label`, a `value` and sometimes a `note`, ready to display |
| `insights` | Further analysis, such as a stress sweep |
| `warnings` | Anything you should know before using the numbers |
| `raw` | The original response as a dictionary |

Always check `status` and `warnings`. A run can fail without raising an exception:

```python
if run.status != "completed":
    print(run.status, run.warnings)

if run.comparison:
    c = run.comparison
    print(f"{c.metric}: {c.baseline_result:.2f} → {c.planck_result:.2f}")
```

Amounts in `run.business` are in the currency of your snapshot. If an RFQ snapshot has no
`currency`, they have no currency label.

## Reproduce a run

A run with the same snapshot, scenario and `seed` gives the same result. If you leave out
the seed, the platform derives it from the snapshot. `run.seed` tells you which one was
used.

## Quantum-inspired mode

`compute_mode="quantum-inspired"` also runs simulated annealing. This is a classical
method and no quantum hardware is involved. `run.solver_actual` names the solver.

It is available for `collateral-liquidity` and `execution-rfq`. In our
[benchmarks](../benchmarks.md) it is slower than the default solver and its results are
equal or slightly worse, so use it for experiments. For `risk-scenario`, the status is
`capability_unavailable` and the result comes from the classical method.
