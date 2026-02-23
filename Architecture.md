# Architecture

## Repository Layout

```
LplPlugin/
├── shared/          ← lpl_protocol.h + Math.hpp  (shared by all plugins)
├── kernel/          ← lpl_kmod.c                  (produces lpl_kmod.ko)
├── engine/          ← Core, ECS, SystemScheduler, Network, etc. (header-only library)
│   ├── Core.hpp              ← Point d'entrée unifié (composition)
│   ├── SystemScheduler.hpp   ← Ordonnanceur DAG (PreSwap / PostSwap)
│   ├── Systems.hpp           ← Systèmes ECS réutilisables
│   ├── InputManager.hpp      ← État inputs par entité (clavier, axes, neural)
│   ├── PacketQueue.hpp       ← Queues typées pour dispatch réseau
│   ├── SessionManager.hpp    ← Gestion sessions serveur
│   ├── Network.hpp           ← Transport UDP (driver kernel / socket fallback)
│   ├── WorldPartition.hpp    ← Orchestrateur de chunks + double buffer
│   ├── Partition.hpp          ← Chunk ECS SoA + physique
│   └── ...                    ← FlatAtomicsHashMap, Morton, ThreadPool, etc.
├── bci/
│   ├── include/     ← OpenBCIDriver, SignalMetrics, RiemannianGeometry, NeuralMetrics
│   └── tests/       ← 24 unit tests (test_metrics, test_riemannian)
└── apps/
    ├── server/      ← authoritative server (Core + Systems)
    ├── benchmark/   ← CPU benchmark (engine only)
    └── client/      ← 3D OpenGL desktop + Android ES 2.0 (Core + Systems + BCI)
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

## Core — Composition Architecture

Depuis le refactoring, `Core.hpp` est le **point d'entrée unique** du moteur. Il possède par composition tous les sous-systèmes et fournit la boucle principale.

```
┌─────────────────── Core ───────────────────────┐
│                                                 │
│  WorldPartition  _world       (chunks, ECS)     │
│  Network         _network     (transport UDP)   │
│  SystemScheduler _scheduler   (DAG PreSwap/     │
│                                PostSwap)        │
│  InputManager    _inputManager (keys/axes/neural│
│                                 par entité)     │
│  PacketQueue     _packetQueue  (queues typées)  │
│  SessionManager  _sessionManager (serveur)      │
│                                                 │
│  run(threaded)      → boucle fixe 60Hz (serveur)│
│  runVariableDt(...)→ boucle variable (client)   │
│  initClientNetwork()→ connect au serveur        │
│  registerSystem()  → ajoute un SystemDescriptor │
│  buildSchedule()   → compile le DAG             │
│                                                 │
└─────────────────────────────────────────────────┘
```

### Frame Pipeline

Chaque frame suit le pipeline **PreSwap → swapBuffers → PostSwap** :

```
1. PreSwap Systems (mutation du write buffer)
   ├─ NetworkReceive   : socket/ring → PacketQueue
   ├─ Session          : ConnectEvent → créer entité + MSG_WELCOME   (serveur)
   ├─ InputProcessing  : InputEvent → InputManager                   (serveur)
   ├─ Welcome          : WelcomeEvent → myEntityId                   (client)
   ├─ StateReconciliation : StateUpdateEvent → monde local           (client)
   ├─ BCI / LocalInput  : source BCI + GLFW → InputManager          (client)
   ├─ Movement         : InputManager → vélocité (partagé srv/cli)
   └─ Physics          : world.step(dt)

2. swapBuffers() — copie hot write→read, toggle writeIdx

3. PostSwap Systems (lecture du read buffer stable)
   ├─ Broadcast        : sérialise + envoie MSG_STATE                (serveur)
   ├─ Camera           : suivi de l'entité locale                    (client)
   └─ Render           : dessin OpenGL / GLES                        (client)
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
Network::network_consume_packets() → dispatch to PacketQueue (typed events)
    ↓
