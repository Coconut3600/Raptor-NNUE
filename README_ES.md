# Raptor — Motor de Damas Españolas (C++20)

<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <strong>Español</strong>
</p>

> **Estado del Proyecto:** *Fase Activa de Desarrollo y Verificación* — El motor, el modelo NNUE, las bases de finales DTM, la interfaz gráfica (GUI) y las DLLs para CheckerBoard están operativos y actualmente en pruebas competitivas extensivas. **El código fuente y los binarios se publicarán al concluir la verificación.**

**Raptor** es un motor nativo de 64 bits para **Damas Españolas (Damas Clásicas)** escrito en **C++20**, que combina análisis combinatorio y geométrico original del tablero de 32 casillas, búsqueda paralela moderna con evaluación neuronal **NNUE**, y bases de finales **DTM (Distance to Mate)** verificadas matemáticamente al 100%. Cuenta con tres versiones: **SIMP**, **KOM** y **KXM**, donde **KOM** y **KXM** son más avanzadas que **SIMP**, con una NNUE más avanzada y muchas mejoras basadas en los nuevos descubrimientos de Stockfish adaptadas a las damas españolas.

---

## Filosofía de Diseño y Fundamentos Técnicos

Raptor está construido sobre tres pilares fundamentales:

1. **Análisis Combinatorio y Geométrico Original (Marco de 14 vs. Núcleo de 18):**  
   Desarrollado desde cero mediante estudio combinatorio del tablero de 32 casillas de las Damas Españolas. Al dividir el tablero en un marco exterior de 14 casillas (`OUTER_FRAME_MASK`) y un núcleo interior de 18 casillas (`INNER_CORE_MASK`), Raptor modela de forma nativa mediante máscaras de bits la congestión central, el control diagonal desde el marco exterior y las extensiones tácticas en multicapturas congestionadas.
2. **Búsqueda Moderna de Código Abierto y NNUE (Inspirado en Stockfish):**  
   Adapta técnicas probadas de código abierto de **Stockfish** —como Lazy SMP, Negamax PVS, IIR, RFP, LMP, LMR diferenciado por fase, History Gravity y evaluación neuronal NNUE cuantizada en `int16`—, recalibradas específicamente para la táctica y las damas voladoras de las Damas Españolas.
3. **Filosofía de Búsqueda Táctica Pragmática y Adaptación (Inspirada en David Kittinger y Floyd Mayweather Jr.):**  
   Toma inspiración de la obra clásica del pionero de la programación de ajedrez **David Kittinger**, priorizando extensiones tácticas agudas, manejo práctico del tiempo y un estilo de juego activo y combativo, junto con una técnica de adaptación inspirada en el boxeador **Floyd Mayweather Jr.** para leer el ritmo del rival y ajustar el planteamiento durante el combate.

---

## Versiones del Motor (SIMP, KOM, KXM)

- **Raptor SIMP:** Versión estable de referencia.
- **Raptor KOM:** Versión más avanzada que SIMP, con una NNUE más avanzada y mejoras basadas en los nuevos descubrimientos de Stockfish adaptadas a las damas españolas.
- **Raptor KXM:** Versión multihilo más avanzada que SIMP, con la misma NNUE más avanzada y mejoras basadas en los nuevos descubrimientos de Stockfish adaptadas a las damas españolas, aplicando también la adaptación inspirada en Floyd Mayweather Jr.

---

## Características Completadas

- **Núcleo Bitboard en C++20:** Cumplimiento total de las reglas oficiales de Damas Españolas, incluyendo **Ley de Cantidad**, **Ley de Calidad** y **Damas Voladoras**.
- **Multihilo Lazy SMP Persistente:** Pool de hilos sin bloqueos (hasta 64 hilos, sin costo de creación/destrucción por ply) junto con una **Tabla de Transposición lockless de 256 MB** con *XOR Hashing*.
- **Arquitectura de Búsqueda Moderna:** Negamax PVS con ventanas de aspiración, *Internal Iterative Reduction* (IIR), *Reverse Futility Pruning* (RFP), *Late Move Pruning* (LMP), *History Gravity*, *Killer/Countermoves* y *Late Move Reductions* (LMR) diferenciadas para fase de peones frente a fase de damas voladoras.
- **Geometría Combinatoria Propia (Marco 14 vs. Núcleo 18):** Evaluación por bitmasks (`OUTER_FRAME_MASK` / `INNER_CORE_MASK`) para congestión central, control diagonal y extensiones tácticas.
- **Bases de Finales Nativas DTM (Plug & Play, 0–6 Piezas):**  
  - Formato **Distance to Mate (DTM)** verificado matemáticamente al 100% (`RAPTMDTM`, 1 byte por estado con firma de integridad `SHA-256`) mediante indexado combinatorio exacto (`wm → wk → bm → bk`, base 7).
  - Garantiza remates por el camino más corto (evitando empates accidentales por la regla de 40 movimientos) y máxima resistencia en finales perdidos.
  - **Adaptación Automática:** Detecta y carga dinámicamente los archivos `tb2.dtm`–`tb6.dtm` que encuentre al arrancar (funcionando sin errores con 0 bases, conjuntos parciales como TB2–TB5 o hasta TB6 sin recompilar).
- **7 Perfiles de Motor (`M1` – `M7`):** Seis perfiles clásicos calibrados (`M1`–`M6`) más **`M7 - NNUE`**.
- **Red Neuronal NNUE (`128 → 128 → 1`):** Arquitectura cuantizada `int16` (`QA = 255`, `QB = 64`, `SCALE = 400`, ~33 KB) entrenada en PyTorch (CUDA) sobre **1,410,153 posiciones tranquilas** generadas a partir de 20,000 partidas de autojuego.
- **Interfaz Gráfica y CheckerBoard:** Interfaz propia en Python/Tkinter con Arena de pruebas (`raptor5.py` / `raptor_px.py`) y DLLs nativas x64 (`Raptor_CB_x64.dll`) para **CheckerBoard**.

---

## Verificación Pendiente Antes del Lanzamiento Público

- [ ] **Auditoría de Estabilidad y Reglas:** Verificación profunda en posiciones tácticas límite, bucles de repetición y reglas de tablas (cruzando partidas con [Verifikator](https://github.com/Coconut3600/Verifikator)).
- [ ] **Pruebas de Estrés Multinúcleo y Control de Tiempo:** Matches extensos en CheckerBoard en ritmos blitz y torneo (perfiles `SIMP`, `KOM` y `KXM`, `M7 - NNUE` vs. `M1`–`M6` y motores externos).
- [ ] **Velocidad de NNUE y Dataset v2:** Optimización de nodos por segundo (kN/s) con AVX2 / acumulador incremental y entrenamiento de una red NNUE de segunda generación a mayor profundidad.
- [ ] **Limpieza de Código y Empaquetado:** Documentación final y publicación del código fuente y binarios precompilados para Windows x64.

---

## Interfaz Gráfica de Usuario (GUI)

<p align="center">
  <img src="raptor_gui.png" alt="Interfaz Gráfica de Raptor" width="760">
</p>

## Proyectos Relacionados por [@Coconut3600](https://github.com/Coconut3600)

- **[BB-Zero](https://github.com/Coconut3600/BB-Zero)** — Motor de Damas Españolas estilo AlphaZero entrenado desde cero.
- **[Verifikator](https://github.com/Coconut3600/Verifikator)** — Verificador de legalidad y registros de partidas para Damas Españolas (*Damas Clásicas*).
