# Quantum Crew Scheduling — QubiTO Quantum Hackathon 2026 (1st Place, Accenture Challenge)

**Team Nvictusn't:** Ariele Mairani, Manuel Esparcia Cantos, Enrique Anguiano Vara, Jaime Bielza Poza  
**Event:** QubiTO Quantum Hackathon 2026 — Politecnico di Torino (December 11–13, 2026)  
**Challenge:** Accenture Track (*Crew Scheduling: Cost-driven Quantum Optimization*)

> **Note:** Source code and implementation details are withheld in accordance with hackathon and sponsor intellectual property guidelines. Our presentation deck is available in [`slides.pdf`](./slides.pdf).

---

## Overview

In railway operations, daily crew scheduling requires covering every scheduled service on a timetable using the minimum number of staff, ensuring operational continuity and that every worker starts and finishes their shift at their home station. Because valid multi-route schedules grow combinatorially with network size, the problem is **NP-hard**, and standard one-qubit-per-variable quantum encodings require thousands of qubits beyond current hardware limits.

During the 30-hour hackathon, our team developed an end-to-end hybrid classical-quantum pipeline that compresses the problem into **4 to 12 qubits**, achieves optimal crew counts across official benchmarks, and executes on real superconducting quantum hardware.

---

## High-Level Approach

* **Exact Classical Preprocessing:** Reduced the timetable into a compact set-cover representation while strictly preserving mathematical optimality.
* **Qubit-Efficient Quantum Optimization (PB-PCE):** Applied Progressive Binarization – Pauli Correlation Encoding (PB-PCE) alongside variational optimization to solve instances of up to ~7,000 candidate schedules using at most 12 qubits, without classical post-processing or heuristic repair.
* **Hardware-Native Execution:** Compiled circuits directly to native gate sets and star-topology connectivity to run on **Lagrange** (Politecnico di Torino's 5-qubit IQM Spark quantum processor) with zero SWAP overhead.

---

## Results

All outputs were validated by Accenture's automatic verification suite (`judge.py`) for format, 100% route coverage, station/time continuity, and home-station return.

| Instance | Routes | Stations | Qubits Used | Crew Count (N) | Status |
| :--- | :---: | :---: | :--- | :---: | :---: |
| **`small`** | 15 | 4 | **4** | **5** (Optimal) | `VALID` |
| **`mediumA`** | 60 | 6 | **9** | **16** (Optimal) | `VALID` |
| **`mediumB`** | 57 | 9 | **9** | **10** (Optimal) | `VALID` |
| **`large`** | 197 | 18 | **12** | **44** | `VALID` |

---

## References

* J. Padín-Martínez et al., *"Progressive Binarization - Pauli Correlation Encoding: a Continuation Method for Constrained Optimization"*, [arXiv:2602.17479](https://arxiv.org/abs/2602.17479) (2026).
* M. Sciorilli et al., *"Towards large-scale quantum optimization solvers with few qubits"*, *Nature Communications* **16**, 476 (2025).
