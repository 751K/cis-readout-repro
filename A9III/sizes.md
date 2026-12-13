# A9 III device dimensions and connections

English | [中文](sizes.zh-CN.md) · Back to [README](README.md)

This table describes the 17 transistors in the simulated pixel and comparator. W and L are in µm. Device sizes are reproduction choices. Body terminals connect to GND for NMOS, 2.9 V for thick-oxide PMOS, and 1.1 V for core PMOS.

| Device | Type | Model | W (µm) | L (µm) | Drain | Gate | Source |
|---|---|---|---:|---:|---|---|---|
| MTG | NMOS | `nch_33` | 0.4 | 0.4 | FD | TG | PD |
| MFDG | NMOS | `nch_33` | 0.4 | 0.4 | DC | FDG | FD |
| MRST | NMOS | `nch_33` | 0.4 | 0.4 | DC | RST | VCR |
| MA | NMOS | `nch_33` | 0.4 | 0.4 | VCR | FD | COM |
| MR | NMOS | `nch_33` | 0.4 | 0.4 | VCL | REF | COM |
| MB | NMOS | `nch_33` | 0.5 | 2 | COM | VB | GND |
| MPL | PMOS | `pch_25od33` | 1 | 1 | VCL | VCL | VDDH |
| MPR | PMOS | `pch_25od33` | 1 | 1 | VCR | VCL | VDDH |
| MP2 | PMOS | `pch_25od33` | 1 | 1 | XD | VCR | VDDH |
| MN2 | NMOS | `nch_25od33` | 1 | 0.6 | XD | VDDL | VPFB |
| MINI | NMOS | `nch` | 0.24 | 0.1 | VPFB | INI | GND |
| MPI2 | PMOS | `pch` | 0.24 | 0.1 | NPF | INI2 | VDDL |
| MPF | PMOS | `pch` | 0.24 | 0.1 | VPFB | VCO | NPF |
| MPA | PMOS | `pch` | 0.15 | 0.3 | NOR1 | FORCE | VDDL |
| MPB | PMOS | `pch` | 0.15 | 0.3 | VCO | VPFB | NOR1 |
| MNA | NMOS | `nch` | 0.6 | 0.04 | VCO | VPFB | GND |
| MNB | NMOS | `nch` | 0.6 | 0.04 | VCO | FORCE | GND |

## Capacitors

| Element | Terminals | Capacitance (fF) | Role |
|---|---|---:|---|
| CFD | FD–GND | 1.837 | Added FD capacitance, calibrated to conversion gain |
| CDC | DC–GND | 2.716 | Added DC node capacitance, calibrated to conversion gain |
| CCL | VCL–GND | 5.7 | Estimated Cu–Cu capacitance |
| CCR | VCR–GND | 5.7 | Estimated Cu–Cu capacitance |
| C2ND | VPFB–GND | 11.4 | Additional VPFB capacitance reported in the paper (a low-Vth NMOS capacitor in the chip; modeled as linear) |
| CVCO | VCO–GND | 1 | Assumed NOR output load |

## Equivalent output resistance

| Element | Terminals | Value | Role |
|---|---|---:|---|
| RO | VCL–VCR | 40 MΩ | Noiseless resistor that lowers the first-stage gain at the decision instant (dVCR/dREF) from about 17 to about 4.5. Its value is fitted to the measured read noise; see [Completed parameter](README.md#completed-parameter). |

## Bias and operating conditions

- VDDH is 2.9 V and VDDL is 1.1 V. The PD node is held at 1.0 V.
- VB is approximately 0.484 V, selected for a nominal 25 nA tail bias. The noise runs use 60 °C.
- REF starts at 1.9 V during auto-zero. Conversion starts with REF 0.15 V above the post-reset FD level, at most 85% of the reset ramp.
- MTG's drain and MFDG's source share one FD diffusion, and MFDG's drain and MRST's drain share one DC diffusion: each of these terminals gets half of the device model's default junction area and perimeter.
- RST and FDG use a 3.3 V high level. TG is held at 0 V and an exponential current pulse injects the selected charge into FD.
- INI and INI2 use the 1.1 V logic domain. FORCE is held low and saturation is handled in the model when the signal ramp ends.
- C1st and additional discrete VPFB parasitic capacitance are set to zero. The MOS models contribute device capacitance.

## Latches and repeater (one bit)

This section covers the separate transistor-level model of one bit of the pixel latches and the repeater; see [Latches and repeater](README.md#latches-and-repeater). All devices are TSMC 40 nm LP core devices (`nch`, `pch`) at VDDL = 1.1 V; L = 0.04 µm unless noted. Sizes are reproduction choices.

| Block | Devices | W (µm) |
|---|---|---|
| Latch bit (Figure 8) | Transmission gate T: NMOS and PMOS, L = 1.0 µm | 0.15 / 0.15 |
| | Inverter and clocked inverter (L) | 0.15 / 0.15 |
| Latch control (Figure 9), per pixel and channel | Inverters | 0.2 / 0.4 |
| | NOR gates (series PMOS 0.8) | 0.2 / 0.8 |
| Repeater bit (Figure 10) | TSPC flip-flop with input inverter (11 devices) | 0.3 / 0.6 |
| | Write and read buffers: inverter + tri-state inverter | 0.6 / 1.2 |

W is given as NMOS / PMOS.

| Element | Value | Basis |
|---|---:|---|
| LBL capacitance | 65.8 fF | 144 ADCs × 1.485 µm = 214 µm of wire at 0.2 fF/µm, plus 287 off transmission gates at 0.08 fF |
| MBL capacitance per stage | 42.8 fF | One cluster height of wire, 214 µm at 0.2 fF/µm |
