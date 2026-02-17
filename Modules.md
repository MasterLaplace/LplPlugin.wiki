# Modules

All 15 implemented modules are described below. See also [[Architectural Decisions|Architectural-Decisions]] for the rationale behind key design choices.

---

## 5.1 Linux Kernel Module — `lpl_kmod.c`

**Role**: Bidirectional zero-copy network gateway — intercepts inbound UDP packets (RX) and transmits outbound packets (TX) via shared memory ring buffers.

**RX Path (Netfilter → Userspace)**:
- **Netfilter** hook `NF_INET_PRE_ROUTING`: intercepts packets on port 7777 before routing
- Extracts UDP payload via `skb_copy_bits()` → writes an `RxPacket` (includes `src_ip`, `src_port`)
- The packet is `NF_DROP` (kernel does not forward it to the standard network stack)
- Allocation in hook context uses `GFP_ATOMIC`

**TX Path (Userspace → Network)**:
- Kernel thread `lpl_tx_worker` polls the TX ring buffer
- Sleeps on a wait queue (`tx_wq`) until woken by `ioctl(LPL_IOC_KICK_TX)`
- Sends each `TxPacket` via `kernel_sendmsg()` on a kernel UDP socket
- Zero syscall overhead from userspace — only the ioctl wake is needed

**Shared Memory** (`LplSharedMemory`):
- Mapped via `mmap()` on char device `/dev/lpl_driver`
- Allocated with `vmalloc_user()` (contiguous virtual pages, user-mappable)
- Contains:
  - `RxRingBuffer rx`: 4096 `RxPacket` slots (inbound)
  - `TxRingBuffer tx`: 4096 `TxPacket` slots (outbound)
  - Each ring uses `RingHeader` with atomic `head`/`tail` + cache-line padding

---

## 5.2 Network Protocol — `lpl_protocol.h`

**Role**: Define shared structures between the kernel module (pure C) and the userspace engine (C++).

**Compatibility**: This header must remain pure-C compatible for the Linux kernel. Userspace gets `smp_load_acquire`/`smp_store_release` macros via `__atomic` builtins.

**Key structures**:

| Structure | Description |
|-----------|-------------|
| `RingHeader` | `head` + `tail` (uint32_t) + 6×padding for cache-line alignment |
| `RxPacket` | `src_ip(4B)` + `src_port(2B)` + `length(2B)` + `data[256]` — inbound |
| `TxPacket` | `dst_ip(4B)` + `dst_port(2B)` + `length(2B)` + `data[256]` — outbound |
| `RxRingBuffer` | `RingHeader idx` + `RxPacket packets[4096]` |
| `TxRingBuffer` | `RingHeader idx` + `TxPacket packets[4096]` |
| `LplSharedMemory` | `RxRingBuffer rx` + `TxRingBuffer tx` — single mmap region |
| `ComponentID` | `TRANSFORM(1)`, `HEALTH(2)`, `VELOCITY(3)`, `MASS(4)`, `SIZE(5)`, `NEURAL(6)` |

**ioctl**: `LPL_IOC_KICK_TX` — wakes the kernel TX thread to drain the TX ring.

**Client↔Server messages (UDP direct)**:
- `MSG_CONNECT (0x10)`, `MSG_WELCOME (0x11)`, `MSG_INPUT (0x12)`, `MSG_STATE (0x13)`

---

## 5.3 Network — `Network.hpp`

**Role**: Unified networking class (header-only). Manages driver/socket initialization, packet consumption, client tracking, and state broadcasting.

**Dual-mode**:
- **Kernel driver** (default): `open("/dev/lpl_driver")` → `mmap(LplSharedMemory)` → zero-copy RX/TX via ring buffers
- **Socket fallback** (`-DLPL_USE_SOCKET`): standard `recvfrom()`/`sendto()` for development/testing without the kernel module

**Server-side API**:

| Method | Description |
|--------|-------------|
| `network_init()` | Opens driver (or creates UDP socket), maps shared memory |
| `network_consume_packets(world)` | Drains RX ring, dispatches `MSG_CONNECT`/`MSG_INPUT`/`MSG_STATE` |
| `broadcast_state(world)` | Serializes all entities → sends `MSG_STATE` to each `ClientEndpoint` via TX ring |
| `handle_connect(world, ip, port)` | Creates player entity, stores `ClientEndpoint`, sends `MSG_WELCOME` |
| `handle_input(world, entityId, dir)` | Applies velocity to entity (server-authoritative) |
| `size()` | Returns the number of connected clients |

**Client-side API**:

