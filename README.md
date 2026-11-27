# Raptor NNUE — Spanish Checkers Engine (C++20)

<p align="center">
  <strong>English</strong> &nbsp;|&nbsp; <a href="README_ES.md">Español</a>
</p>

> **Project Status:** *Active Development & Verification Phase* — The engine, NNUE model, GUI, and CheckerBoard DLL are operational and currently undergoing extensive competitive testing. **Source code and binaries will be published once verification is complete.**

**Raptor** is a native 64-bit **Spanish Checkers (Damas Clásicas)** engine written in **C++20**, combining modern parallel search techniques inspired by top chess engines, custom combinatorial analysis of the 32-square board, and quantized **NNUE** neural network evaluation.

---

## Completed Features

* **Core C++20 Bitboard Engine:** Full compliance with official Spanish Checkers rules, including **Quantity Rule** (*Ley de Cantidad*), **Quality Rule** (*Ley de Calidad*), and **Flying Kings** (*Damas Voladoras*).
* **Persistent Lazy SMP Multithreading:** Lock-free thread pool (up to 64 threads, zero thread creation/destruction overhead per ply) paired with a **256 MB lockless Transposition Table** using *XOR Hashing*.
* **Modern Search Architecture:** Negamax PVS with aspiration windows, *Internal Iterative Reduction* (IIR), *Reverse Futility Pruning* (RFP), *Late Move Pruning* (LMP), *History Gravity*, *Killer/Countermoves*, and differentiated *Late Move Reductions* (LMR) for pawn vs. flying-king phases.
* **Custom Combinatorial Board Geometry (14-Frame vs. 18-Core):** Bitmask evaluation (`OUTER_FRAME_MASK` / `INNER_CORE_MASK`) modeling inner-core congestion, diagonal control from the outer frame, and tactical extensions on congested multi-captures.
* **Native Endgame Tablebases (2–5 Pieces):** In-memory WDL lookup using compressed combinatorial ranking.
* **7 Engine Profiles (`M1` – `M7`):** Six calibrated classical evaluation profiles (`M1`–`M6`) plus **`M7 - NNUE`**.
* **NNUE Network (`128 → 128 → 1`):** Quantized `int16` architecture (`QA = 255`, `QB = 64`, `SCALE = 400`, ~33 KB) trained in PyTorch (CUDA) on **1,410,153 quiet positions** generated from 20,000 self-play games.
* **GUI & CheckerBoard Integration:** Custom Python/Tkinter interface with testing Arena (`raptor5.py`) and native x64 DLL (`Raptor_NNUE_CB_x64.dll`) running inside **CheckerBoard**.

---

## Pending Verification Before Public Release

* [ ] **Long-Run Stability & Rule Audits:** Deep verification across edge-case tactical positions, repetition loops, and draw rules (cross-checking games with [Verifikator](https://github.com/Coconut3600/Verifikator)).
* [ ] **Multi-Core & Time-Control Stress Tests:** Extended matches in CheckerBoard under blitz and tournament time controls (`M7 - NNUE` vs. `M1`–`M6` and external engines).
* [ ] **NNUE Evaluation Speed & v2 Dataset:** Benchmarking nodes-per-second (kN/s) optimizations (AVX2 / incremental accumulator) and evaluating a second-generation NNUE trained at deeper search plies.
* [ ] **Code Cleanup & Release Packaging:** Final documentation and release of source files and precompiled Windows x64 binaries.

---

## Graphical User Interface (GUI)

<p align="center">
  <img src="raptor_gui.png" alt="Raptor NNUE Graphical User Interface" width="760">
</p>

## Related Projects by [@Coconut3600](https://github.com/Coconut3600)

* **[BB-Zero](https://github.com/Coconut3600/BB-Zero)** — AlphaZero-style Spanish Checkers engine trained from scratch.
* **[Verifikator](https://github.com/Coconut3600/Verifikator)** — Legality and game-record verifier for Spanish Checkers (*Damas Clásicas*).
