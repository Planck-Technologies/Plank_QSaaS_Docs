# Errors and limits

## Limits

| Limit | Value |
|---|---|
| Requests | One every 3 seconds per user. The SDK waits by itself |
| Request size | 1 MB |
| Timeout | 60 seconds. Change it with `PlanckUser(api_key=..., timeout=120)` |
| Runs | Depends on your plan. `user.get_usage()` shows your usage |

Because of the waiting time, a loop with 20 calls takes at least a minute.

## Exceptions

All of them can be imported from `planck_sdk` and are based on `PlanckError`.

| Exception | Typical reason |
|---|---|
| `AuthenticationError` | The API key is missing, malformed or not valid |
| `ValidationError` | The call is incomplete, for example without a snapshot. Nothing was sent |
| `CircuitError` | The platform rejected the input. This also covers an invalid snapshot or scenario |
| `APIError` | Too many requests, no runs left in your plan, unknown module, or no connection |

```python
from planck_sdk import APIError, CircuitError, PlanckError

try:
    run = user.run_twin(module_id="risk-scenario", use_demo=True, scenario={})
except CircuitError as error:
    print("Check the input:", error)
except APIError as error:
    print("Try again later:", error)
except PlanckError as error:
    print("Other problem:", error)
```

A run that was accepted but could not be calculated raises no exception. It has the status
`failed`, and `run.warnings` gives the reason.

## Common problems

**"Invalid scenario"**
:   A required setting is missing. See [Portfolio risk](risk.md#scenario) and
    [RFQ execution](rfq.md#scenario).

**"Invalid snapshot"**
:   The message names the field that is wrong. Compare it with the snapshot table of the
    module.

**"Rate limit exceeded", even after waiting**
:   The runs of your plan may be used up. Check `user.get_usage()`.

**`No module named 'planck_sdk'`**
:   The package is installed for another Python version. Install it with
    `python -m pip install planck_sdk`, using the same `python` that runs your program.

**`DeprecationWarning`**
:   You are using a call from version 1. See [Migrating from 1.x](../migration.md).

## Get help

- Report problems with the SDK or these pages in the
  [issue tracker](https://github.com/Planck-Technologies/Plank_QSaaS_Docs/issues).
- Write to [hello@plancktechnologies.xyz](mailto:hello@plancktechnologies.xyz) about your
  account. Never post an API key in an issue.
