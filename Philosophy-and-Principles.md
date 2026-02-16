# Philosophy & Principles

The design of LplPlugin is guided by a strict set of principles that inform every architectural decision.

| Principle | Description |
|-----------|-------------|
| **Absolute Performance** | "Close to Metal" — zero unnecessary abstraction, native C/C++ |
| **Data-Oriented Design** | SoA (Structure of Arrays), memory coalescence, cache-friendly |
| **Zero-Copy** | Eliminate CPU↔RAM↔GPU copies at every stage of the pipeline |
| **Server-Authoritative** | The server is the single source of truth; the client predicts locally |
| **Open Source** | Reproducibility, community impact, scientific publications |
| **Measure Before Optimizing** | Empirical performance data before any added complexity |
| **Simplicity > Complexity** | Static array > complex slab allocator when metrics confirm it |

---

← [[Vision & Objectives|Vision-and-Objectives]] | **Next**: [[Architecture]] →
