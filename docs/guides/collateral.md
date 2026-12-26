# Collateral and liquidity

The `collateral-liquidity` module decides which accounts fund which payment obligations at
the lowest cost. It keeps to buffers, haircuts and transfer limits, and reports a shortfall
if the accounts cannot cover everything.

## Example with your own data

```python
snapshot = {
    "asOf": "2026-01-15",
    "currency": "EUR",
    "accounts": [
        {
            "id": "CASH_1", "currency": "EUR", "balance": 500_000,
            "bufferReserve": 0.10, "transferLimit": 400_000, "costBps": 2,
        },
        {
            "id": "BONDS_1", "currency": "EUR", "balance": 300_000,
            "haircut": 0.15, "transferLimit": 300_000, "costBps": 6,
        },
    ],
    "obligations": [
        {
            "id": "MARGIN_CALL", "currency": "EUR", "amountDue": 180_000,
            "cutoff": "2026-01-15T17:00:00Z",
            "eligibleAccountIds": ["CASH_1", "BONDS_1"],
        },
        {
            "id": "SETTLEMENT", "currency": "EUR", "amountDue": 320_000,
            "cutoff": "2026-01-15T15:00:00Z",
            "eligibleAccountIds": ["CASH_1"],
        },
    ],
}

run = user.run_twin(
    module_id="collateral-liquidity",
    snapshot=snapshot,
    scenario={"stressMultiplier": 1.2},
    scale={"fundingRatePct": 4.0},
)

for a in run.result["allocations"]:
    print(a["accountId"], "→", a["obligationId"], a["amount"])
print("Shortfall:", run.result["shortfall"])
for row in run.business:
    print(row["label"], row["value"])
```

## Snapshot

| Field | Content |
|---|---|
| `asOf` | Date of the data |
| `currency` | Three-letter code. Amounts are not converted, so use one currency |
| `accounts` | 1 to 30 accounts |
| `obligations` | 1 to 30 obligations |

Each account:

| Field | Content |
|---|---|
| `id`, `currency` | Name and currency |
| `balance` | Current balance |
| `bufferReserve` | Share that has to stay in the account, from 0 to 1. Default 0 |
| `haircut` | Share of the value that does not count, from 0 to 1. Default 0 |
| `transferLimit` | Most that can be moved |
| `costBps` | Cost of using the account, in basis points |

Each obligation:

| Field | Content |
|---|---|
| `id`, `currency` | Name and currency |
| `amountDue` | Amount to fund, above 0 |
| `cutoff` | Deadline. It is stored, but does not change the allocation |
| `eligibleAccountIds` | Accounts that may fund it |

## Scenario

| Field | Content |
|---|---|
| `stressMultiplier` | Multiplies every obligation, up to 10. Default 1 |
| `annealingIterations` | Quantum-inspired mode only: 200 to 20,000. Default 4000 |
| `chunksPerObligation` | Quantum-inspired mode only: 2 to 40. Default 10 |

## Scale

Optional figures that turn the result into yearly amounts in `run.business`:

| Field | Content |
|---|---|
| `fundingRatePct` | Yearly funding rate in percent |
| `bookSize` | Size of the book |
| `annualFrequency` | How often you allocate per year |

## Results

| Field | Meaning |
|---|---|
| `result["allocations"]` | Amount from each account to each obligation |
| `result["totalCostBps"]` | Funding cost, in basis points of the funded amount |
| `result["shortfall"]` | Demand that could not be funded |
| `kpis["immobilizedCollateral"]` | Usable capacity that was not needed |
| `insights["stressSweep"]` | How much more demand the accounts can take |

The comparison is with a manual process that serves the obligations in order and takes the
first eligible account. If that process leaves part of the demand
unfunded, its cost covers less money and can look lower. In the example above, it funds only
400,000 of 600,000, so compare the shortfalls before the costs.