Systems ECS (drain queues) → mutate WorldPartition (write buffer)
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
SessionManager::broadcast_state() → write TxPackets to TxRingBuffer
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
┌──────────────────┐         UDP 7777          ┌────────────────────────┐
│   3D Client      │ ────── MSG_CONNECT ─────→ │   Server (Core)        │
│   (Core)         │ ───── MSG_INPUTS ───────→ │                        │
│                  │ ←───── MSG_WELCOME ────── │  ┌─ Network            │
│  PreSwap:        │ ←───── MSG_STATE ──────── │  ├─ PacketQueue        │
│  ├ NetworkRecv   │                           │  ├─ SessionManager     │
│  ├ Welcome       │      /dev/lpl_driver      │  ├─ InputManager       │
│  ├ StateRecon    │ ──── (mmap shared mem) ── │  └─ SystemScheduler    │
│  ├ BCI+LocalInput│                           │                        │
│  ├ Movement      │  PreSwap:                 │  PreSwap:              │
│  └ Physics       │  └ InputSend → MSG_INPUTS │  ├ NetworkRecv         │
│                  │                           │  ├ Session             │
│  PostSwap:       │                           │  ├ InputProcessing     │
│  ├ Camera        │                           │  ├ Movement            │
│  └ Render        │                           │  └ Physics             │
│                  │                           │                        │
│                  │                           │  PostSwap:             │
│                  │                           │  ├ Broadcast           │
│                  │                           │  └ ServerMonitor       │
└──────────────────┘                           └────────────────────────┘
```

## Client-Side Sequence Diagram (Mermaid)

```mermaid
sequenceDiagram
    autonumber
    participant HMD as Casque VR (client)
    participant BCIHW as OpenBCI Cyton (8ch/250Hz)
    participant BCID as OpenBCIDriver
    participant BCM as SignalMetrics + Riemannian + NeuralMetrics
    participant IM as InputManager
    participant PQ as PacketQueue
    participant NC as Network (client)
    participant UDP as UDP Socket (client)
    participant REM as Server endpoint :7777

    rect rgb(245, 250, 255)
    note over BCIHW,BCM: BCI System (PreSwap) — acquisition locale
    loop Every ~4 ms (250 Hz)
        BCIHW->>BCID: 33-byte serial frame (EEG brut)
        BCID->>BCID: parse data[2 + ch×3], ch=0..7
    end
    loop Every frame (BCISystem)
        BCID->>BCM: PSD[8][128] (FFT 256, Hann)
        BCM->>BCM: calcule R(t), δ_R, D_M
        BCM-->>IM: setNeural(entityId, alpha, beta, conc, blink)
    end
    end

    rect rgb(240, 255, 240)
    note over HMD,IM: LocalInput System (PreSwap) — GLFW/Touch → InputManager
    HMD->>IM: setKeyState(entityId, W/A/S/D, pressed)
    end

    rect rgb(245, 255, 245)
    note over IM,REM: InputSend System (PreSwap) — sérialise et envoie
    IM->>NC: send_inputs(entityId, keys, axes, neural)
    NC->>UDP: serialize MSG_INPUTS packet
    UDP->>REM: UDP datagram to :7777
    end

    rect rgb(255, 255, 240)
    note over REM,HMD: NetworkReceive + StateReconciliation (PreSwap)
    REM-->>UDP: UDP MSG_STATE
    UDP-->>NC: datagram bytes
    NC->>PQ: dispatch → StateUpdateEvent
    PQ->>HMD: StateReconciliation → create/update entities
    end

    rect rgb(255, 248, 245)
    note over HMD,HMD: Movement + Physics (PreSwap) — client-side prediction
    IM->>HMD: computeMovementVelocity() → set velocity
    HMD->>HMD: world.step(dt)
    end

    rect rgb(248, 248, 255)
    note over HMD,HMD: PostSwap — Camera + Render (read buffer stable)
    HMD->>HMD: swapBuffers()
    HMD->>HMD: Camera follow + Render (OpenGL/GLES)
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
    participant NK as Network (transport)
    participant PQ as PacketQueue (typed events)
    participant SM as SessionManager
    participant IM as InputManager
    participant ECS as SystemScheduler + WorldPartition
    participant PHY as Physics (CUDA/CPU)
    participant KTX as kernel TX worker
    participant OUT as NIC/UDP egress

    rect rgb(245, 255, 245)
    note over INET,IM: PreSwap — NetworkReceive + Session + InputProcessing
    INET->>KMOD: UDP datagram (MSG_CONNECT / MSG_INPUTS)
    KMOD->>SHM: enqueue RxPacket (RX ring head++)
    NK->>DEV: mmap RX read
    NK->>PQ: dispatch → ConnectEvent / InputEvent
    PQ->>SM: Session system: handleConnections()
    SM->>ECS: addEntity(player) + send MSG_WELCOME
    PQ->>IM: InputProcessing: setKeyState / setNeural
    end

    rect rgb(255, 248, 245)
    note over IM,PHY: PreSwap — Movement + Physics
    IM->>ECS: MovementSystem: computeMovementVelocity() → setVelocity
    ECS->>PHY: physicsTick(writeIdx)
    alt CUDA available
        PHY-->>ECS: GPU update
    else CPU fallback
        PHY-->>ECS: CPU update
    end
    ECS->>ECS: migration inter-chunk
    ECS->>ECS: swapBuffers() write→read
    end

    rect rgb(255, 255, 240)
    note over SM,OUT: PostSwap — Broadcast
    SM->>SM: broadcast_state(readIdx)
    SM->>SHM: enqueue TxPacket (TX ring)
    SM->>DEV: ioctl(LPL_IOC_KICK_TX)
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
