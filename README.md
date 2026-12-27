<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/91/IBM_Quantum_System_One.jpg/960px-IBM_Quantum_System_One.jpg" alt="IBM Quantum System One" width="480">
  <br>
  <sub>IBM Quantum System One. Photo: <a href="https://commons.wikimedia.org/wiki/File:IBM_Quantum_System_One.jpg">OJB Quantum</a>, <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></sub>
</p>

# Quantum Lab

My hands-on work while learning quantum computing, using Qiskit locally.

## 1. Bell states (simulator)

Built all four Bell states with H, X, Z and CNOT gates and ran them on the Qiskit Aer simulator (1024 shots).

- Plain measurement can't tell Φ+ from Φ− (both give 00 and 11), or Ψ+ from Ψ− (both give 01 and 10), because the sign is a phase.
- Adding a CNOT and H before measuring decodes each state to one fixed outcome: Φ+ → 00, Φ− → 01, Ψ+ → 10, Ψ− → 11 (Qiskit bit order).

**Stack:** Python 3.14, Qiskit 2.6.2, qiskit-aer 0.18.4, VS Code notebooks.
