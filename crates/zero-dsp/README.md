# `zero-dsp`

Real-time Digital Signal Processing suite (`#![no_std]` capable).

## Capabilities

- **`filter`**: 2nd-order IIR `ButterworthLowPass` filter and compile-time `MovingAverage`
- **`kalman`**: 1D linear Kalman filter for sensor fusion
- **`fft`**: Radix-2 Cooley-Tukey `Radix2Fft` (`Complex64`) for vibration spectrum analysis

## Usage

```toml
[dependencies]
zero-dsp = { git = "https://github.com/kzxl/ZeroCompute-rs.git", tag = "v0.1.0" }
```
