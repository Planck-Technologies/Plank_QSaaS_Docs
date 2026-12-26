# Benchmarks

This page shows how the circuit compiler and the digital twins perform, including where other
methods do better.

## Circuit compiler

The platform optimizes quantum circuits with
[Quark](https://github.com/Planck-Technologies/Quark_compiler), our open compiler. We compare
it with Qiskit 2.6.3 and pytket 2.18.6 on circuits from
[QASMBench](https://github.com/pnnl/QASMBench).

Fewer CNOT gates mean fewer errors on real devices. Fewer non-Clifford gates, such as T gates,
matter for error-corrected ones. In all tables, lower is better.

### Large circuits

| Circuit | | Before | Quark | Qiskit O2 | Qiskit O3 |
|---|---|--:|--:|--:|--:|
| `bwt_n21` | CNOTs | 174,800 | **160,400** | 169,200 | 169,200 |
| | Non-Clifford | 184,800 | **144,214** | 167,809 | 167,809 |
| | Time | | 3.3 s | **3.1 s** | 3.7 s |
| `factor247_n15` | CNOTs | 295,961 | 286,817 | **267,123** | **267,123** |
| | Non-Clifford | 365,950 | **288,596** | 289,496 | 289,496 |
| | Time | | **4.0 s** | 11.3 s | 12.6 s |
| `vqe_n24` | CNOTs | 1,538,240 | **753,965** | 1,506,824 | 1,506,824 |
| | Non-Clifford | 85,560 | **76,429** | 99,330 | 99,330 |
| | Time | | **27.8 s** | 28.6 s | 39.4 s |

The time includes reading the file. pytket did not finish any of these within 120 seconds.

### Smaller circuits

Totals for all circuits of a set that every compiler could process:

| Set | | Before | Quark | Qiskit O2 | Qiskit O3 | pytket |
|---|---|--:|--:|--:|--:|--:|
| Small, 39 circuits | CNOTs | 1,676 | 1,590 | 851 | 851 | **788** |
| | Non-Clifford | 2,393 | 1,654 | 1,232 | 1,231 | **1,186** |
| | Time | | **0.14 s** | 0.47 s | 0.47 s | 8.9 s |
| Medium, 21 circuits | CNOTs | 3,809 | 3,079 | 3,204 | 3,204 | **3,052** |
| | Non-Clifford | 4,865 | **3,383** | 3,729 | 3,729 | 3,642 |
| | Time | | **0.17 s** | 0.35 s | 0.37 s | 21.9 s |

### Strengths and weaknesses

| Circuit | Quark | Qiskit O3 | pytket |
|---|--:|--:|--:|
| Adder, 8 bits | **81** | 129 | 121 |
| Square root, 18 qubits | **508** | 898 | 832 |
| 1000 random CNOTs, 10 qubits | **37** | 912 | 786 |
| Neural network, 16 qubits | 384 | **128** | **128** |
| Fourier transform and its inverse, 8 qubits | 112 | **0** | **0** |

The numbers are CNOTs.

- Quark does well on arithmetic, on long sections of CNOTs and on large, repetitive circuits.
- Qiskit and pytket do better on small circuits with many rotations. They rewrite blocks of two
  qubits, which Quark's default settings do not. Quark has slower options for this, which are
  not measured here.

### How we measured

- Measured on 26 December 2026 with an Intel Core i9-10900KF, Python 3.12 and one thread per
  compiler. Every time is from a single run, so small differences mean little.
- Quark was measured at commit
  [`833a08e`](https://github.com/Planck-Technologies/Quark_compiler/commit/833a08e19b5fc7f4ae87f0a2ae7f3b2fc3e37e77)
  with its default settings and `decompose=True`. Its times are from a separate session on the
  same day and computer.
- Qiskit used the gates `cx`, `rz`, `sx` and `x`. pytket used `FullPeepholeOptimise`.
- "Before" is the circuit after writing it with CNOTs and single-qubit gates. A SWAP counts as
  three CNOTs.
- Qiskit and pytket can leave the qubits in a different order and report it, which saves gates.
  Quark keeps the order.
- We left out five files of the collection that use undeclared registers, and did not measure
  its set of large circuits.

## Digital twins

These results are from [Planck-Lab](https://github.com/Planck-Technologies/Planck-Lab), our
public benchmark suite. All data is **synthetic**. Your own savings depend on your data and on
your current process.

### Collateral and liquidity

Funding cost compared with a simple manual process:

| Accounts × obligations | Saving | Time | Quantum-inspired: extra cost | Quantum-inspired: time |
|---|--:|--:|--:|--:|
| 6 × 5 | 0.00% | 0.8 ms | 0.00% | 130 ms |
| 12 × 10 | 0.53% | 4.2 ms | 0.27% | 186 ms |
| 24 × 20 | 0.33% | 24 ms | 1.50% | 373 ms |
| 48 × 40 | 0.48% | 128 ms | 1.99% | 795 ms |
| 96 × 80 | 1.03% | 840 ms | 2.41% | 1,625 ms |

The default solver finds the lowest possible cost. The extra cost of the quantum-inspired mode is
relative to that. The platform currently accepts up to 30 accounts and 30 obligations, so the last
two rows only show how the method scales.

### RFQ execution

Net cost compared with choosing venues by headline price:

| Quotes | Saving | Time | Quantum-inspired: time |
|---|--:|--:|--:|
| 12 | 0.02 bps | 0.2 ms | 251 ms |
| 18 | 0.59 bps | 0.3 ms | 197 ms |
| 24 | 1.80 bps | 0.4 ms | 198 ms |
| 30 | 2.42 bps | 0.4 ms | 200 ms |
| 36 | 2.60 bps | 0.5 ms | 201 ms |

The quantum-inspired mode costs up to 0.002% more than the default solver here.

### Portfolio risk

This twin estimates a risk instead of reducing a cost, so there is no saving to report. Planck-Lab
compares its values and computing times with other methods.

### Reproduce these results

The data generators, notebooks and raw results are in the
[Planck-Lab repository](https://github.com/Planck-Technologies/Planck-Lab). The tables above use
`results/scaling_benchmark.csv`.
