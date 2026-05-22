# Pointer-Driven 2D Matrix Engine & Recursive Wordsearch Backtracking Solver

This system showcases complex multi-tier heap manipulation, text grid visualization, dynamic file parsing buffers, and conditional recursive boundary exploration in standard C. The application bypasses syntactic array index brackets (`[]`) completely during grid evaluations, managing layout boundaries exclusively through explicit offset pointer arithmetic calculations.

## 📂 Repository Architecture

The processing environment consists of three sample target matrices, a skeletal structural blueprint, and a complete, production-ready parsing engine:

### 1. The Core Traversal Solver (`wordsearch.c`)
The main compilation program housing grid storage configurations, file read loops, casing transformations, and search matrices:
* **Heterogeneous Compound Primitives (`Position`):** Utilizes custom coordinates definitions (`row`, `col`) to seamlessly package target matching coordinates inside runtime telemetry maps.
* **Neighborhood Search Contractions (`scanPosition`):** Recursively evaluates grid coordinates across an $8$-way direction vector matrix (encompassing immediate horizontal, vertical, and diagonal neighbors), identifying adjacent characters without breaching allocation boundaries:
  $$\text{pos.row} + i \in [0, \text{bSize}) \quad \wedge \quad \text{pos.col} + j \in [0, \text{bSize})$$
* **Path Serialization Mapping:** Tracks dynamic match pathways on a parallel overlay grid (`finalBlock`), formatting multidimensional integer sequences algebraically so that intersection layers can be visualized sequentially:
  ```c
  *currentPos = (j + 1) * pow(10, (int)log10(*currentPos) + 1) + *currentPos;
