# Roadmap

## Phase 1: Foundations — ✅ COMPLETED

- [x] ECS + kernel Ring Buffer proof of concept
- [x] Basic CUDA kernel (gravity + semi-implicit Euler)
- [x] Pinned Memory (zero-copy CPU↔GPU)
- [x] Race conditions resolved (atomics, double buffering, sparse set)
- [x] Kernel module (LKM) with direct packet injection
- [x] Dynamic packets (`[EntityID][CompID][Data]...`)
- [x] Generic component dispatcher
- [x] Validation: **62.55µs latency, 0% loss, 495 pkt/s**

---

## Phase 2: Simulation & Network — 🔄 IN PROGRESS

- [x] Complete authoritative server (main.cpp, UDP, SystemScheduler)
- [x] 3D OpenGL client with client-side prediction
- [x] EntityRegistry (sparse set + generational IDs)
- [x] SystemScheduler (DAG, component conflict analysis)
- [x] Global double buffering (WorldPartition + Partition)
- [x] Octree memory optimization (std::allocator + reserve)
- [x] Empty chunk garbage collection (inline GC, `FlatAtomicsHashMap::remove()`)
- [x] ThreadPool for SystemScheduler (Fork-Join pattern, parallel stages)
- [x] Unified Network class (`Network.hpp`) replacing NetworkDispatch + raw sockets
- [x] Bidirectional kernel module (TX ring buffer + kernel thread + ioctl wake)
- [ ] SIMD Physics (AVX/SSE vectorization for `PhysicsTick`)
- [ ] Dirty List (migration optimization: check only moving entities)
- [x] Active/dormant entity system (sleeping) to save computation
- [x] Real Octree integration (broadphase collision pairs generation)
- [ ] Advanced client prediction (Hermite splines instead of lerp, progressive correction)
- [ ] Tests with simulated network latency (50-200ms)
- [ ] Anti-tunneling: raycast across chunks to detect fast entity tunneling
- [ ] Chunk activation/deactivation (`_active` flag): selective spatial update

**Success criteria**: 1000+ stable entities at 60Hz with CPU physics (SIMD + Sleeping) and client prediction validated with 50-200ms simulated latency.

---

## Phase 3: Massive Simulation — 📋 PLANNED

- [x] Broadphase collision via octree + adaptive brute-force N² (GPU BVH if possible)
- [x] Narrow-phase AABB (GJK, simplified SAT, minimum penetration axis)
- [x] Collision resolution: impulse-based + positional correction (4 solver iterations)
- [ ] Benchmark: 100k+ entities @ 60 FPS stable
- [ ] GPU streaming with CUDA streams (concurrent kernel execution)
- [ ] State compression (delta, bitpacking)
- [ ] Session management (auth, per-client stats, RCU)
- [ ] Server Meshing (spatial sharding, chunk migration between servers)
- [ ] Inter-server ghosting: migrated entities remain readable on the old server during transition
- [ ] TTL for unloaded chunks: time in RAM before serialization (5-30s?)
- [ ] Fast binary serialization format for `offloadChunk()`
- [ ] Dynamic load balancing
- [ ] NUMA-aware allocators (if multi-socket server)

**Success criteria**: 100k+ entities maintained @ 60 FPS stable.

---

## Phase 4: Total Immersion & BCI — 🔮 IN PROGRESS

- [x] OpenBCI Cyton driver — 8-channel, 250 Hz, USB serial, lock-free ring buffer
- [x] Per-channel FFT with Hann window (256 pts) — PSD per channel
- [x] `SignalMetrics` — Schumacher $R(t)$, sliding RMS, baseline calibration (12 unit tests ✅)
- [x] `RiemannianGeometry` — $\delta_R$ affine-invariant, $D_M$ Mahalanobis, Jacobi decomposition (12 unit tests ✅)
- [x] `NeuralMetrics` — normalised struct `from_state()`, `muscle_alert` threshold
- [ ] Auto-calibration phase (30s rest → compute `baseline_R`)
- [ ] Visual feedback loop conditioned on `NeuralMetrics` (reduce stimulus when `muscle_alert` is set)
- [ ] Neural signal mapping (motor imagery decoding) → ECS components
- [ ] NeRF / photorealistic rendering
- [ ] Haptic feedback
- [ ] Spatial audio (physical sound propagation)
- [ ] Custom RTOS for strict determinism
- [ ] GPUDirect RDMA (NIC → VRAM direct, if hardware available)

**Success criteria**: Functional FullDive prototype with closed-loop BCI adaptation.

---

← [[Executables]] | **Next**: [[Future Ideas|Future-Ideas]] →
