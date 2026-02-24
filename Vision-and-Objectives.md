# Vision & Objectives

## Research Mission

**LplPlugin** is a modular, deterministic simulation engine designed as an **experimental research platform for FullDive Virtual Reality** — the convergence point between ultra-low latency computing, closed-loop Brain-Computer Interfaces, and real-time embodiment in virtual environments.

The project investigates three fundamental research axes:

1. **Deterministic Ultra-Low Latency Computing** — Achieving sub-millisecond tick-to-render latency through zero-copy kernel-level networking, lock-free data structures, and GPU-accelerated physics.
2. **Massive Real-Time Simulation** — Maintaining 60 Hz stability with 100K+ entities via SoA memory layouts, spatial partitioning (Morton codes, dynamic octrees), and heterogeneous CPU/GPU execution.
3. **Closed-Loop Neurofeedback Integration** — Bridging Brain-Computer Interfaces (EEG/EMG, OpenBCI) with the simulation engine through Lab Streaming Layer (LSL) synchronization, enabling real-time neural state → virtual embodiment mapping.

## Scientific Context

Current game engines (Unity, Unreal) introduce dozens of abstraction layers, each adding latency. For immersive neuro-VR, where the sensorimotor loop must be < 20ms end-to-end, this is unacceptable. LplPlugin eliminates unnecessary abstractions by starting from the Linux kernel (custom kernel module for UDP zero-copy) all the way to the GPU (CUDA physics), providing a transparent, measurable, and benchmarkable pipeline.

The BCI integration (via the `plugins/bci` module) implements neurofeedback metrics derived from the state of the art:
- **EEG Signal Stability** (Sollfrank et al., 2016) — Riemannian geometry-based distance metrics for classifier confidence assessment.
- **Muscular Relaxation State** (Schumacher et al., 2015) — High-frequency spectral analysis (40-70 Hz) for EMG artifact detection.

These metrics are designed to be compatible with the **OpenViBE** ecosystem and the **SEAMLESS** research team's paradigms at Inria.

## Plugin Architecture

The engine follows a strict **core + plugins** architecture:
- **Core** (`engine/`, `shared/`, `kernel/`): Deterministic, tick-based simulation engine. No BCI dependencies. Pure C++20 + CUDA.
- **Plugins** (`plugins/`): Experimental modules that attach to the core engine. Each plugin is an independent research vector.
  - `plugins/bci/` — EEG/EMG signal processing, Riemannian geometry, neurofeedback metrics.
  - *(Future)* `plugins/haptics/` — Tactile and vestibular feedback integration.

### Predecessor: Flakkari

**Flakkari** was a previous project featuring a server-authoritative architecture with dynamic packets. It laid the foundations for the network protocol and data-oriented philosophy at the heart of LplPlugin.

---

**Next**: [[Philosophy & Principles|Philosophy-and-Principles]] →
