# Hung 2023 device dimensions and connections

English | [中文](sizes.zh-CN.md) · Back to [README](README.md)

This file lists every element of the simulated column. W and L are in µm. All sizes are reproduction choices; the paper gives only the topology. Body terminals connect to GND for NMOS, to 3.15 V for thick-oxide PMOS and to 1.8 V for core PMOS.

## Pixel and column line (pixel layer)

The pixel layer uses TSMC 65 nm 3.3 V devices in place of the paper's 90 nm pixel process.

| Device | Type | Model | W | L | Drain | Gate | Source |
|---|---|---|---:|---:|---|---|---|
| MTG | NMOS | `nch_33` | 0.4 | 0.4 | FD | TRG1 | PD1 |
| MTG2 | NMOS | `nch_33` | 0.4 | 0.4 | FD | TRG2 | PD2 |
| MFDG | NMOS | `nch_33` | 0.4 | 0.4 | DC | FDG | FD |
| MRST | NMOS | `nch_33` | 0.4 | 0.4 | VRST | RST | DC |
| MSF | NMOS | `nch_33` | 0.6 | 0.5 | VDD | FD | S5 |
| MSEL | NMOS | `nch_33` | 0.6 | 0.4 | S5 | SEL | A0 |
| MBA | NMOS | `nch_33` | 4 | 4 | COL | VBN | GND |

- **Shared diffusions.** FD is one diffusion that serves as the drain of MTG and MTG2 and the source of MFDG; DC is one diffusion that serves as the drain of MFDG and the drain of MRST. Each shared terminal gets an equal share of the default junction area and perimeter of one terminal (one third on FD, one half on DC).
- **Photodiodes.** The photodiodes are not simulated. Charge transfer is modeled as a current injected into FD during the TRG1 pulse; MTG and MTG2 stay off and contribute only their capacitance and leakage.
- **Load.** MBA sits at the Cu–Cu bond (node COL) and sinks 4 µA; VBN is solved for that current.

| Element | Terminals | Value | Role |
|---|---|---:|---|
| CFDP | FD–GND | 0.960 fF | Added FD capacitance, calibrated to 86 µV/e⁻ |
| CDC | DC–GND | 6.477 fF | Added DC capacitance, calibrated to 17 µV/e⁻ |
| RA0–RA5 | A0 → A1 → … → COL | 1.07 kΩ each | Half column line, 10 mm in six segments (640 Ω/mm) |
| CA0 | A0–GND | 122 fF | Half segment: wire (120 fF/mm) and 400 off-state select drains |
| CA1–CA5 | A1…A5–GND | 244 fF each | One segment |
| CAB | COL–GND | 132 fF | Half segment and 10 fF bond |

The column line is split at mid-array, so each half (2403 rows × 4.16 µm ≈ 10 mm) has its own bond and ADC; the simulated pixel sits at the far end of its half.

## Noise-cancelling S&H (logic layer, Fig. 2c of [1])

TSMC 40 nm LP 2.5 V devices overdriven to 3.3 V (`nch_25od33`, `pch_25od33`), supply VDDH = 3.15 V. The amplifier and network are the ones used in the [A1 reproduction](../A1/).

| Device | Type | W | L | Drain | Gate | Source |
|---|---|---:|---:|---|---|---|
| SIN | NMOS | 1 | 0.6 | COL | PHB | HA |
| SSPL | NMOS | 1 | 0.6 | HO | PSPL | HG |
| SFB | NMOS | 1 | 0.6 | HO | PFB | HN |
| SHOLD | NMOS | 1 | 0.6 | HA | PHOLD | HO |
| HAT | PMOS | 4 | 2 | HS | VBSH | VDDH |
| HAA | PMOS | 4 | 2 | HD | VCMSH | HS |
| HAB | PMOS | 4 | 2 | HO | HG | HS |
| HAN | NMOS | 1 | 4 | HD | HD | GND |
| HAM | NMOS | 1 | 4 | HO | HD | GND |

