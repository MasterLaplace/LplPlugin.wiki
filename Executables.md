# Executables

## `engine` — Authoritative Server

**Source**: `main.cpp`  
**Build**: `make engine` (or `make`)

Full simulation server featuring:
- `Network` class for all networking (kernel driver or socket fallback)
- RX: kernel ring buffer consumption for client packets
- TX: state broadcast via TX ring buffer → kernel thread → UDP
- SystemScheduler with 3 ordered systems (RingConsume → ClientIO → Physics)
- GPU physics (CUDA) or CPU physics (automatic fallback)
- Double buffering + buffer swap each frame
- `MSG_STATE` broadcast to all connected clients at 60Hz
- Client connection/disconnection handling (MSG_CONNECT → MSG_WELCOME with entityId)
- 50 randomly generated NPCs at startup

**Usage**:
```sh
make install   # Load kernel module (optional, ring buffer ignored otherwise)
make engine && make run
```

---

## `benchmark` — Physics Benchmark

**Source**: `benchmark.cpp` (~438 lines)  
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

## `visual` / `client` — 3D OpenGL Client

**Source**: `visual.cpp`  
**Build**: `make visual` (or `make client`)  
**Dependencies**: GLFW, GLEW, GLM, OpenGL

3D graphical client that:
- Uses `Network` class (kernel driver or socket fallback) for all communication
- Connects to the server via MSG_CONNECT → receives entityId via MSG_WELCOME
- Sends keyboard inputs (ZQSD) as MSG_INPUT
- Runs **local client prediction** (simplified physics)
- Receives MSG_STATE from the server and **corrects** position (reconciliation)
- Displays entities as colored cubes (HSL based on entityId)
- 3rd person camera with keyboard rotation

### Controls

| Key | Action |
|-----|--------|
| Z/Q/S/D | Movement relative to camera |
| Arrow keys | Camera rotation |
| Escape | Quit |

---

← [[Implementation Status|Implementation-Status]] | **Next**: [[Roadmap]] →
