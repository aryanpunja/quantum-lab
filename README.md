<img width="2048" height="1303" alt="image" src="https://github.com/user-attachments/assets/4e049db9-f739-4e29-9b2e-24aa9ce7f85d" />

# Quantum Lab

My hands-on work while learning quantum computing, using Qiskit locally.

## 1. Bell states (simulator)

Built all four Bell states with H, X, Z and CNOT gates and ran them on the Qiskit Aer simulator (1024 shots).

- Plain measurement can't tell Φ+ from Φ− (both give 00 and 11), or Ψ+ from Ψ− (both give 01 and 10), because the sign is a phase.
- Adding a CNOT and H before measuring decodes each state to one fixed outcome: Φ+ → 00, Φ− → 01, Ψ+ → 10, Ψ− → 11 (Qiskit bit order).

**Stack:** Python 3.14, Qiskit 2.6.2, qiskit-aer 0.18.4, VS Code notebooks.
