# Portfolio risk

The `risk-scenario` module estimates value at risk (VaR) and conditional value at risk
(CVaR), and shows which positions cause the largest losses. It supports decisions and is not
a certified regulatory calculation.

## Example with your own data

```python
import random

# Replace this with your own daily returns, from oldest to newest.
rng = random.Random(1)
returns = {
    "STOCK_A": [rng.gauss(0.0003, 0.014) for _ in range(250)],
    "BOND_B": [rng.gauss(0.0001, 0.004) for _ in range(250)],
}

snapshot = {
    "asOf": "2026-01-15",
    "currency": "EUR",
    "positions": [
        {"symbol": "STOCK_A", "quantity": 500, "price": 100.0, "currency": "EUR"},
        {"symbol": "BOND_B", "quantity": 800, "price": 98.0, "currency": "EUR"},
    ],
    "returns": returns,
}

run = user.run_twin(
    module_id="risk-scenario",
    snapshot=snapshot,
    scenario={"horizonDays": 10, "confidenceLevel": 0.99},
)

print("VaR:", run.result["var"])
print("CVaR:", run.result["cvar"])
print("95% interval of the VaR:", run.result["varConfidenceInterval95"])
for entry in run.result["componentRisk"]:
    print(entry["symbol"], f"{entry['sharePct']:.1f}%")
```

## Snapshot

| Field | Content |
|---|---|
| `asOf` | Date of the data |
| `currency` | Three-letter code |
| `positions` | 1 to 50 positions with `symbol`, `quantity`, `price` and `currency` |
| `returns` | For each symbol, its daily returns from oldest to newest. 0.01 means 1% |

- Every position must have the currency of the snapshot.
- Every symbol needs the same number of returns, and at least 30.

## Scenario

| Field | Content |
|---|---|
| `horizonDays` | **Required** with your own data. 1 to 252 days |
| `confidenceLevel` | **Required** with your own data. Between 0.5 and 1, for example 0.99 |
| `method` | `"historical"` (default) or `"monte-carlo"` |
| `numScenarios` | 200 to 5000. Default 2000 |
| `shocks` | Return added for each symbol, for example `{"STOCK_A": -0.1}` |

The historical method uses the returns that you provide and does not invent more. With few
observations, the estimate for a high confidence level is rough. The interval in
`varConfidenceInterval95` shows how rough.

## Results

| Field | Meaning |
|---|---|
| `result["var"]` | Loss that is not exceeded at the confidence level |
| `result["cvar"]` | Average loss beyond the VaR |
| `result["componentRisk"]` | Share of each position in the largest losses |
| `kpis["referenceVar"]` | VaR from the standard formula for normal distributions |

The comparison is with that formula. A large difference suggests that the returns are not
normally distributed. It does not mean that one of the numbers is better.
