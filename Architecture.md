# Architecture

## Zero-Copy Pipeline (NIC → GPU)

```
UDP Packet (port 7777)
    ↓
Netfilter Hook (lpl_kmod.c — NF_INET_PRE_ROUTING)
    ↓
Lockless Ring Buffer (mmap'd, atomic head/tail, GFP_ATOMIC)
    ↓
network_consume_packets() → dispatch to WorldPartition chunks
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
    ↓
broadcast_state() → UDP to all connected clients (read buffer)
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
│  └─ health          : int32_t[]                 │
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
│   (visual)   │ ←───── MSG_WELCOME ────── │                    │
│              │ ────── MSG_INPUT ───────→ │  SystemScheduler   │
│  Local       │ ←───── MSG_STATE ──────── │  ├─ RingConsume    │
│  Prediction  │                           │  ├─ ClientIO       │
│              │                           │  └─ Physics        │
└──────────────┘                           └────────────────────┘
```

### Protocol Messages

| Message | Format | Description |
|---------|--------|-------------|
| `MSG_CONNECT (0x10)` | `[1B type]` | Client connection → player entity creation |
| `MSG_WELCOME (0x11)` | `[1B type][4B entityId]` | Server response with assigned ID |
| `MSG_INPUT (0x12)` | `[1B type][4B entityId][12B direction]` | Player input (direction Vec3) |
| `MSG_STATE (0x13)` | `[1B type][2B count][{4B id, 12B pos, 12B size, 4B hp}×N]` | World state broadcast |

---

← [[Philosophy & Principles|Philosophy-and-Principles]] | **Next**: [[Tech Stack & Build|Tech-Stack-and-Build]] →
