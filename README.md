# True Quantum Random Number Generator (QRNG) & Statistical Tester

A Qiskit-based Quantum Random Number Generator simulation that explores quantum measurement, statistical randomness testing, readout noise, and randomness extraction.

## Project Overview

This project demonstrates how quantum circuits can generate random bitstreams using superposition and measurement. It evaluates the generated bits using statistical tests, simulates asymmetric readout noise, and applies the Von Neumann extraction technique to reduce bias.

**Note:** This project uses Qiskit's `StatevectorSampler` simulator. It does not use a physical quantum processor.

## Objectives

- Generate random bitstreams using an 8-qubit quantum circuit.
- Compare quantum-generated bits with classical pseudorandom bits.
- Evaluate randomness using Shannon entropy, chi-square testing, and runs testing.
- Simulate asymmetric quantum readout noise.
- Apply Von Neumann randomness extraction.
- Demonstrate random integer and hexadecimal token generation.

## Technologies Used

- Python
- Qiskit
- Qiskit Aer
- NumPy
- SciPy
- Matplotlib
- Google Colab

## Methodology

1. Construct an 8-qubit quantum circuit.
2. Apply Hadamard gates to create equal superposition.
3. Measure the qubits over 2,048 shots.
4. Convert measurement outcomes into a 16,384-bit stream.
5. Generate a classical pseudorandom comparison stream.
6. Perform statistical randomness tests.
7. Introduce simulated asymmetric readout noise.
8. Apply Von Neumann extraction.
9. Evaluate the extracted bitstream and demonstrate token generation.

## Experimental Results

| Metric | Quantum | Extracted |
|---|---:|---:|
| Number of bits | 16,384 | 4,065 |
| Shannon entropy | 0.999837 | 0.999996 |
| Chi-square p-value | 0.054621 | 0.887743 |
| Runs test p-value | 0.246480 | 0.441923 |

The extracted bitstream achieved an entropy close to 1, with both implemented statistical tests failing to reject their respective null hypotheses at the 0.05 significance level.

## Key Concepts

- Qubits and superposition
- Hadamard gates
- Quantum measurement
- Shannon entropy
- Chi-square uniformity test
- Wald–Wolfowitz runs test
- Readout noise
- Von Neumann extractor

## Installation

```bash
pip install qiskit qiskit-aer numpy scipy matplotlib
```

## How to Run

1. Open the Jupyter Notebook in Google Colab.
2. Run the installation cell.
3. Execute the notebook cells in order.
4. Review the generated statistical results and visualizations.

## Limitations

- The implementation uses quantum circuit simulation rather than physical quantum hardware.
- Statistical tests provide evidence about selected properties, not proof of true randomness.
- The Von Neumann extractor assumes suitable independence conditions and does not guarantee cryptographic security.
- Generated hexadecimal tokens are demonstrations and should not be used as secure credentials.

## Future Scope

- Execute the circuit on real quantum hardware.
- Explore additional statistical randomness test suites.
- Investigate more advanced randomness extraction techniques.
- Study quantum entropy sources for cryptographic applications.

## Author

Developed as part of the 1M1B Quantum Computing Virtual Internship.

---

**Project:** True Quantum Random Number Generator (QRNG) & Statistical Tester  
**Category:** Quantum Information & Cryptography
