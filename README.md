# ZeroCompute [Rust]

> **High-performance Rust compute substrate: cache-tiled GEMM, FlashAttention-2, quantized GEMV, Int8 Edge AI, real-time DSP/FFT, and C/Python FFI bindings.**

[![Crates](https://img.shields.io/badge/Crates-5-0284c7.svg)](Cargo.toml)
[![Depends on](https://img.shields.io/badge/Core-ZeroCore--rs-64748b.svg)](https://github.com/kzxl/ZeroCore-rs)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Crates Overview

| Crate | Capabilities | Target Environments |
| :--- | :--- | :--- |
| **[`zero-compute`](crates/zero-compute)** | Cache-aware schedulers, parallel CPU runtime, device abstractions (`zero_compute_core`) | Parallel compute orchestration |
| **[`zero-tensor`](crates/zero-tensor)** | AVX2/FMA GEMM, 2D block-tiled FlashAttention-2, Q4_0/Q8_0 quantized GEMV, transformer ops | Edge LLM & numeric acceleration |
| **[`zero-tinyai`](crates/zero-tinyai)** | Int8 quantized forward pass, Conv1D, anomaly AutoEncoder on vibration FFT (`#![no_std]` capable) | Predictive maintenance on MCU |
| **[`zero-dsp`](crates/zero-dsp)** | 2nd-order Butterworth Low-Pass, Moving Average, 1D Kalman sensor fusion, Radix-2 FFT (`#![no_std]` capable) | Sensor fusion & vibration analysis |
| **[`zero-compute-ffi`](crates/zero-compute-ffi)** | Panic-shielded C-ABI FFI gateway (`zero_compute.dll`, header in [`include/zero_compute.h`](include/zero_compute.h)); optional `graphics` feature | .NET / Python / C interop ([`samples/`](samples)) |

---

## Installation

```toml
[dependencies]
zero-tensor = { git = "https://github.com/kzxl/ZeroCompute-rs.git", tag = "v0.1.0" }
zero-dsp = { git = "https://github.com/kzxl/ZeroCompute-rs.git", tag = "v0.1.0" }
zero-tinyai = { git = "https://github.com/kzxl/ZeroCompute-rs.git", tag = "v0.1.0" }
```

---

## Build & Test

```powershell
cargo test --workspace

# Build C-ABI shared library (add `--features graphics` to include zero-graphics-ffi)
cargo build --release -p zero-compute-ffi
```

See [`samples/c_sample`](samples/c_sample) and [`samples/python_sample`](samples/python_sample) for native FFI examples.

---

## License

Licensed under the [MIT License](LICENSE).
