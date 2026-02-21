# 🚀 LplPlugin — Closed-Loop Adaptive BCI Platform

> **Goal**: Build a real **Sword Art Online (SAO)** — a FullDive VR experience where the boundary between physical and virtual worlds disappears, driven by real neural signals.

LplPlugin is a high-performance, data-oriented **closed-loop BCI platform** written in **C/C++20** and **CUDA**. It combines a Linux kernel module for zero-copy UDP ingestion, a full ECS simulation engine, and a standalone BCI plugin (OpenBCI Cyton, 8 channels) that computes scientifically-grounded neural metrics in real time — feeding back into the simulation loop.

---

## ✨ Key Highlights

| Metric | Value |
|--------|-------|
| **Frame time** | 62.55 µs average |
| **Packet loss** | 0.00% (1000/1000) |
| **Throughput** | ~495 pkt/s |
| **Physics (50 entities)** | 0.055 ms/frame |
| **BCI channels** | 8 ch / 250 Hz (OpenBCI Cyton) |
| **BCI modules** | 13 ✅ (SignalMetrics, Riemannian, Mahalanobis) |
| **Unit tests** | 24 / 24 ✅ |
| **MVP score** | ~88% |

---

## 🏗️ Architecture at a Glance

```
[OpenBCI Cyton — 8 ch / 250 Hz] ──────────────────────────────┐
    ↓ USB serial / raw parse                              [BCI Plugin]
    FFT + SignalMetrics R(t) + RiemannianGeometry δ_R + D_M
    NeuralMetrics::from_state() → ECS ComponentID::NEURAL
    ↓ ─────────────────────────────────────────────────┘

UDP Packet (port 7777)                                [Network / Kernel]
    ↓
Netfilter Hook (kernel module — NF_INET_PRE_ROUTING)
    ↓
RxRingBuffer (mmap'd LplSharedMemory, atomic head/tail)
    ↓
Network::network_consume_packets() → dispatch to WorldPartition chunks
    ↓
SystemScheduler ECS (auto DAG: RingConsume → ClientIO → Physics → Neural)
    ↓
WorldPartition::step()
    ├─ GPU path: cudaHostGetDevicePointer → CUDA kernel
    └─ CPU path: Partition::physicsTick (fallback)
    ↓
Inter-chunk migration (backward iteration + swap-and-pop)
    ↓
swapBuffers() → atomic write↔read toggle
    ↓
Network::broadcast_state() → TxRingBuffer → ioctl kick → kernel TX thread → UDP
```

---

## 📖 Wiki Contents

### Project Overview
- **[[Vision & Objectives|Vision-and-Objectives]]** — Ultimate goal, scientific ambition, motivation
- **[[Philosophy & Principles|Philosophy-and-Principles]]** — Core design principles (DOD, Zero-Copy, Server-Authoritative…)
- **[[Architecture|Architecture]]** — Zero-copy pipeline, memory layout, double buffering, client-server protocol

### Technical Reference
- **[[Tech Stack & Build|Tech-Stack-and-Build]]** — Languages, tools, prerequisites, build targets
- **[[Modules|Modules]]** — All 27 implemented modules (Kernel, ECS, Physics, Network, BCI…13 modules…)
- **[[Architectural Decisions|Architectural-Decisions]]** — 15 ADRs with rationale and benchmarks

### Status & Results
- **[[Performance Results|Performance-Results]]** — Network metrics, frame timing, CPU benchmarks, optimization results
- **[[Implementation Status|Implementation-Status]]** — Feature matrix and completion scores
- **[[Executables|Executables]]** — Engine server, benchmark tool, 3D visual client

### Planning
- **[[Roadmap|Roadmap]]** — Phases 1–4 with success criteria
- **[[Future Ideas|Future-Ideas]]** — RTOS, advanced physics, BCI, NeRF, server meshing…

### Research
- **[[Scientific Contributions|Scientific-Contributions]]** — Proposed publications, original contributions, Turing Prize path
- **[[Lessons Learned|Lessons-Learned]]** — Performance, kernel dev, architecture, methodology insights
- **[[References|References]]** — Inspirations, technologies, academic references
