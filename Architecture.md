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
│                  Partition (Chunk)              │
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
│   (visual)   │ ───── MSG_INPUTS ───────→ │                    │
│              │ ←───── MSG_WELCOME ────── │  Network class     │
│  Local       │ ←───── MSG_STATE ──────── │  ├─ RX: consume    │
│  Prediction  │                           │  ├─ TX: broadcast  │
│              │                           │  SystemScheduler   │
│  Network     │      /dev/lpl_driver      │  ├─ RingConsume    │
│  class       │ ──── (mmap shared mem) ── │  ├─ ClientIO       │
│              │                           │  └─ Physics        │
└──────────────┘                           └────────────────────┘
```

## Client-Side Sequence Diagram (Mermaid)

```mermaid
sequenceDiagram
    autonumber
    participant HMD as Casque VR (client)
    participant BCIHW as OpenBCI Cyton (8ch/250Hz)
    participant BCID as OpenBCIDriver
    participant BCM as SignalMetrics + Riemannian + NeuralMetrics
    participant NC as Network (client)
    participant UDP as UDP Socket (client)
    participant REM as Server endpoint :7777

    rect rgb(245, 250, 255)
    note over BCIHW,BCM: Acquisition BCI locale (état = signal brut → features)
    loop Every ~4 ms (250 Hz)
        BCIHW->>BCID: 33-byte serial frame (EEG brut)
        BCID->>BCID: parse data[2 + ch×3], ch=0..7
        Note right of BCID: État: samples temporels\npar canal (8×int24)
    end
    loop Every update window
        BCID->>BCM: PSD[8][128] (FFT 256, Hann)
        BCM->>BCM: calcule R(t), δ_R, D_M
        BCM-->>HMD: {alpha,beta,conc,muscle_alert}
        Note right of BCM: État: features normalisées\n(prêtes gameplay)
    end
    end

    rect rgb(245, 255, 245)
    note over HMD,REM: Uplink (client → serveur)
    HMD->>NC: Inputs (keys/axes) + neuralData
    Note right of NC: MSG_INPUTS\n[Type][EntityId][KeyCount+Keys][AxisCount+Axes][alpha,beta,conc,blink]
    NC->>UDP: serialize packet (bytes)
    Note right of UDP: État: payload réseau\n(packé, non interprété)
    UDP->>REM: UDP datagram to :7777
    end

    rect rgb(255, 255, 240)
    note over REM,HMD: Downlink (serveur → client)
    REM-->>UDP: UDP MSG_STATE
    UDP-->>NC: datagram bytes
    NC->>NC: dispatch_packet(MSG_STATE)\n+ dispatch_state_update()
    Note right of NC: État: snapshot monde\n{id,pos,size,hp}×N
    NC->>HMD: local prediction + reconciliation
    end
```

## Server-Side Sequence Diagram (Mermaid)

```mermaid
sequenceDiagram
    autonumber
    participant INET as NIC/UDP ingress (:7777)
    participant KMOD as kernel lpl_kmod (Netfilter)
    participant SHM as RX/TX Rings (LplSharedMemory)
    participant DEV as /dev/lpl_driver (mmap + ioctl)
    participant NK as Network (server)
    participant ECS as SystemScheduler + WorldPartition
    participant PHY as Physics (CUDA/CPU)
    participant KTX as kernel TX worker
    participant OUT as NIC/UDP egress

    rect rgb(245, 255, 245)
    note over INET,ECS: Réception + application des commandes joueur/neural
    INET->>KMOD: UDP datagram (MSG_INPUTS)
    KMOD->>SHM: enqueue RxPacket (RX ring head++)
    Note right of SHM: État: bytes réseau\nqueue lock-free
    NK->>DEV: mmap RX read
    NK->>NK: network_consume_packets()
    NK->>ECS: dispatch_packet(MSG_INPUTS)
    ECS->>ECS: handle_input_key/axis/neural
    Note right of ECS: État: write buffer ECS\n(vitesse/forces/flags)
    end

    rect rgb(255, 248, 245)
    note over ECS,PHY: Tick simulation serveur
    ECS->>PHY: physicsTick(writeIdx)
    alt CUDA available
        PHY-->>ECS: GPU update
    else CPU fallback
        PHY-->>ECS: CPU update
    end
    ECS->>ECS: migration inter-chunk
    ECS->>ECS: swapBuffers() write→read
    Note right of ECS: État: snapshot cohérent\nreadIdx prêt à diffuser
    end

    rect rgb(255, 255, 240)
    note over NK,OUT: Diffusion état autoritaire
    NK->>NK: broadcast_state(readIdx)
    Note right of NK: MSG_STATE\n[Type][Count][id,pos,size,hp]×N
    NK->>SHM: enqueue TxPacket (TX ring)
    NK->>DEV: ioctl(LPL_IOC_KICK_TX)
    DEV->>KTX: wake TX thread
    KTX->>SHM: dequeue TX packets
    KTX->>OUT: kernel_sendmsg() UDP clients
    end

```

### Protocol Messages

| Message | Format | Description |
|---------|--------|-------------|
| `MSG_CONNECT (0x10)` | `[1B type]` | Client connection → player entity creation |
| `MSG_WELCOME (0x11)` | `[1B type][4B entityId]` | Server response with assigned ID |
| `MSG_INPUTS (0x12)` | `[1B type][4B entityId][KeyCount+Keys][AxisCount+Axes][optional 13B neural]` | Unified input packet (keys, axes, optional neural) |
| `MSG_STATE (0x13)` | `[1B type][2B count][{4B id, 12B pos, 12B size, 4B hp}×N]` | World state broadcast |

---

← [[Philosophy & Principles|Philosophy-and-Principles]] | **Next**: [[Tech Stack & Build|Tech-Stack-and-Build]] →
