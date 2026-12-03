# `zero-compute-ffi`

Universal panic-shielded C-ABI FFI gateway (`zc_*`) producing `zero_compute.dll` / `libzero_compute.so` / `libzero_compute.a`.

## Features

- Default: Exports core compute, SIMD, and tensor C-ABI functions (`include/zero_compute.h`).
- `graphics` *(optional)*: Re-exports `zero-graphics-ffi` (`zg_*`) symbols from `ZeroMedia-rs` into the same shared library.

## Building

```powershell
cargo build --release -p zero-compute-ffi
# Optional: include ZeroMedia graphics kernels
cargo build --release -p zero-compute-ffi --features graphics
```
