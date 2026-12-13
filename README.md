# cis-readout-repro

English | [中文](README.zh-CN.md)

This repository collects transistor-level reproductions of readout circuits in camera CMOS image sensors (CIS). Each reproduction is based on published papers, covers the complete readout chain from the pixel and column line to the analog-to-digital converter, and is verified against the metrics reported in the original work.

Each subdirectory corresponds to one sensor and contains a transistor-level schematic, a device parameter table and the main performance results.

| Directory | Sensor | Readout architecture | References | Status |
|---|---|---|---|---|
| [A1](A1/) | Sony A1 (IMX610) | Column-parallel kT/C-cancelling S/H + second-order CT ΔΣ ADC | Okada et al., ISSCC 2021; JSSC 2021 | Completed |
| [A9III](A9III/) | Sony A9 III | Pixel-parallel single-slope ADC, global shutter | Kainuma et al., ISSCC 2025; Sakakibara et al., JSSC 2025 | Completed |
| [A7V](A7V/) | Sony A7 V | Column-parallel single-slope ADC with dual conversion gain and digital CDS | Sony US 8,749,424 B2; camera measurements | Completed |
| [Hung2023](Hung2023/) | Sony 7.3 Mpixel stacked prototype | Column-parallel gain-adaptive single-slope ADC with S&H attenuation and dual conversion gain | Hung et al., VLSI 2023 | Completed |

If you find this work useful, please consider giving it a ⭐ star.

## License

[MIT](LICENSE)
