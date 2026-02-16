# Tech Stack & Build

## Languages & Tools

| Language / Tool | Usage |
|-----------------|-------|
| **C** | Linux kernel module (`lpl_kmod.c`), network protocol (`lpl_protocol.h`) |
| **C++20** | Full engine (ECS, WorldPartition, userspace network, scheduler) |
| **CUDA** | GPU physics kernels (`PhysicsGPU.cu`), pinned memory |
| **OpenGL 2.1** | Debug 3D client (`visual.cpp`) via GLFW + GLEW |
| **Make** | Unified build system (kernel + engine + demos) |

## Prerequisites

- Linux with kernel headers (for the kernel module)
- GCC 12+ (C++20 support)
- NVIDIA CUDA Toolkit (optional — automatic CPU fallback)
- GLFW + GLEW + OpenGL (only for `visual` client)

## Build Targets

| Target | Command | Description |
|--------|---------|-------------|
| `all` | `make` | Build `driver` + `engine` |
| `driver` | `make driver` | Kernel module `lpl_kmod.ko` (built in `/tmp/lpl_kernel_build`) |
| `engine` | `make engine` | Authoritative CUDA server (or g++ fallback without nvcc) |
| `benchmark` | `make benchmark` | CPU benchmark — 10k entities, 100 frames, `-O3 -march=native` |
| `visual` / `client` | `make visual` | 3D OpenGL client (requires `-lglfw -lGLEW -lGL`) |
| `install` | `make install` | `insmod lpl_kmod.ko` + `chmod 666 /dev/lpl_driver` |
| `uninstall` | `make uninstall` | `rmmod lpl_kmod` |
| `run` | `make run` | Launch `./engine` |
| `clean` | `make clean` | Remove all build artifacts |
| `logs` | `make logs` | `dmesg | tail -20` |

**Compilation flags**: `-O3 -std=c++20 -Wall -pthread` (g++) or via nvcc with `-Xcompiler`.

---

← [[Architecture]] | **Next**: [[Modules]] →
