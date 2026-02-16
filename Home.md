# 🚀 LplPlugin — Zero-Copy Real-Time VR Engine

> **Goal**: Build a real **Sword Art Online (SAO)** — a FullDive VR experience where the boundary between physical and virtual worlds disappears.

LplPlugin is a high-performance, data-oriented game engine written in **C/C++20** and **CUDA**, designed from the ground up to eliminate every unnecessary abstraction layer between the **network card** and the **GPU**. The engine achieves **sub-millisecond latency** (62.55µs measured) with **zero packet loss**.

---

## ✨ Key Highlights

| Metric | Value |
|--------|-------|
| **Frame time** | 62.55 µs average |
| **Packet loss** | 0.00% (1000/1000) |
| **Throughput** | ~495 pkt/s |
| **Physics (50 entities)** | 0.055 ms/frame |
| **Core completion** | ~96% (14 modules) |
| **MVP score** | ~85% |

---

## 🏗️ Architecture at a Glance

```
UDP Packet (port 7777)
    ↓
Netfilter Hook (kernel module — NF_INET_PRE_ROUTING)
    ↓
RxRingBuffer (mmap'd LplSharedMemory, atomic head/tail)
    ↓
Network::network_consume_packets() → dispatch to WorldPartition chunks
    ↓
SystemScheduler ECS (auto DAG: RingConsume → ClientIO → Physics)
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
- **[[Modules|Modules]]** — All 15 implemented modules (Kernel, ECS, Physics, Network, Scheduler…)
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
