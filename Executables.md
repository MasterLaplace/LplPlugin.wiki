# Executables

## `lpl-server` — Authoritative Server

**Source**: `apps/server/main.cpp`
**Build**: `xmake build lpl-server`

Serveur autoritaire utilisant le `Core` engine :
- Crée une instance `Core` (Network initialisé automatiquement)
- Spawne 50 NPCs aléatoires (IDs 1–50) au démarrage
- Enregistre 7 systèmes ECS :
  - **PreSwap** : `NetworkReceive` → `Session` → `InputProcessing` → `Movement` → `Physics`
  - **PostSwap** : `Broadcast` → `ServerMonitor`
- `core.run(true)` — boucle fixe 60Hz en mode threadé (parallélisme intra-stage)
- `Ctrl+C` propre via `sigaction` (sans `SA_RESTART`)

**Network** : essaie le driver kernel (`/dev/lpl0`) en premier, fallback sur socket UDP si indisponible.

**Usage**:
```sh
xmake build lpl-server
xmake run lpl-server
```

---

## `lpl-benchmark` — Physics Benchmark

**Source**: `apps/benchmark/main.cpp`
**Build**: `xmake build lpl-benchmark`

CPU benchmark suite. Measures:
- Frame time min/avg/max
- Number of inter-chunk migrations
- Number of chunks created
- EntityRegistry lookup time

**Usage**:
```sh
xmake build lpl-benchmark
xmake run lpl-benchmark
```

---

## `lpl-client` — Desktop Client (Vulkan)

**Source**: `apps/client/main.cpp`
**Build**: `xmake build lpl-client`
**Dependencies**: Vulkan SDK, ImGui (auto-fetched via xmake)

Client desktop utilisant le `Core` engine + Vulkan renderer :
- Crée `Core` → `initClientNetwork(serverIp, serverPort)` (envoie `MSG_CONNECT`)
- Init BCI via source factory (serial/synthetic/lsl/csv avec fallback)
- Enregistre les systèmes ECS :
  - **PreSwap** : `NetworkReceive` → `Welcome` → `StateReconciliation` → `BCI` → `LocalInput` → `Spawn` → `Movement` → `Physics` → `InputSend`
  - **PostSwap** : `Camera` → `Render`
- `core.runVariableDt()` — boucle avec delta time variable
- Client-side prediction via `InputManager::computeMovementVelocity()`
- Rendu Vulkan avec ImGui overlay

### Controls

| Key | Action |
|-----|--------|
| W/A/S/D | Movement relative to camera |
| Arrow keys | Camera rotation |
| Escape | Quit |

**Usage**:
```sh
xmake build lpl-client
xmake run lpl-client
```

---

← [[Implementation Status|Implementation-Status]] | **Next**: [[Roadmap]] →
