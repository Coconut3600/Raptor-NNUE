# Raptor — Spanish Checkers Engine (C++20)

<p align="center">
  <strong>English</strong> &nbsp;|&nbsp; <a href="README_ES.md">Español</a>
</p>

> **Project Status:** *Active Testing & Verification Phase* — The engine, NNUE models, DTM endgame tablebases, GUI, and CheckerBoard DLLs are operational and undergoing competitive testing. **Once testing and verification are complete, the compiled program and binaries will be released.**

**Raptor** is a native 64-bit **Spanish Checkers (Damas Clásicas)** engine written in **C++20**, combining original combinatorial geometry of the 32-square board, modern search and NNUE evaluation, and 100% mathematically verified **DTM (Distance to Mate)** endgame tablebases.

---

## Design Philosophy & Technical Foundations

Raptor is built on three core pillars (shared across all variants):

1. **Original Combinatorial & Geometric Analysis (14-Frame vs. 18-Core):**  
   Developed from first-principles combinatorial study of the 32-square Spanish Checkers board. By partitioning the board into an outer 14-square frame (`OUTER_FRAME_MASK`) and an inner 18-square core (`INNER_CORE_MASK`), Raptor models central congestion, diagonal control, and tactical multi-capture extensions natively through bitmasks.
2. **Modern Search & NNUE (Adapted from Stockfish):**  
   Draws on proven concepts from **Stockfish**—including Negamax PVS, IIR, RFP, LMP, phase-differentiated LMR, History Gravity, Lazy SMP, and quantized `int16` NNUE evaluation. These techniques are **not simply copied as-is**; they are carefully adapted and recalibrated for the forced captures and flying-king dynamics of Spanish Checkers.
3. **Pragmatic Tactical Search & Adaptation (Inspired by David Kittinger & Floyd Mayweather Jr.):**  
   Combines the sharp tactical extensions, practical time management, and fighting style inspired by chess programming pioneer **David Kittinger** with an **adaptive ring-IQ approach inspired by boxer Floyd Mayweather Jr.**—continuously adjusting as the position evolves.

---

## Engine Variants (SIMP, KOM, KXM)

All three variants share the same core foundations above, evolving in strength and capabilities:

- **Raptor SIMP:** The baseline build, powered by Raptor's original (first-generation) NNUE.
- **Raptor KOM:** Built on SIMP, upgraded with a **newer, stronger NNUE** plus improvements from recent **Stockfish** releases—specifically adapted for classical Spanish Checkers rather than copied verbatim.
- **Raptor KXM:** Built on KOM, adding **Lazy SMP** multithreading so the engine can search across multiple CPU threads simultaneously.

---

## Key Features

- **Core C++20 Bitboard Engine:** Full compliance with official Spanish Checkers rules, including **Quantity Rule** (*Ley de Cantidad*), **Quality Rule** (*Ley de Calidad*), and **Flying Kings** (*Damas Voladoras*).
- **Modern Search & Multithreading:** Negamax PVS with aspiration windows, IIR, RFP, LMP, History Gravity, Killer/Countermoves, and phase-differentiated LMR. In **KXM**, a persistent lock-free **Lazy SMP** thread pool (up to 64 threads) pairs with a **256 MB lockless Transposition Table** (*XOR Hashing*).
- **Native DTM Endgame Tablebases (Plug & Play, 0–6 Pieces):**  
  - 100% mathematically verified **Distance to Mate (DTM)** format (`RAPTMDTM`, 1 byte per state with `SHA-256` integrity checks).
  - Guarantees shortest-path winning conversions (avoiding accidental 40-move draws) and maximum resistance in lost endgames.
  - **Dynamic Auto-Adaptation:** Automatically detects and loads whichever `tb2.dtm`–`tb6.dtm` files are present at startup (0 bases, partial sets, or full TB2–TB6).
- **NNUE Evaluation & Classical Profiles:** Quantized `int16` NNUE architecture (`128 → 128 → 1`) alongside calibrated classical evaluation profiles (`M1`–`M6`).
- **GUI & CheckerBoard Integration:** Custom Python/Tkinter interface with testing Arena (`raptor5.py` / `raptor_px.py`) and native x64 DLLs (`Raptor_CB_x64.dll`) for **CheckerBoard**.

---

## Pending Verification Before Public Release

- [ ] **Long-Run Stability & Rule Audits:** Deep verification across edge-case tactical positions, repetition loops, and draw rules (cross-checking games with [Verifikator](https://github.com/Coconut3600/Verifikator)).
- [ ] **Multi-Core & Time-Control Stress Tests:** Extended matches in CheckerBoard across `SIMP`, `KOM`, and `KXM` under blitz and tournament time controls.
- [ ] **Final Release Packaging:** Documentation and release of the compiled Windows x64 program and CheckerBoard DLLs.

---

## Graphical User Interface (GUI)

<p align="center">
  <img src="raptor_gui.png" alt="Raptor Graphical User Interface" width="760">
</p>

## Related Projects by [@Coconut3600](https://github.com/Coconut3600)
