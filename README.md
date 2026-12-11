# BB84 Quantum Key Distribution with Eavesdropper Detection

Quantum Computing Virtual Internship Project (Beginner Level, Handbook Project 8 with extension)
**Author:** M.AKSHAYA SIVAGAMI, 3rd year, BE ECE, Easwari Engineering College

## Overview
This project simulates the BB84 quantum key distribution protocol using Qiskit and Python.
Alice and Bob create a shared secret key from qubits. An eavesdropper (Eve) is then added
using an intercept-resend attack, and she is detected through the Quantum Bit Error Rate (QBER).

## Quantum concepts used
- Qubits, X gate and Hadamard (H) gate
- Z basis and X basis measurement
- Measurement disturbance and the no-cloning idea
- Basis sifting, QBER, and the 11% security threshold

## Tools
Python, Qiskit 2.x, qiskit-aer (AerSimulator), NumPy, Matplotlib, Google Colab

## How to run
1. Open `BB84_QKD_Eavesdropper_Detection.ipynb` in Google Colab.
2. Click Runtime -> Run all.
Colab link: https://colab.research.google.com/drive/14H1FmfgeIyYOTP_SqYAixfFbwyvjvgFO

## Results
- No Eve: sifted keys identical, QBER = 0%, about 50% of qubits kept.
- Eve attacking every qubit: average QBER about 24% (theory: 25%), INTRUSION DETECTED.
- QBER grows roughly as 0.25 x p_eve, crossing the 11% limit near p_eve = 0.44.

(See the screenshots folder for circuit diagram and graphs.)

## Limitations
Ideal simulation with no channel noise. QBER is computed on the whole sifted key.
Error correction and privacy amplification are not implemented.

## Acknowledgement
Code was written with AI assistance (Claude, Anthropic). I have studied the code and can explain
each step. Reference: Qiskit Textbook, Quantum Key Distribution notebook.
