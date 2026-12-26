# Quantum engine

!!! note "Advanced"
    [Digital twins](client.md) are the recommended API. Results of this engine come from
    a synthetic simulation and are labeled as such. No quantum hardware is involved.

The engine is available as `user.quantum`:

```python
qasm = """
OPENQASM 2.0;
include "qelib1.inc";
qreg q[2];
creg c[2];
h q[0];
cx q[0], q[1];
measure q -> c;
"""

result = user.quantum.simulate(qasm=qasm, shots=1024)
print(result.counts)
print(result.is_synthetic, result.synthetic_disclaimer)
```

It returns [execution results](result.md) and uses [circuits](circuit.md).

::: planck_sdk.quantum.namespace.QuantumNamespace