| Method | Description |
|--------|-------------|
| `send_connect(ip, port)` | Sends `MSG_CONNECT` to server |
| `send_input(entityId, dir)` | Sends `MSG_INPUT` with direction vector |
| `set_server_info(ip, port)` | Stores server address for outbound packets |
| `dispatch_state_update(world, ...)` | Applies received `MSG_STATE` to local world (create or update entities) |
| `get_local_entity_id()` / `is_connected()` | Connection state accessors |

**Key design**:
- `ClientEndpoint` struct: `{ip, port, entityId}` — server tracks all connected clients
- Packet dispatch uses `RxPacket.src_ip`/`src_port` for client identification
- TX path: writes `TxPacket` to TX ring → `ioctl(LPL_IOC_KICK_TX)` → kernel thread sends UDP

---

## 5.4 FlatAtomicsHashMap — `FlatAtomicsHashMap.hpp`

**Role**: Lock-free hash map specialized for world chunk storage.

**Design**:
- **Contiguous pool**: all `Partition` objects live in a contiguous array (cache-friendly)
- **64-bit atomic packed entries**: `[Morton Key (42 bits) | Pool Index (22 bits)]`
- **Max capacity**: 2²² = 4M items (limited by the 22-bit index)
- **Open addressing**: linear probing with tombstones for deletion
- **Slot recycling**: free index stack protected by SpinLock

**Thread-safety levels**:

| Operation | Guarantee | Mechanism |
|-----------|-----------|-----------|
| `get()` | **Wait-Free** | Atomic read, no lock |
| `insert()` | **Lock-Free** | Atomic CAS + SpinLock for pool allocation |
| `remove()` | **Lock-Free** | Atomic store of TOMBSTONE + slot recycling |
| `forEach()` | **Thread-Safe** | Copy of `_activeSlots` under lock, lock-free iteration |

---

## 5.5 Morton Encoding — `Morton.hpp`

**Role**: Encode 2D/3D coordinates into scalar keys preserving spatial locality (Z-order curve).

**Functions**:
- `encode2D(x, y)` → 32-bit key (used for world chunks)
- `encode3D(x, y, z)` → 63-bit key (used for the octree)
- Bit-interleaving via `part1by1` (2D) and `part1by2` (3D)

**Bias for negative coordinates**:
```cpp
const uint64_t bias = 1ULL << 20;  // 1,048,576
uint64_t ux = static_cast<uint64_t>(x) + bias;  // -5 → 1,048,571
uint64_t uz = static_cast<uint64_t>(z) + bias;
return Morton::encode2D(ux, uz);  // Everything is positive
```

---

## 5.6 Math Types — `Math.hpp`

**Role**: Vec3, Quat, BoundaryBox types without external dependencies (no GLM).

**Historical note**: The project initially favored pure C for control and performance (_close to metal_). C is still used for the kernel module and protocol; the engine evolved to C++20 for templates, STL allocators, and RAII.

**Feature**: All operators are annotated `__host__ __device__` (macro `LPL_HD`) for use in CUDA kernels.

**API**:
- `Vec3`: `+`, `-`, `*`, `/`, `+=`, `dot()`, `cross()`
- `Quat`: `identity()`, `*` (Hamilton), `rotate(Vec3)`
- `BoundaryBox`: `contains(Vec3)` — inclusion test for migration

---

## 5.7 SpinLock — `SpinLock.hpp`

**Role**: Ultra-lightweight per-partition lock (no system call, no context switch).

**Design**:
- `std::atomic_flag` + `_mm_pause()` (CPU hint to reduce contention)
- `LocalGuard`: RAII pattern (lock in constructor, unlock in destructor)

**Usage**: Protects structural mutations (push_back, swap-and-pop) in each chunk. Reads (`get()`) never acquire the lock.

---

## 5.8 PinnedAllocator — `PinnedAllocator.hpp`

**Role**: STL allocator that uses `cudaHostAlloc` (mapped + portable) so that `std::vector` buffers are directly GPU-accessible via PCIe zero-copy.

**Fallback**: If compiled without nvcc, uses standard `malloc/free`.

**Usage**: All SoA vectors in `Partition` use `PinnedAllocator<T>`:
```cpp
std::vector<Vec3, PinnedAllocator<Vec3>> _positions[2];
```

This enables obtaining a device pointer via `cudaHostGetDevicePointer()` without explicit copies.

---

## 5.9 EntityRegistry — `EntityRegistry.hpp`

**Role**: Central entity registry — bridge between public (network) IDs and physical location (Morton chunk key).

**Design**:
- **Sparse set**: `_sparseToSlot[publicId] → slot` (1M entry array)
- **Generational IDs**: `smartId = (generation << 14) | slot` (18-bit gen + 14-bit slot)
- **O(1) lookup**: `publicId → slot → chunkKey`
- **Free list**: atomic stack for slot recycling
- **Capacity**: 10,000 simultaneous entities, 1,000,000 max public IDs

