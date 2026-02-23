# Implementation Status

## Feature Matrix

### Plugin `shared/`

| Module | Feature | Status | Notes |
|--------|---------|--------|-------|
| **lpl_protocol.h** | Structures partagées kernel↔engine↔bci | ✅ 100% | C pur, sans dépendance |
| **Math** | Vec3, Quat, BoundaryBox, CUDA | ✅ 100% | `__host__ __device__` via `LPL_HD` |

### Plugin `kernel/`

| Module | Feature | Status | Notes |
|--------|---------|--------|-------|
| **Kernel Module** | Netfilter Hook + RX/TX Ring Buffers + mmap | ✅ 100% | Bidirectional, 0% loss |
| **Protocol** | RxPacket/TxPacket + LplSharedMemory + ComponentID | ✅ 100% | C-compatible, ioctl kick TX |

### Plugin `engine/`

| Module | Feature | Status | Notes |
|--------|---------|--------|-------|
| **Network** | Transport pur (driver + socket fallback + dispatch → PacketQueue) | ✅ 100% | Header-only, tri-mode |
| **Core** | Point d'entrée unifié (composition de tous les sous-systèmes) | ✅ 100% | run() / runVariableDt() |
| **InputManager** | État inputs par entité (clavier, axes, neural) | ✅ 100% | computeMovementVelocity() partagé |
| **PacketQueue** | Queues typées thread-safe (Connect, Welcome, State, Input) | ✅ 100% | drain() par frame |
| **SessionManager** | Gestion sessions serveur (connect, broadcast) | ✅ 100% | entityId à partir de 100 |
| **Systems** | Factory functions pour systèmes ECS réutilisables | ✅ 100% | 8 systèmes (PreSwap + PostSwap) |
| **FlatAtomicsHashMap** | Lock-free, wait-free get | ✅ 100% | forEach safe |
| **Morton** | 2D/3D encoding + bias | ✅ 100% | — |
| **SpinLock** | RAII, `_mm_pause` | ✅ 100% | — |
| **PinnedAllocator** | cudaHostAlloc + fallback malloc | ✅ 100% | — |
| **EntityRegistry** | Sparse set + generational | ✅ 100% | publicId→chunk O(1) |
| **Partition (ECS)** | SoA double buffer, physics, migration | ✅ 100% | Backward iteration fixed |
| **Dynamic Octree** | Rebuild + query | ✅ 80% | Not integrated automatically in step() |
| **WorldPartition** | Chunk orchestrator GPU/CPU | ✅ 100% | Double buffer + migration |
| **PhysicsGPU** | CUDA gravity + Euler kernel | ✅ 100% | Inline stubs without nvcc |
| **SystemScheduler** | Component DAG, PreSwap/PostSwap phases | ✅ 100% | ThreadPool + Latch integrated |
| **ThreadPool** | Workers (while-loop), Task Queue, Futures | ✅ 100% | Fixed: workers loop correctly |

### Plugin `bci/`

| Module | Feature | Status | Notes |
|--------|---------|--------|-------|
| **OpenBCIDriver** | USB-serial 250 Hz, ring buffer, 8 channels | ✅ 100% | Parses `data[2 + ch×3]` for ch 0..7 |
| **OpenBCIDriver** | Per-channel FFT (Hann window, 256 pts) | ✅ 100% | PSD stored per channel |
| **OpenBCIDriver** | Concentration, alpha/beta cross-channel | ✅ 100% | EMA smoothing |
| **SignalMetrics** | `integrale()` — discrete $\int$ PSD(f) df | ✅ 100% | Upper bound clamped safely |
| **SignalMetrics** | `schumacher()` — $R(t)$ 40–70 Hz multi-channel | ✅ 100% | 12 unit tests ✅ |
| **SignalMetrics** | `sliding_window_rms()` | ✅ 100% | — |
| **SignalMetrics** | `compute_baseline()` — mean + σ | ✅ 100% | — |
| **SignalMetrics** | `hz_to_bin()` — frequency → FFT bin index | ✅ 100% | — |
| **RiemannianGeometry** | `compute_covariance()` — SPD matrix N×N | ✅ 100% | Bessel correction |
| **RiemannianGeometry** | Jacobi eigenvalue decomposition | ✅ 100% | No external dependency |
| **RiemannianGeometry** | `riemannian_distance()` — affine-invariant $\delta_R$ | ✅ 100% | 12 unit tests ✅ |
| **RiemannianGeometry** | `mahalanobis_distance()` — $D_M$ via matrix_inv | ✅ 100% | — |
| **NeuralMetrics** | `from_state()` — baseline normalisation | ✅ 100% | `muscle_alert` threshold |

### Applications `apps/`

| Executable | Feature | Status | Notes |
|------------|---------|--------|-------|
| **Authoritative Server** | Core + Systems + broadcast 60Hz | ✅ 100% | `apps/server/main.cpp` (~130 lines) |
| **3D Desktop Client** | Core + 11 Systems + BCI + OpenGL 2.1 | ✅ 95% | `apps/client/visual.cpp` (~668 lines) |
| **Android Client** | Core + Systems + OpenGL ES 2.0 + tactile | ✅ 100% | `apps/client/visual_android.cpp` |
| **Benchmark** | CPU benchmark — 10k entities, 100 frames | ✅ 100% | `-O3 -march=native` |
| **Collision** | AABB impulse + iterative solver | ✅ 90% | 4 iterations, auto wake |
| **Collision Broadphase** | Brute-force ≤32 / octree beyond | ✅ 100% | — |

### Pending

| Feature | Status | Notes |
|---------|--------|-------|
| **Server Meshing** | ⬜ 0% | Architecture ready (chunk = unit) |
| **Session Management** | ✅ 100% | SessionManager + PacketQueue + Systems (RCU planned) |
| **GPUDirect RDMA** | ⬜ 0% | Requires specific hardware |
| **Compression** | ⬜ 0% | Protocol already variable-length |
| **BCI Auto-calibration** | ⬜ 0% | 30s rest phase → baseline_R |
| **BCI Visual feedback** | ⬜ 0% | Loop conditioned on NeuralMetrics |

---

## Global Score

**BCI plugin (13 modules)**: 100% ✅ — SignalMetrics (5), RiemannianGeometry (4), OpenBCIDriver (3), NeuralMetrics (1)

**Core engine (17 modules)**: ~98% — Dynamic Octree at 80%, rest at 100%

**Applications (6)**: ~97% — Desktop client at 95%, rest at 100%

**Advanced features**: ~30% — collision ✅, sessions ✅, server meshing ⬜, GPUDirect ⬜

**Estimated weighted score**: **~93%** of functional MVP

---

← [[Performance Results|Performance-Results]] | **Next**: [[Executables]] →
