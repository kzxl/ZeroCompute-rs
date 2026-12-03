# `zero-compute`

Cache-aware schedulers, CPU/GPU execution primitives, and device runtime for `ZeroCompute-rs` (`lib` name: `zero_compute_core`).

## Modules

- `cpu`: Cache-aware parallel CPU execution kernels
- `device`: Compute device discovery and capabilities
- `gpu`: GPU compute abstractions
- `scheduler`: Work-stealing and NUMA-aware task scheduling
- `shaders`: Compute shader utilities

## Usage

```toml
[dependencies]
zero-compute = { git = "https://github.com/kzxl/ZeroCompute-rs.git", tag = "v0.1.0" }
```
