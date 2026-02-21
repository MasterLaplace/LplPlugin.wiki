# Architecture

## Repository Layout

```
LplPlugin/
├── shared/          ← lpl_protocol.h + Math.hpp  (shared by all plugins)
├── kernel/          ← lpl_kmod.c                  (produces lpl_kmod.ko)
├── engine/          ← ECS/WorldPartition/Physics   (header-only library)
├── bci/
│   ├── include/     ← OpenBCIDriver, SignalMetrics, RiemannianGeometry, NeuralMetrics
│   └── tests/       ← 24 unit tests (test_metrics, test_riemannian)
└── apps/
    ├── server/      ← authoritative server (engine + bci)
    ├── benchmark/   ← CPU benchmark (engine only)
    └── client/      ← 3D OpenGL client (engine + bci)
```

---

## BCI Closed-Loop Pipeline

```
[OpenBCI Cyton — 8 ch / 250 Hz]
    ↓  USB serial — 33-byte packets
OpenBCIDriver::worker_loop() → BciRingBuffer (lock-free)
    ↓
OpenBCIDriver::update() — parse data[2 + ch×3] for ch 0..7
    ↓
FFT per channel (Hann window, 256 pts) → PSD[8][128 bins]
    ↓
┌─────────────────────────────────────────────────────┐
│  SignalMetrics::schumacher()  →  R(t) 40-70 Hz      │  muscle tension
│  RiemannianGeometry::riemannian_distance() → δ_R    │  cognitive state
│  RiemannianGeometry::mahalanobis_distance() → D_M   │  anomaly detection
└─────────────────────────────────────────────────────┘
    ↓
NeuralMetrics::from_state() → { muscle_tension, stability, concentration }
    ↓
ECS ComponentID::NEURAL → SystemScheduler → WorldPartition adaptation
```

---

## Zero-Copy Pipeline (NIC ↔ GPU)

```
┌───────────── RX PATH (inbound) ─────────────┐
│                                             │
UDP Packet (port 7777)
    ↓
Netfilter Hook (lpl_kmod.c — NF_INET_PRE_ROUTING)
    ↓
RxRingBuffer (mmap'd LplSharedMemory, atomic head/tail)
    ↓
Network::network_consume_packets() → dispatch to WorldPartition
    ↓
SystemScheduler ECS (auto DAG: RingConsume → ClientIO → Physics)
    ↓
WorldPartition::step()
    ├─ GPU path: cudaHostGetDevicePointer → kernel_physics_tick (CUDA)
    └─ CPU path: Partition::physicsTick (fallback without nvcc)
    ↓
Inter-chunk migration (backward iteration + swap-and-pop, both buffers)
    ↓
swapBuffers() (copy hot write→read, atomic toggle writeIdx)
│                                              │
└───────────── TX PATH (outbound) ─────────────┘
│                                              │
Network::broadcast_state() → write TxPackets to TxRingBuffer
    ↓
ioctl(LPL_IOC_KICK_TX) → wake kernel TX thread
    ↓
lpl_tx_worker (kernel thread) → kernel_sendmsg() → UDP to clients
```

---

## Chunk Memory Layout

Each chunk (255×∞×255 units) is a self-contained `Partition`:

```
┌─────────────────────────────────────────────────┐
│                  Partition (Chunk)               │
├─────────────────────────────────────────────────┤
│  HOT DATA (double-buffered, PinnedAllocator)    │
│  ├─ positions[2]    : Vec3[]   (write/read)     │
│  ├─ velocities[2]   : Vec3[]   (write/read)     │
│  └─ forces[2]       : Vec3[]   (write/read)     │
├─────────────────────────────────────────────────┤
│  COLD DATA (single buffer, PinnedAllocator)     │
│  ├─ ids             : uint32_t[]                │
│  ├─ rotations       : Quat[]                    │
│  ├─ masses          : float[]                   │
│  ├─ sizes           : Vec3[]                    │
│  ├─ health          : int32_t[]                 │
│  └─ neuralControls  : NeuralControl[]           │
├─────────────────────────────────────────────────┤
│  METADATA                                       │
│  ├─ _idToLocal      : unordered_map (O(1))      │
│  ├─ _bound          : BoundaryBox               │
│  ├─ _locker         : SpinLock                  │
│  └─ _octree         : FlatDynamicOctree         │
└─────────────────────────────────────────────────┘
```

---

## Double Buffering

Double buffering enables **concurrent lock-free reads** (reader↔writer):

- **Writers** (GPU physics, network) write to `buf[writeIdx]`
- **Readers** (rendering, broadcast) read from `buf[writeIdx ^ 1]` (stable snapshot)
- `swapBuffers()` copies the write buffer to the read buffer then toggles `writeIdx`
- The `SpinLock` only protects **structural mutations** (writer↔writer): `addEntity`, `removeEntityById`, `physicsTick` that modify vector sizes

---

## Client-Server Architecture

```
┌──────────────┐         UDP 7777          ┌────────────────────┐
│   3D Client  │ ────── MSG_CONNECT ─────→ │   Server (main)    │
│   (visual)   │ ────── MSG_INPUT ───────→ │                    │
│              │ ←───── MSG_WELCOME ────── │  Network class     │
│  Local       │ ←───── MSG_STATE ──────── │  ├─ RX: consume    │
│  Prediction  │                           │  ├─ TX: broadcast  │
│              │                           │  SystemScheduler   │
│  Network     │      /dev/lpl_driver      │  ├─ RingConsume    │
│  class       │ ──── (mmap shared mem) ── │  ├─ ClientIO       │
│              │                           │  └─ Physics        │
└──────────────┘                           └────────────────────┘
```

### Protocol Messages

| Message | Format | Description |
|---------|--------|-------------|
| `MSG_CONNECT (0x10)` | `[1B type]` | Client connection → player entity creation |
| `MSG_WELCOME (0x11)` | `[1B type][4B entityId]` | Server response with assigned ID |
| `MSG_INPUT (0x12)` | `[1B type][4B entityId][12B direction]` | Player input (direction Vec3) |
| `MSG_STATE (0x13)` | `[1B type][2B count][{4B id, 12B pos, 12B size, 4B hp, 12B neural}×N]` | World state broadcast |

---

← [[Philosophy & Principles|Philosophy-and-Principles]] | **Next**: [[Tech Stack & Build|Tech-Stack-and-Build]] →