| Element | Terminals | Value | Role |
|---|---|---:|---|
| HCS | HA–HG | 500 fF | Sampling capacitor |
| HCF1, HCF2, HCF3 | HG–HM, HM–HN, HM–GND | 50 fF each | Noise-cancelling feedback network |
| HCO | HO–GND | 100 fF | Output load |
| HCPA, HCPG, HCPN, HCPS, HCPD | HA, HG, HN, HS, HD to GND | 5, 3, 2, 2, 2 fF | Parasitics (not drawn in the schematic) |

Bias: tail current 1 µA (VBSH solved for it); VCMSH = 1.0 V.

## Input capacitors and selectors (Fig. 2b of [1])

| Device | Type | W | L | Drain | Gate | Source |
|---|---|---:|---:|---|---|---|
| SXS | NMOS `nch_25od33` | 2 | 0.6 | COL | XSP | XS |
| SXSH | NMOS `nch_25od33` | 2 | 0.6 | HO | XSH | XS |
| SXL | NMOS `nch_25od33` | 2 | 0.6 | COL | XLP | XL |
| SXLH | NMOS `nch_25od33` | 2 | 0.6 | HO | XLH | XL |

| Element | Terminals | Value | Role |
|---|---|---:|---|
| CS | XS–CIN | 100 fF | C_S |
| CL | XL–CIN | 100 fF | C_L; C_S = C_L gives the 1/2 attenuation implied by the 13-bit counter plus Flag |
| CRAMP | SLOPE–CIN | 200 fF | Ramp coupling; equal to C_S + C_L, so 1 V of ramp moves CIN as much as 1 V of column signal |
| CINP | CIN–GND | 10 fF | Comparator input parasitic |
| CXS, CXL | XS, XL to GND | 5 fF each | Switch-node parasitics |

The selectors are break-before-make with a 5 ns gap.

## Comparator (logic layer, completed)

The paper shows only a comparator symbol. The model uses the common Sony column comparator structure of [2]: an NMOS pair with a PMOS mirror, one auto-zero switch on each input, and a PMOS common-source second stage. TSMC 40 nm LP 1.8 V core devices (`nch_18`, `pch_18`), VDDA = 1.8 V.

| Device | Type | W | L | Drain | Gate | Source |
|---|---|---:|---:|---|---|---|
| MT | NMOS | 2 | 1 | TAIL | VBT | GND |
| M1 | NMOS | 4 | 0.5 | O1A | CIN | TAIL |
| M2 | NMOS | 4 | 0.5 | O1 | CR | TAIL |
| M3 | PMOS | 2 | 1 | O1A | O1A | VDDA |
| M4 | PMOS | 2 | 1 | O1 | O1A | VDDA |
| MAZ1 | NMOS | 0.5 | 0.15 | CIN | AZ | O1A |
| MAZ2 | NMOS | 0.5 | 0.15 | CR | AZ | O1 |
| M5 | PMOS | 1 | 1 | O2 | O1 | VDDA |
| M6 | NMOS | 1 | 1 | O2 | VB2 | GND |

| Element | Terminals | Value | Role |
|---|---|---:|---|
| CREF | CR–GND | 400 fF | Reference-side hold capacitor |
| CO1 | O1–GND | 200 fF | First-stage band limit, chosen at the read-noise minimum for the given timing |
| CO2 | O2–GND | 20 fF | Second-stage load |
| CTL, CO1A | TAIL, O1A to GND | 5 fF each | Parasitics (not drawn) |

Bias: tail 2 µA, second stage 1 µA (VBT, VB2 solved for these currents).

## Rails

| Rail | Value | Source |
|---|---|---|
| VDD (pixel) | 2.8 V | Assumed, as in the A1 reproduction |
| VRST | 2.3 V | Assumed, as in the A1 reproduction |
| RST, FDG, SEL high | 3.3 V | Assumed, as in the A1 reproduction (above the paper's highest supply, 3.15 V) |
| TRG low, TRG2 | 0 V | Assumed |
| VDDH (S&H, selectors) | 3.15 V | Paper supply |
| VDDA (comparator) | 1.8 V | Paper supply |
