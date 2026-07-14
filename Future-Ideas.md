# Future Ideas & Exploratory Domains

This page collects forward-looking ideas and research directions that may be explored in future development phases.

---

## Real-Time Kernel / RTOS

- **Real-time kernel**: strict determinism for VR (guaranteed latency, no jitter)
- **Fine-grained interrupt management** and DMA for predictable I/O
- **Ultra-fast drivers**: custom minimal drivers
- **Nanosecond profiling**: ftrace, perf, advanced DMA

---

## Advanced Physics

- Cloth, fluid, and soft-body collisions
- High-performance collision engine: SIMD, GPU BVH/Octree
- GPU broad-phase → selective narrow-phase (GJK, SAT) — *narrow-phase GJK/SAT still stubbed in `physics/CollisionDetector`*
- **CUDA physics port** — ✅ done: `PhysicsGPU.cu` is now `gpu/PhysicsKernel.cu`

---

## Advanced Networking

- **Reliable UDP**: selective ack, targeted retransmissions
- **Dead reckoning**: server-side prediction of client trajectories
- **Delta compression**: send only modified components
- **Predictive netcode**: mask latency up to 200ms+
- **Advanced reconciliation**: Hermite splines instead of simple lerp
- **`NetState` component**: `last_tick` + freshness state per network entity

---

## Advanced GPU Compute

- **CUDA Shared Memory** to reduce internal kernel latency
- **Optimized memory coalescence**: profiling verification
- **Vulkan Compute** as CUDA alternative (portability) — `render/` already has base Vulkan infrastructure
- **GPUDirect RDMA**: NIC → VRAM direct (requires Quadro/Tesla + RDMA NIC)
  - Used in HPC and high-frequency trading, not yet in gaming
  - Target latency: <10µs (vs current 62µs)
  - Immediate alternative: optimize current Pinned Memory

---

## Brain-Computer Interface (BCI)

- **OpenBCI** (EEG/EMG) as exploration platform
- Real-time signal decoding → mapping to ECS components
- Biometric data becomes `ComponentID` like any other input
- No distinction between "game input" and "biometric input", all are ECS components
- Enable external dependencies (Eigen, liblsl, BrainFlow) in `bci/` xmake — ✅ done: packaged in the official xmake-repo
- **Real-time biometrics**: heart rate, facial expressions, hand/eye movements, brainwaves
- **Dynamic adaptation**: server modifies the experience based on player emotional state

---

## Advanced Rendering

- **NeRF** (Neural Radiance Fields) for photorealism
- **Spatial audio** via `audio/` module (physical sound propagation in the environment)
- **Haptic feedback** via `haptic/` module (GVS, tFUS if hardware available)

---

## AI & Trends

- **Agentic AI**: autonomous agents that solve tasks end-to-end
- **Physical AI**: AI that understands and acts in the physical world
- **Green Computing / SLM**: energy-efficient Small Language Models
- **Practical quantum computing**: exploitable algorithms outside the lab
- **Security / Confidential computing**: mathematical proofs of security

---

## Advanced Memory Management

- **Slab Allocator (`kmem_cache`)**: for session management (frequent alloc/free), not for ring buffers (breaks zero-copy)
  - Mentioned in original discussion to avoid fragmentation
  - **Discovered problem**: breaks zero-copy because objects are non-contiguous → impossible to mmap
  - **Legitimate use case**: Session Management (frequent alloc/free of `lpl_session` structs)
  - **Conclusion**: keep static array for Ring Buffer (optimal), kmem_cache only for sessions
- **State compression** for network serialization (bitpacking, varint)
- **Memory pooling** via `memory/` module for temporary components

---

## Build System Improvements — ✅ all shipped

- **xmake kernel targets** — ✅ done: `kmod-build/install/uninstall/logs/clean`
- **Decouple GPU/Vulkan** — ✅ done: `--cuda` and `--renderer` are independent options (Allow to enable GPU compute for headless server)
- **Auto socket fallback** — ✅ done: server tries `/dev/lpl0`, falls back to a UDP socket

---

## Session Management

- **Slab allocator** for client session structs
- IP:Port lookup with **RCU** (Read-Copy-Update, not spinlock)
- Per-session stats: packet count, latency, jitter
- Client whitelist/blacklist

---

## Open Questions

- Definitive GPU API choice: CUDA vs Vulkan Compute (portability vs performance)
- Minimalist kernel architecture vs full RTOS
- ComponentID encoding: endianness, padding, corrupted packet validation
- Final reconciliation strategy: smoothing vs teleport vs splines

---

← [[Roadmap]] | **Next**: [[Scientific Contributions|Scientific-Contributions]] →