**Key API**:

| Method | Description |
|--------|-------------|
| `registerEntity(publicId, chunkKey)` | Allocates a slot, returns smart handle |
| `unregisterEntity(publicId)` | Frees the slot, increments generation |
| `getChunkKey(publicId)` | O(1) lookup publicId → Morton chunkKey |
| `updateChunkKey(publicId, newKey)` | Update after inter-chunk migration |
| `isValid(smartId)` | Checks if handle's generation is still valid |

---

## 5.10 Partition (Chunk ECS) — `Partition.hpp`

**Role**: Per-chunk SoA ECS container with double buffering, physics, and migration.

### SoA Double-Buffered Structure

- **Hot data** `[2]` (PinnedAllocator): positions, velocities, forces → GPU read/write
- **Cold data** (PinnedAllocator): ids, rotations, masses, sizes, health, neuralControls → CPU only
- **Metadata**: `_idToLocal` (unordered_map), `_bound`, `_locker`, `_octree`

**Memory alignment**: SoA vectors are allocated via PinnedAllocator (page-aligned via `cudaHostAlloc`). Without CUDA, `posix_memalign` (32/64 bytes) can be used for cache alignment.

**Key methods**:

| Method | Description |
|--------|-------------|
| `addEntity(snapshot)` | Thread-safe insertion into BOTH buffers |
| `removeEntityById(id, writeIdx)` | O(1) swap-and-pop on BOTH buffers |
| `getEntity(index, bufIdx)` | Returns `EntityRef` (direct references to SoA) |
| `findEntityIndex(id)` | O(1) via `_idToLocal` |
| `physicsTick(dt, out, wIdx)` | Gravity + semi-implicit Euler + migration (CPU) |
| `checkAndMigrate(out, wIdx)` | Migration only (used after GPU physics) |
| `syncBuffers(writeIdx)` | Copy hot data write→read (memcpy) |
| `setPosition/Velocity/...()` | Per-component setters for network dispatch |
| `setNeuralControl(id, alpha, beta, conc)` | Update BCI data for an entity |
| `getNeuralData(id)` | Retrieve BCI data from an entity |
| `reserve(capacity)` | Pre-allocate BOTH buffers + cold data |
| `updateSpatialIndex(bufIdx)` | Rebuild octree on positions |
| `queryRegion(area, callback)` | Spatial query via octree |

### Dirty List / Component Tracking

- Mechanism to track which entities were modified by the network
- Implementation: atomic bool per entity or LIFO stack of "dirty" indices
- Allows GPU to recompute only what's necessary (TODO: exploit more finely)

### Physics (CPU fallback)

Two passes to avoid double-ticking:
1. **Forward pass**: Physics integration (gravity → acceleration → velocity → position, floor clamp y≥0)
2. **Backward pass**: Bounds check + swap-and-pop of out-of-bounds entities (backward to avoid index invalidation)

---

## 5.11 Dynamic Octree — `FlatDynamicOctree.hpp`

**Role**: Spatial index for region queries (collision broadphase, vision, etc.).

**Design**:
- **Full rebuild** each frame (no incremental insertion)
- **Internal radix sort** (4 passes × 16-bit) on 3D Morton keys of entities
- **Recursive construction**: subdivision into 8 octants via Morton bits
- **Parameters**: `maxDepth = 8`, `leafCapacity = 32`

**API**:
- `rebuild(count, getBoundCallback)`: Rebuilds the tree from entity AABBs
- `query(searchArea, callback)`: Returns indices of entities intersecting the AABB

> **Note**: The octree is integrated into each `Partition` but `updateSpatialIndex()` is not yet called automatically in `step()`.

---

## 5.12 WorldPartition — `WorldPartition.hpp`

**Role**: Main orchestrator — manages chunks, migration, entity registry, and global double buffering.

**Internal components**:
- `FlatAtomicsHashMap<Partition> _partitions`: 65,536 chunks max
- `EntityRegistry _registry`: sparse set with chunk routing
- `_transitQueue`: temporary buffer for migrating entities
- `_writeIdx`: atomic write buffer index (0 or 1)

### `step(deltatime)` Flow

```
#if CUDA
  Phase 1: forEach chunk → cudaHostGetDevicePointer → launch_physics_kernel (no sync)
  Phase 2: gpu_sync() (single barrier for all chunks)
  Phase 3: forEach chunk → checkAndMigrate (CPU, backward iteration)
#else
  forEach chunk → physicsTick (CPU, 2 passes forward+backward)
#endif

Final phase: Re-insert migrating entities (getOrCreateChunk + addEntity + updateChunkKey)
```

**Key API**:

| Method | Description |
|--------|-------------|
| `addEntity(snapshot)` | Insert into chunk + register in registry |
| `removeEntity(publicId)` | Swap-and-pop + deregister |
| `findEntity(publicId, outIdx)` | O(1) lookup → Partition* + local index |
| `getChunk(position)` / `getChunk(key)` | Lookup by position or Morton key |
| `step(dt)` | GPU/CPU physics + migration |
| `swapBuffers()` | Copy hot write→read + toggle writeIdx |
| `forEachChunk(func)` | Iterate over all active chunks |

---

## 5.13 GPU Physics — `PhysicsGPU.cu/.cuh`

**Role**: CUDA kernels for parallel physics, with inline stubs for compilation without nvcc.

**Kernel `kernel_physics_tick`**:
```cuda
// Gravity + semi-implicit Euler, one thread per entity
forces[idx] = Vec3{0.0f, -9.81f * masses[idx], 0.0f};
if (masses[idx] > 0.0001f)
    velocities[idx] += forces[idx] * (1.0f / masses[idx]) * dt;
positions[idx] += velocities[idx] * dt;
```

**API**:
- `gpu_init()` / `gpu_cleanup()`: CUDA lifecycle (timing events)
- `launch_physics_kernel(...)`: Launch kernel (256 threads/block, no sync)
- `gpu_sync()`: `cudaDeviceSynchronize()` (single barrier)
- `gpu_timer_start()` / `gpu_timer_stop()`: GPU timing via `cudaEvent`

**Stubs**: If `__CUDACC__` is not defined, all functions are `inline void` no-ops → transparent g++ compilation.

---

## 5.14 SystemScheduler — `SystemScheduler.hpp`

**Role**: ECS scheduler with automatic component dependency analysis (DAG).

**Design**:
- Each system declares which components it reads/writes via `ComponentAccess`
- The scheduler builds an **execution DAG**:
  - Two systems writing the same component → **serialized** (different stages)
  - Write + Read on the same component → **serialized**
  - Two Reads → **parallelizable** (same stage)
- Execution proceeds by ordered stages

**Declarable components**: `Position`, `Velocity`, `Forces`, `Mass`, `Rotation`, `Size`, `Health`, `NeuralControl`

**Systems registered in main.cpp**:

| System | Priority | Access | Stage |
|--------|----------|--------|-------|
| `RingConsume` | -20 | Position/Velocity/Health/Mass/Size: Write | 1 |
| `ClientIO` | -10 | Position/Velocity/Health/Mass/Size: Write | 2 (conflict with RingConsume) |
| `Physics` | 0 | Position/Velocity/Forces: Write, Mass: Read | 3 (conflict with ClientIO) |

**Parallelism**:
- Integrates **ThreadPool** for concurrent execution of systems within the same stage
- Synchronization via `std::latch` (thread-local stage barrier)
- `enqueueDetached()` launches tasks without blocking the main thread until `latch.wait()`

---

## 5.15 ThreadPool — `ThreadPool.hpp`

**Role**: Thread worker manager for parallelizing CPU tasks (physics, systems).

**Design**:
- **Fixed pool**: `hardware_concurrency()` workers created at startup (thread reuse)
- **Task queue**: `std::queue<std::function<void()>>` protected by mutex + condition variable
- **Detach/Async**: Supports `enqueue` (returns `std::future`) and `enqueueDetached` (fire-and-forget)
- **Graceful shutdown**: Destructor that joins all threads cleanly

**Usage**:
- **SystemScheduler**: parallelizes execution of systems within the same stage
- **WorldPartition**: parallelizes `stepCPU` (physics) across chunks (1 chunk = 1 task) via `forEachParallel`

---

## 5.16 OpenBCI Driver — `OpenBCIDriver.hpp`

**Role**: Real-time EEG/EMG signal capture and processing driver for FullDive simulation.

**Features**:
- **Serial Capture**: Reads 33-byte OpenBCI packets (Cyton/Daisy) via `/dev/ttyUSB0`.
- **24-bit Parsing**: Decodes ADS1299 signals with proper sign extension.
- **FFT Processing**:
  - Fast Fourier Transform (FFT_SIZE=128) with bit-reversal algorithm.
  - Normalization of magnitudes to microVolts.
  - Extraction of Alpha (8-13Hz) and Beta (13-30Hz) bands.
- **Cognitive Metrics**:
  - **Concentration** ratio (`Beta / (Alpha + Beta)`) with exponential smoothing.
  - Eye blink detection via thresholding.
- **ECS Integration**: Direct bridge between `NeuralState` and the `NeuralControl` component in the `Partition`.

---

← [[Tech Stack & Build|Tech-Stack-and-Build]] | **Next**: [[Architectural Decisions|Architectural-Decisions]] →
