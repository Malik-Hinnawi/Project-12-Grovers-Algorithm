# Grover's Algorithm Project

A Qiskit implementation of Grover's search algorithm for 2 and 3 qubits, run on a simulator and compared with classical linear search.

**Author:** Malik Al Hinnawi
**Course:** PHYS 161, Project 2b

## Overview

Grover's algorithm finds a marked item among N = 2ⁿ unsorted items using about (π/4)√N oracle queries. A classical linear search needs up to N.

All of the work is in one notebook, [Grover's Algorithm.ipynb](<Grover's Algorithm.ipynb>), in two parts:

1. **Building the algorithm:** phase oracles for every 2- and 3-qubit basis state, the diffusion operators, and the full search circuits.
2. **Classical vs. quantum:** a timing comparison on an 8-element array, and a plot of how the number of queries grows with N.

## How it works

1. **Superposition:** a Hadamard gate on each qubit gives every basis state equal amplitude.
2. **Phase oracle:** flips the sign of the marked state, using X gates around a CZ (2 qubits) or CCZ (3 qubits).
3. **Diffusion:** H gates around a phase flip of the all-zeros state, which amplifies the marked state.
4. **Repeat and measure:** steps 2 and 3 run once for 2 qubits and twice for 3 qubits, then all qubits are measured.

The diffusion circuits flip the sign of \|0…0⟩ instead of every other state. The two differ only by a global phase, so the measurement probabilities are the same.

## Getting started

You need Python 3.10 or later (the notebook uses `match` statements) and Jupyter.

```bash
pip install notebook qiskit qiskit-aer qiskit-ibm-runtime matplotlib pylatexenc
jupyter notebook "Grover's Algorithm.ipynb"
```

Run the cells from top to bottom. The notebook also runs in Google Colab, where its first cell installs the dependencies. Everything runs on the local `AerSimulator`, so no IBM Quantum account is needed.

The saved outputs were produced with Qiskit 2.6.2 and Qiskit Aer 0.18.2.

### Searching for a different state

Pass the index of the state to mark: 0–3 for 2 qubits, 0–7 for 3 qubits.

```python
qc = grover_search_3qubit(5)  # marks |101>

result = AerSimulator().run(qc, shots=1024).result()
print(result.get_counts())
```

Bitstrings follow Qiskit's ordering, with qubit 0 as the rightmost bit.

## Results

These are from the saved notebook run. Counts and timings will vary between runs.

| Search | Marked state | Iterations | Outcome |
| --- | --- | --- | --- |
| 2 qubits | \|10⟩ | 1 | Found in a single shot |
| 3 qubits | \|101⟩ | 2 | Found in 973 of 1024 shots (95.0%) |

The 3-qubit result is close to the theoretical success probability of 94.5%. For 2 qubits, one iteration finds the marked state with certainty in theory.

| Method (8 elements) | Time |
| --- | --- |
| Classical linear search | 0.00014 s |
| Simulated Grover search | 0.0067 s |

The classical search is faster here because the quantum circuit is simulated on a classical computer, and the measured time includes building the circuit and running the simulator. Grover's advantage is in the number of oracle queries, O(√N) instead of O(N), which matters for large N.

## Limitations

- The oracles are hand-written for 2 and 3 qubits; larger searches would need a general n-qubit oracle and diffuser.
- The timing comparison is a single run on one small array, so it is illustrative and not a benchmark.
- The target's index is found classically first and then used to build the oracle, so the notebook demonstrates the algorithm and is not a practical database search.
- Circuits run on an ideal simulator, without the noise of real quantum hardware.
