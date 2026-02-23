# Executables

## `engine` — Authoritative Server

**Source**: `apps/server/main.cpp` (~130 lines)  
**Build**: `make engine` (or `make`)

Serveur autoritaire utilisant le `Core` engine :
- Crée une instance `Core` (GPU + Network initialisés automatiquement)
- Spawne 50 NPCs aléatoires (IDs 1–50) au démarrage
- Enregistre 7 systèmes ECS via `Systems::` :
  - **PreSwap** : `NetworkReceive` → `Session` → `InputProcessing` → `Movement` → `Physics`
  - **PostSwap** : `Broadcast` → `ServerMonitor`
- `core.run(true)` — boucle fixe 60Hz en mode threadé (parallélisme intra-stage)
- `Ctrl+C` propre via `sigaction` (sans `SA_RESTART`)

**Network** : essaie le driver kernel (`/dev/lpl_driver`) en premier, fallback sur socket UDP si indisponible (WSL, dev).

**Usage**:
```sh
make install   # Load kernel module (optional, socket fallback otherwise)
make engine && make run
```

---

## `benchmark` — Physics Benchmark

**Source**: `apps/benchmark/benchmark.cpp` (~438 lines)  
**Build**: `make benchmark`

Pure CPU benchmark with 10,000 entities in a single chunk, 100 frames. Measures:
- Frame time min/avg/max
- Number of inter-chunk migrations
- Number of chunks created
- EntityRegistry lookup time

**Compilation**: `-O3 -march=native` for representative results.

**Usage**:
```sh
make benchmark && ./benchmark [numEntities] [numFrames]
```

---

## `visual` — 3D Desktop Client (OpenGL)

**Source**: `apps/client/visual.cpp` (~668 lines)  
**Build**: `make visual` (or `make client`)  
**Dependencies**: GLFW, GLEW, GLM, OpenGL 2.1

Client 3D desktop utilisant le `Core` engine :
- Crée `Core` → `initClientNetwork(serverIp, serverPort)` (envoie `MSG_CONNECT`)
- Init BCI via `BciSourceFactory` (serial/synthetic/lsl/csv avec fallback)
- Enregistre 11 systèmes ECS :
  - **PreSwap** : `NetworkReceive` → `Welcome` → `StateReconciliation` → `BCI` → `LocalInput` → `Spawn` → `Movement` → `Physics` → `InputSend`
  - **PostSwap** : `Camera` → `Render`
- `core.runVariableDt()` — boucle avec delta time variable
- Client-side prediction via `InputManager::computeMovementVelocity()` (formule identique au serveur)
- Réconciliation d'état : `StateReconciliationSystem` crée/met à jour les entités distantes
- Rendu : cubes colorés (HSL basé sur entityId), grille de chunks, HUD (connexion + entity count)
- Caméra 3e personne avec suivi de l'entité locale

### Controls

| Key | Action |
|-----|--------|
| W/A/S/D | Movement relative to camera |
| Arrow keys | Camera rotation |
| Escape | Quit |

### BCI Arguments

```sh
./visual [serverIp] [port] --bci-mode synthetic --calib-duration 30
./visual 192.168.1.10 --bci-mode serial
./visual --bci-mode csv --csv-file data.csv
```

---

## `android` — Android Client (OpenGL ES 2.0)

**Source**: `apps/client/visual_android.cpp`  
**Build**: `make android` (requires `ANDROID_NDK_HOME`)  
**Dependencies**: Android NDK, EGL, GLES2, `android_native_app_glue`

Client mobile Android utilisant le `Core` engine (identique en architecture au client desktop) :
- Crée `Core` → `initClientNetwork(serverIp, 7777)`
- Enregistre 9 systèmes ECS :
  - **PreSwap** : `NetworkReceive` → `Welcome` → `StateReconciliation` → `TouchInput` → `Movement` → `Physics` → `InputSend`
  - **PostSwap** : `Camera` → `Render` (OpenGL ES 2.0)
- Rendu GLES2 avec shaders programmables (cubes colorés, sol)
- Input tactile : touch → InputManager (WASD virtuel basé sur position du toucher)
- Compilé avec `-DLPL_USE_SOCKET -D__ANDROID__` (socket UDP uniquement)
- Output : `liblpl_visual.so` (shared library chargée par NativeActivity)

### Build & Deploy

```sh
export ANDROID_NDK_HOME=/path/to/ndk
make android
# Deploy via build_apk.sh ou adb push
```

### Connection

Le client Android se connecte au serveur via WiFi (même réseau LAN). Configurer l'IP du serveur dans le code ou via un argument de démarrage.

---

← [[Implementation Status|Implementation-Status]] | **Next**: [[Roadmap]] →
