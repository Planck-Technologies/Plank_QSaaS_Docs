# RFQ execution

The `execution-rfq` module splits an order across the venues that sent a quote. It ranks
them by the price after fees, because the best headline price is not always the cheapest.

## Example with your own data

```python
snapshot = {
    "asOf": "2026-01-15T12:00:00Z",
    "currency": "EUR",
    "side": "buy",
    "orderSize": 10_000,
    "quotes": [
        {
            "venue": "VENUE_A", "price": 10.00, "size": 4_000, "feeBps": 35,
            "timestamp": "2026-01-15T12:00:00Z", "ttlMs": 60_000,
        },
        {
            "venue": "VENUE_B", "price": 10.02, "size": 8_000, "feeBps": 2,
            "timestamp": "2026-01-15T12:00:00Z", "ttlMs": 60_000,
        },
    ],
}

run = user.run_twin(
    module_id="execution-rfq",
    snapshot=snapshot,
    scenario={"decisionTime": "2026-01-15T12:00:30Z", "fixedVenue": "VENUE_A"},
)

for a in run.result["allocations"]:
    print(a["venue"], a["size"], a["netUnitPrice"])
print("Net cost:", run.result["netCost"])
print("Best headline price:", run.result["benchmarkNetCost"])
```

With the demo data, you can leave out the scenario. If you set `decisionTime`, use a time
within its quotes, such as `"2026-09-19T12:00:30Z"`.

## Snapshot

| Field | Content |
|---|---|
| `asOf` | Time of the data |
| `currency` | Optional. Three-letter code, used to label amounts |
| `side` | `"buy"` or `"sell"` |
| `orderSize` | Size of the order, above 0 |
| `quotes` | 1 to 100 quotes |

Each quote:

| Field | Content |
|---|---|
| `venue` | Name of the venue |
| `price` | Price per unit, before fees |
| `size` | Most that the venue offers at this price |
| `feeBps` | Fee in basis points, from 0 to 1000 |
| `timestamp` | Time of the quote |
| `ttlMs` | How long the quote is valid, in milliseconds |
| `latencyMs` | Optional. Only used to report latency |

## Scenario

| Field | Content |
|---|---|
| `decisionTime` | **Required** with your own data. Only quotes that are valid at this time are used |
| `fixedVenue` | Venue that you normally use, for a second comparison |
| `lotSize` | Quantum-inspired mode only. Default 1 |
| `annealingIterations` | Quantum-inspired mode only: 200 to 20,000. Default 3000 |

If no quote is valid at the decision time, the run has the status `failed`.

## Scale

`adv` is your average daily volume and `tradingDaysPerYear` defaults to 252. They add yearly
amounts to `run.business`.

## Results

| Field | Meaning |
|---|---|
| `result["allocations"]` | Size, price and fee for each venue |
| `result["fillRate"]` | Share of the order that was filled |
| `result["netCost"]` | Total after fees. For a sale, these are the proceeds |
| `result["benchmarkNetCost"]` | The same if venues are chosen by headline price |
| `result["shortfallBps"]` | Improvement over that, in basis points |
| `result["fixedVenueImprovementBps"]` | Improvement over your usual venue, on the volume that it can fill |

The module does not predict whether venues will honor their quotes.
