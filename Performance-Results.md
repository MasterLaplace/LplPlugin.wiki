# Performance Results

## Network Metrics (Phase 1 — Kernel Ring Buffer)

| Metric | Value |
|--------|-------|
| Packets sent | 1,000 |
| Packets received | 1,000 |
| Packets lost | **0 (0.00%)** |
| Throughput | **~495 pkt/s** |

---

## Frame Metrics

| Metric | Value |
|--------|-------|
| Average frame time | **62.55 µs** |
| Min frame time | 41.93 µs |
| Max frame time | 241.80 µs |
| Variance | ~10 µs |
| Framerate | ~59.49 FPS (locked by `usleep`) |

### Analysis

- **60 FPS target (16,666 µs/frame)**: LARGELY EXCEEDED — physics + network consume only **0.38%** of the time budget
- **Theoretical potential**: ~14,000 FPS if framerate cap is removed
- **Stability**: variance <15%, no critical spikes
- **Zero-copy validated**: no visible degradation compared to classic `memcpy`

---

## CPU Benchmark (`benchmark.cpp`)

**Configuration**: 10,000 entities, 100 frames, random spatial distribution  
**Command**: `make benchmark && ./benchmark [numEntities] [numFrames]`

### Results — Adaptive Sparse Set (February 13, 2026)

| Metric | 10k entities | 50k entities |
|--------|-------------|-------------|
| Simulation Time | 0.026 sec | 0.180 sec |
| Throughput | 38.6 M ops/sec | 55.6 M ops/sec |
| Avg FPS | 3,915.9 fps | 1,117.8 fps |
| EntityRegistry Lookup | 0.059 µs | 0.073 µs |
| **Partition::findEntityIndex** | **70.7 ns** | **71.7 ns** |
| Active Chunks Created | 1,598 | 1,700 |
| Entities per Chunk (avg) | 6.3 | 29.4 |
| Creation Overhead | 0.102 sec | 0.677 sec |

### Lookup Architecture Analysis

**Major change** (February 13, 2026): Replacement of `std::unordered_map<uint32_t, uint32_t>` with **adaptive sparse set** in `Partition::_idToLocal`.

**Reason**: Avoid massive 4MB allocation per chunk (1M × 4 bytes) that caused system hangs with 100+ simultaneous chunks.

**Solution implemented**: Lazy allocation with adaptive sizing:
- Allocates the sparse set only on first entity insertion
- Sizes to min(entity.id × 1.5, 1MB) instead of fixed 1M
- Reduces typical per-chunk memory to 64KB-256KB

**Measured performance**:
- O(1) lookup: 70.7 ns (vs 65.8 ns before) — negligible cost
- No repeated dynamic allocations (unlike unordered_map)
- Cache-friendly: sequential sparse set access
- Predictability: guaranteed O(1) (no hash collisions)

---

## Physics Step Optimizations (February 13, 2026)

**Problem identified**: With 50 NPCs, physics step grew from 2.7ms to 5.8ms+ in 60 seconds (non-scalable).

**Root cause**: `FlatDynamicOctree::rebuild()` → radix sort 4 passes × `uint32_t counts[65536] = {0}` = **1MB of zero-init stack per chunk per frame**. With 42 chunks (infinite NPC dispersion) = ~42MB memset/frame.

### 5 Optimizations Applied

| # | Optimization | Impact |
|---|-------------|--------|
| 1 | **Octree bypass** for chunks ≤ 32 entities → brute-force N² | Eliminates radix sort (1MB/chunk) for small chunks |
| 2 | **Chunk size 255 → 1000** | Reduces chunk count from 42 → 4 |
| 3 | **Linear friction** (damping 0.995/frame) | Prevents infinite NPC dispersion |
| 4 | **Sleeping entities** (\|v\|² < 0.01 for 30 frames) | Skip physics + migration for stationary entities |
| 5 | **ThreadPool CPU** (batch dispatch to N workers) | Parallelizes physicsTick across active chunks |

### Before / After (20 seconds, 50 NPCs)

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Physics Step | 2.7 → 5.8 ms (growing) | **0.052 – 0.064 ms (stable)** | **~50-100×** |
| Active chunks | 17 → 42+ (growing) | **4 (stable)** | No more dispersion |
| Transit/frame | 3-8 (constant) | **0 (stable)** | Sleeping + friction |
| Stability | Linear degradation | **Constant plateau** | ✅ |

### Tuning Constants

| Constant | Value | Purpose |
|----------|-------|---------|
| `VELOCITY_DAMPING` | 0.995f | ~26% loss/sec at 60Hz |
| `SLEEP_VELOCITY_SQ_THRESHOLD` | 0.01f | Threshold 0.1 m/s |
| `SLEEP_FRAMES_THRESHOLD` | 30 | ~0.5s at 60Hz |
| `BRUTE_FORCE_THRESHOLD` | 32 | = octree leafCapacity |

---

← [[Architectural Decisions|Architectural-Decisions]] | **Next**: [[Implementation Status|Implementation-Status]] →
