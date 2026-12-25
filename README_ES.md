# Raptor — Motor de Damas Españolas (C++20)

<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <strong>Español</strong>
</p>

> **Estado del Proyecto:** *Fase Activa de Pruebas y Verificación* — El motor, los modelos NNUE, las bases de finales DTM, la interfaz gráfica (GUI) y las DLLs para CheckerBoard están operativos y en pruebas competitivas. **Una vez concluidas las pruebas y la verificación, se publicará el programa compilado y los binarios.**

**Raptor** es un motor nativo de 64 bits para **Damas Españolas (Damas Clásicas)** escrito en **C++20**, que combina análisis combinatorio y geométrico original del tablero de 32 casillas, búsqueda moderna con evaluación neuronal **NNUE**, y bases de finales **DTM (Distance to Mate)** verificadas matemáticamente al 100%.

---

## Filosofía de Diseño y Fundamentos Técnicos

Raptor está construido sobre tres pilares fundamentales (compartidos por todas sus versiones):

1. **Análisis Combinatorio y Geométrico Original (Marco de 14 vs. Núcleo de 18):**  
   Desarrollado desde cero mediante estudio combinatorio del tablero de 32 casillas de las Damas Españolas. Al dividir el tablero en un marco exterior de 14 casillas (`OUTER_FRAME_MASK`) y un núcleo interior de 18 casillas (`INNER_CORE_MASK`), Raptor modela de forma nativa mediante máscaras de bits la congestión central, el control diagonal y las extensiones tácticas en multicapturas.
2. **Búsqueda Moderna y NNUE (Adaptado de Stockfish):**  
   Aprovecha conceptos probados de **Stockfish** —como Negamax PVS, IIR, RFP, LMP, LMR diferenciado por fase, History Gravity, Lazy SMP y evaluación NNUE cuantizada en `int16`—. Estas técnicas **no se copian tal cual**; se adaptan y recalibran cuidadosamente para las capturas obligatorias y la dinámica de las damas voladoras en las Damas Españolas.
3. **Búsqueda Táctica Pragmática y Adaptación (Inspirada en David Kittinger y Floyd Mayweather Jr.):**  
   Combina las extensiones tácticas agudas, el manejo práctico del tiempo y el estilo combativo inspirados en el pionero **David Kittinger**, con un enfoque de **adaptación inspirado en el boxeador Floyd Mayweather Jr.** para hacer ajustes conforme evoluciona la posición.

---

## Versiones del Motor (SIMP, KOM, KXM)

Las tres versiones comparten los mismos fundamentos anteriores y evolucionan en fuerza y capacidades:

- **Raptor SIMP:** Versión base, impulsada por la NNUE original (primera generación) de Raptor.
- **Raptor KOM:** Construida sobre SIMP, actualizada con una **NNUE nueva y más fuerte**, además de mejoras recientes de **Stockfish** adaptadas específicamente a las damas clásicas (no solo copiadas).
- **Raptor KXM:** Construida sobre KOM, añadiendo multihilo **Lazy SMP** para que el motor pueda buscar utilizando varios hilos del procesador al mismo tiempo.

---

## Características Principales

- **Núcleo Bitboard en C++20:** Cumplimiento total de las reglas oficiales de Damas Españolas, incluyendo **Ley de Cantidad**, **Ley de Calidad** y **Damas Voladoras**.
- **Búsqueda Moderna y Multihilo:** Negamax PVS con ventanas de aspiración, IIR, RFP, LMP, History Gravity, Killer/Countermoves y LMR diferenciado por fase. En **KXM**, un pool persistente **Lazy SMP** sin bloqueos (hasta 64 hilos) trabaja junto a una **Tabla de Transposición lockless de 256 MB** (*XOR Hashing*).
- **Bases de Finales Nativas DTM (Plug & Play, 0–6 Piezas):**  
  - Formato **Distance to Mate (DTM)** verificado matemáticamente al 100% (`RAPTMDTM`, 1 byte por estado con verificación `SHA-256`).
  - Garantiza remates por el camino más corto (evitando tablas accidentales por la regla de 40 movimientos) y máxima resistencia en finales perdidos.
  - **Adaptación Automática:** Detecta y carga dinámicamente los archivos `tb2.dtm`–`tb6.dtm` presentes al arrancar (0 bases, conjuntos parciales o TB2–TB6 completo).
- **Evaluación NNUE y Perfiles Clásicos:** Arquitectura NNUE cuantizada en `int16` (`128 → 128 → 1`) junto con perfiles clásicos calibrados (`M1`–`M6`).
- **Interfaz Gráfica y CheckerBoard:** Interfaz propia en Python/Tkinter con Arena de pruebas (`raptor5.py` / `raptor_px.py`) y DLLs nativas x64 (`Raptor_CB_x64.dll`) para **CheckerBoard**.

---

## Verificación Pendiente Antes del Lanzamiento Público

- [ ] **Auditoría de Estabilidad y Reglas:** Verificación profunda en posiciones tácticas límite, bucles de repetición y reglas de tablas (cruzando partidas con [Verifikator](https://github.com/Coconut3600/Verifikator)).
- [ ] **Pruebas de Estrés Multinúcleo y Control de Tiempo:** Matches extensos en CheckerBoard entre `SIMP`, `KOM` y `KXM` en ritmos blitz y torneo.
- [ ] **Empaquetado Final:** Documentación y publicación del programa compilado para Windows x64 y las DLLs de CheckerBoard.

---

## Interfaz Gráfica de Usuario (GUI)

<p align="center">
  <img src="raptor_gui.png" alt="Interfaz Gráfica de Raptor" width="760">
</p>

## Proyectos Relacionados por [@Coconut3600](https://github.com/Coconut3600)

- **[BB-Zero](https://github.com/Coconut3600/BB-Zero)** — Motor de Damas Españolas estilo AlphaZero entrenado desde cero.
- **[Verifikator](https://github.com/Coconut3600/Verifikator)** — Verificador de legalidad y registros de partidas para Damas Españolas (*Damas Clásicas*).
