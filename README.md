# gpucage

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Lightweight user-space GPU resource isolation and elastic reclamation for AI agent sandboxes, written in Rust.

## Why gpucage

- **No hardware MIG required**: Works on consumer and mid-range NVIDIA GPUs where hardware partitioning is unavailable.
- **Zero code changes**: Transparent `LD_PRELOAD` interception (`libgpucage.so`) for CUDA Driver API and NVML.
- **Built for agent sandboxes**: Enforces per-tenant VRAM quotas, throttles noisy neighbors, reclaims leaked quotas on abrupt exit, and supports elastic memory reclamation during idle periods.

## Architecture

```text
crates/
├── gpucage-common   Shared tenant quota, POSIX SHM ledger, and control protocol
├── gpucage-hook     LD_PRELOAD CUDA/NVML interception cdylib (libgpucage.so)
└── gpucage-cli      Sandbox launcher, quota controller, reaper daemon, and metrics CLI
experiments/         Reproducible isolation, tail-latency, reclamation, and overhead benchmarks
```

## Build

```bash
cargo build --workspace
```

Artifacts:
- Interception library: `target/debug/libgpucage.so`
- Control CLI: `target/debug/gpucage-cli`

## Status

Early development — workspace scaffolded. Roadmap:
1. CUDA Driver API interception (`cuGetProcAddress_v2`, VRAM quota, virtual memory view)
2. Cross-process POSIX SHM ledger and abnormal exit (`SIGKILL`) quota reaper
3. Compute throttling (`cuLaunchKernel` / `cuGraphLaunch`)
4. Idle sandbox elastic VRAM reclamation (UVM / `cuda-checkpoint`)
5. Benchmark suite and reproducible evaluation

## License

[MIT](LICENSE)
