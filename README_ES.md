# Raptor NNUE — Motor de Damas Clásicas (C++20)

<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <strong>Español</strong>
</p>

> **Estado del Proyecto:** *Fase de Pruebas y Verificación* — El motor, la red neuronal NNUE, la interfaz gráfica y la DLL para CheckerBoard ya están operativos y se encuentran en etapa de verificación intensiva. **El código fuente y los binarios se publicarán una vez concluidas estas pruebas.**

**Raptor** es un motor de **Damas Clásicas (Damas Españolas)** nativo de 64 bits escrito en **C++20**, que combina algoritmos modernos de búsqueda paralela inspirados en motores de ajedrez de élite, análisis combinatorio propio del tablero de 32 casillas y evaluación mediante red neuronal **NNUE**.

---

## Características Implementadas

* **Núcleo Bitboard en C++20:** Implementación completa del reglamento oficial de Damas Clásicas: **Ley de Cantidad**, **Ley de Calidad** y **Damas Voladoras**.
* **Multiprocesamiento Lazy SMP Persistente:** Pool de hilos persistente (hasta 64 hilos, sin costo de creación/destrucción por ply) y Tabla de Transposición *lockless* de **256 MB** con *XOR Hashing*.
* **Búsqueda Moderna:** Negamax PVS con ventanas de aspiración, *Internal Iterative Reduction* (IIR), *Reverse Futility Pruning* (RFP), *Late Move Pruning* (LMP), *History Gravity*, *Killers/Countermoves* y *Late Move Reductions* (LMR) diferenciadas para fase de peones y damas voladoras.
* **Análisis Combinatorio Propio (Marco 14 vs. Interior 18):** Máscaras geométricas (`OUTER_FRAME_MASK` / `INNER_CORE_MASK`) para evaluar congestión del núcleo interior, control de diagonales desde el marco exterior y extensiones tácticas en capturas múltiples congestionadas.
* **Bases de Finales Nativas (2–5 piezas):** Consulta WDL en memoria mediante compresión de rangos combinatorios.
* **7 Perfiles de Motor (`M1` – `M7`):** Seis evaluaciones clásicas calibradas (`M1`–`M6`) más el perfil neuronal **`M7 - NNUE`**.
* **Red Neuronal NNUE (`128 → 128 → 1`):** Cuantizada en `int16` (`QA = 255`, `QB = 64`, `SCALE = 400`, ~33 KB), entrenada en PyTorch (CUDA) sobre **1,410,153 posiciones tranquilas** generadas en 20,000 partidas de autojuego.
* **Interfaz Propia y CheckerBoard:** GUI y Arena en Python/Tkinter (`raptor5.py`) y DLL nativa x64 (`Raptor_NNUE_CB_x64.dll`) integrada en **CheckerBoard**.

---

## Pendiente de Verificación Antes de la Publicación

* [ ] **Auditoría de Reglas y Estabilidad:** Pruebas exhaustivas en posiciones tácticas límite, repeticiones y reglas de tablas (validando partidas con [Verifikator](https://github.com/Coconut3600/Verifikator)).
* [ ] **Pruebas de Estrés Multihilo y Controles de Tiempo:** Duelos largos en CheckerBoard a ritmos rápidos y de torneo (`M7 - NNUE` frente a `M1`–`M6` y otros motores).
* [ ] **Optimización de Velocidad NNUE y Generación v2:** Medición de nodos por segundo (kN/s) con vectorización AVX2 / acumulador incremental y entrenamiento de una red v2 a mayor profundidad.
* [ ] **Limpieza y Empaquetado Final:** Publicación del código fuente completo y binarios compilados para Windows x64.

---

## Interfaz Gráfica de Usuario (GUI)

<p align="center">
  <img src="raptor_gui.png" alt="Interfaz Gráfica de Usuario de Raptor NNUE" width="760">
</p>

## Proyectos Relacionados de [@Coconut3600](https://github.com/Coconut3600)

* **[BB-Zero](https://github.com/Coconut3600/BB-Zero)** — Motor de Damas Clásicas estilo AlphaZero entrenado desde cero.
* **[Verifikator](https://github.com/Coconut3600/Verifikator)** — Verificador de legalidad de posiciones, jugadas y bases de partidas de Damas Clásicas.
