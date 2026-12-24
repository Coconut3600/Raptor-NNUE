# Raptor — Spanish Checkers Engine (C++20)

<p align="center">
  <strong>English</strong> &nbsp;|&nbsp; <a href="README_ES.md">Español</a>
</p>

> **Project Status:** *Active Development & Verification Phase* — The engine, NNUE model, DTM endgame tablebases, GUI, and CheckerBoard DLLs are operational and currently undergoing extensive competitive testing. **Source code and binaries will be published once verification is complete.**

**Raptor** is a native 64-bit **Spanish Checkers (Damas Clásicas)** engine written in **C++20**, combining original combinatorial geometry of the 32-square board, modern parallel search and NNUE evaluation, and 100% mathematically verified **DTM (Distance to Mate)** endgame tablebases. It is available in three variants: **SIMP**, **KOM**, and **KXM** — where **KOM** and **KXM** are more advanced than **SIMP**, featuring a stronger NNUE and improvements drawn from recent Stockfish discoveries adapted for Spanish Checkers.

---

## Design Philosophy & Technical Foundations

Raptor is built on three core pillars:

1. **Original Combinatorial & Geometric Analysis (14-Frame vs. 18-Core):**  
   Developed from first-principles combinatorial study of the 32-square Spanish Checkers board. By partitioning the board into an outer 14-square frame (`OUTER_FRAME_MASK`) and an inner 18-square core (`INNER_CORE_MASK`), Raptor models central congestion, diagonal control from the outer frame, and tactical multi-capture extensions natively through bitmasks.
2. **Modern Open-Source Search & NNUE (Inspired by Stockfish):**  
   Adapts proven open-source concepts from **Stockfish**—including Lazy SMP, Negamax PVS, IIR, RFP, LMP, phase-differentiated LMR, History Gravity, and quantized `int16` NNUE evaluation—recalibrated specifically for the tactical and flying-king dynamics of Spanish Checkers.
3. **Pragmatic Tactical Search & Adaptation (Inspired by David Kittinger & Floyd Mayweather Jr.):**  
   Draws inspiration from the classic work of chess programming pioneer **David Kittinger**, emphasizing sharp tactical extensions, practical time management, and active, fighting play, paired with an **adaptive ring-IQ approach inspired by boxer Floyd Mayweather Jr.**—reading the opponent's rhythm and adjusting mid-bout rather than relying on a single rigid script.

---

## Engine Variants (SIMP, KOM, KXM)

- **Raptor SIMP:** Stable baseline build.
- **Raptor KOM:** More advanced build than SIMP, with a stronger NNUE and Stockfish-inspired refinements adapted for Spanish Checkers.
- **Raptor KXM:** More advanced multithreaded build than SIMP, sharing the upgraded NNUE and Stockfish-inspired refinements adapted for Spanish Checkers.

---

## Completed Features

- **Core C++20 Bitboard Engine:** Full compliance with official Spanish Checkers rules, including **Quantity Rule** (*Ley de Cantidad*), **Quality Rule** (*Ley de Calidad*), and **Flying Kings** (*Damas Voladoras*).
- **Persistent Lazy SMP Multithreading:** Lock-free thread pool (up to 64 threads, zero thread creation/destruction overhead per ply) paired with a **256 MB lockless Transposition Table** using *XOR Hashing*.
- **Modern Search Architecture:** Negamax PVS with aspiration windows, *Internal Iterative Reduction* (IIR), *Reverse Futility Pruning* (RFP), *Late Move Pruning* (LMP), *History Gravity*, *Killer/Countermoves*, and differentiated *Late Move Reductions* (LMR) for pawn vs. flying-king phases.
- **Custom Combinatorial Board Geometry (14-Frame vs. 18-Core):** Bitmask evaluation (`OUTER_FRAME_MASK` / `INNER_CORE_MASK`) modeling inner-core congestion, diagonal control from the outer frame, and tactical extensions on congested multi-captures.
- **Native DTM Endgame Tablebases (Plug & Play, 0–6 Pieces):**  
  - 100% mathematically verified **Distance to Mate (DTM)** format (`RAPTMDTM`, 1 byte per state with `SHA-256` integrity checks) using exact combinatorial ranking (`wm → wk → bm → bk`, base 7).
  - Guarantees shortest-path winning conversions (avoiding accidental 40-move draws) and maximum resistance in lost endgames.
  - **Dynamic Auto-Adaptation:** Automatically detects and loads whichever `tb2.dtm`–`tb6.dtm` files are present at startup (playing seamlessly with 0 bases, partial sets like TB2–TB5, or full TB2–TB6 without recompilation).
- **7 Engine Profiles (`M1` – `M7`):** Six calibrated classical evaluation profiles (`M1`–`M6`) plus **`M7 - NNUE`**.
- **NNUE Network (`128 → 128 → 1`):** Quantized `int16` architecture (`QA = 255`, `QB = 64`, `SCALE = 400`, ~33 KB) trained in PyTorch (CUDA) on **1,410,153 quiet positions** generated from 20,000 self-play games.
- **GUI & CheckerBoard Integration:** Custom Python/Tkinter interface with testing Arena (`raptor5.py` / `raptor_px.py`) and native x64 DLLs (`Raptor_CB_x64.dll`) running inside **CheckerBoard**.

---

## Pending Verification Before Public Release

- [ ] **Long-Run Stability & Rule Audits:** Deep verification across edge-case tactical positions, repetition loops, and draw rules (cross-checking games with [Verifikator](https://github.com/Coconut3600/Verifikator)).
- [ ] **Multi-Core & Time-Control Stress Tests:** Extended matches in CheckerBoard under blitz and tournament time controls (`SIMP`, `KOM`, and `KXM` profiles, `M7 - NNUE` vs. `M1`–`M6`, and external engines).
- [ ] **NNUE Evaluation Speed & v2 Dataset:** Benchmarking nodes-per-second (kN/s) optimizations (AVX2 / incremental accumulator) and evaluating a second-generation NNUE trained at deeper search plies.
- [ ] **Code Cleanup & Release Packaging:** Final documentation and release of source files and precompiled Windows x64 binaries.

---

## Graphical User Interface (GUI)

<p align="center">
  <img src="raptor_gui.png" alt="Raptor Graphical User Interface" width="760">
</p>

## Related Projects by [@Coconut3600](https://github.com/Coconut3600)

- **[BB-Zero](https://github.com/Coconut3600/BB-Zero)** — AlphaZero-style Spanish Checkers engine trained from scratch[cite: p13n-topic-1].
- **[Verifikator](https://github.com/Coconut3600/Verifikator)** — Legality and game-record verifier for Spanish Checkers (*Damas Clásicas*).
