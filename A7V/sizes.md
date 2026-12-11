# Sony A7 V (IMX910) Readout Chain: Device Parameters

English | [中文](sizes.zh-CN.md)

This file lists every device in the baseline-13 simulation netlist with its size and connections. The tables are generated from the netlist exported at the DG HCG ISO 400 operating point; values that change with the operating point are noted. Device names follow the schematics in [canvas/](canvas/). Repeated structures (DAC segments, gate drivers, supply regulators) are listed once per type.

Device models: `nch_33` is a 65 nm 3.3 V I/O transistor, used for the pixel layer. `nch_25od33` and `pch_25od33` are 40 nm LP 2.5 V transistors operated at 3.3 V. `nch_18` and `pch_18` are 40 nm LP 1.8 V transistors. W and L are per finger; m is the multiplier.

The netlist contains 482 device instances, which expand to 86315 transistors when multipliers are counted.

<img src="figures/schematic.svg" alt="Top-level schematic" width="100%">

## 1. Pixel and Column Line

Two photodiodes share the floating diffusion FD. MFDG connects FD to the DC node to select the low conversion gain; MRST resets FD through the DC node. MSF and MSF2 are parallel source followers that drive the column line through MSEL; MSEL2 (gate held low) represents the row-select device to the second column line. MBA is the column bias current source, biased by VBN. MTG2 has the same size as MTG.

| Device | Type | Model | W (µm) | L (µm) | m | Drain | Gate | Source |
|---|---|---|---|---|---|---|---|---|
| MTG | NMOS | `nch_33` | 0.4 | 0.4 | 1 | FD | TRG | PD |
| MFDG | NMOS | `nch_33` | 0.42 | 0.5 | 1 | DC | FDG | FD |
| MRST | NMOS | `nch_33` | 0.42 | 0.5 | 1 | VRST | RST | DC |
| MSF | NMOS | `nch_33` | 0.93 | 0.55 | 1 | VPIX | FD | S5 |
| MSF2 | NMOS | `nch_33` | 0.93 | 0.55 | 1 | VPIX | FD | S5 |
| MSEL | NMOS | `nch_33` | 0.93 | 0.5 | 1 | S5 | SEL | A0 |
| MSEL2 | NMOS | `nch_33` | 0.93 | 0.5 | 1 | S5 | VSS | VCOLB |
| MBA | NMOS | `nch_33` | 1 | 4 | 1 | AB | VBN | VSS |

The modeled column line is 23.83 mm long and is represented by 12 RC segments, with the comparator connected at the center node AB. CA and CAS include the drain junctions of the remaining 1,168 row-select transistors.

| Name | Nodes | Value |
|---|---|---|
| RA0 | A0 – A1 | 637 Ω |
| RA1 | A1 – A2 | 637 Ω |
| RA2 | A2 – A3 | 637 Ω |
| RA3 | A3 – A4 | 637 Ω |
| RA4 | A4 – A5 | 637 Ω |
| RA5 | A5 – AB | 637 Ω |
| RA6 | AB – AS1 | 637 Ω |
| RA7 | AS1 – AS2 | 637 Ω |
| RA8 | AS2 – AS3 | 637 Ω |
| RA9 | AS3 – AS4 | 637 Ω |
| RA10 | AS4 – AS5 | 637 Ω |
| RA11 | AS5 – AS6 | 637 Ω |

| Name | Nodes | Value |
|---|---|---|
| CFDP | FD – VSS | 1 aF |
| CDC | DC – VSS | 9.96 fF |
| CA0 | A0 – VSS | 185 fF |
| CA1 | A1 – VSS | 370 fF |
| CA2 | A2 – VSS | 370 fF |
| CA3 | A3 – VSS | 370 fF |
| CA4 | A4 – VSS | 370 fF |
| CA5 | A5 – VSS | 370 fF |
| CAB | AB – VSS | 380 fF |
| CAS1 | AS1 – VSS | 370 fF |
| CAS2 | AS2 – VSS | 370 fF |
| CAS3 | AS3 – VSS | 370 fF |
| CAS4 | AS4 – VSS | 370 fF |
| CAS5 | AS5 – VSS | 370 fF |
| CAS6 | AS6 – VSS | 185 fF |

## 2. Reset Sample-and-Hold

The two reset S&H circuits have identical netlists. H holds the reset level for ES and for the DG high-conversion-gain branch; L holds the DG low-conversion-gain reset level. EFCS converts its reset level directly. The amplifier is a single-ended NMOS common-source stage (HAB) with a PMOS load (HAM) biased from VBSHP. Capacitors named `HCP*` are parasitic estimates.

| Device | Type | Model | W (µm) | L (µm) | m | Drain | Gate | Source |
|---|---|---|---|---|---|---|---|---|
| SINH | NMOS | `nch_25od33` | 1 | 0.6 | 1 | AB | PHB | HA |
| SSPLH | NMOS | `nch_25od33` | 1 | 0.6 | 1 | HO | PSPL | HG |
| SFBH | NMOS | `nch_25od33` | 1 | 0.6 | 1 | HO | PFB | HN |
| SHOLDH | NMOS | `nch_25od33` | 1 | 0.6 | 1 | HA | PHOLD | HO |
| HABH | NMOS | `nch_25od33` | 16 | 2 | 1 | HO | HG | VSS |
| HAMH | PMOS | `pch_25od33` | 4 | 4 | 1 | HO | VBSHP | VDDH |
| SINL | NMOS | `nch_25od33` | 1 | 0.6 | 1 | AB | PHB2 | HA2 |
| SSPLL | NMOS | `nch_25od33` | 1 | 0.6 | 1 | HO2 | PSPL2 | HG2 |
| SFBL | NMOS | `nch_25od33` | 1 | 0.6 | 1 | HO2 | PFB2 | HN2 |
| SHOLDL | NMOS | `nch_25od33` | 1 | 0.6 | 1 | HA2 | PHOLD2 | HO2 |
| HABL | NMOS | `nch_25od33` | 16 | 2 | 1 | HO2 | HG2 | VSS |
| HAML | PMOS | `pch_25od33` | 4 | 4 | 1 | HO2 | VBSHP | VDDH |

| Name | Nodes | Value |
|---|---|---|
| HCSH | HA – HG | 300 fF |
| HCF1H | HG – HM | 50 fF |
| HCF2H | HM – HN | 50 fF |
| HCF3H | HM – VSS | 50 fF |
| HCOH | HO – VSS | 500 fF |
| HCPAH | HA – VSS | 5 fF |
| HCPGH | HG – VSS | 3 fF |
| HCPNH | HN – VSS | 2 fF |
| HCSL | HA2 – HG2 | 300 fF |
| HCF1L | HG2 – HM2 | 50 fF |
| HCF2L | HM2 – HN2 | 50 fF |
| HCF3L | HM2 – VSS | 50 fF |
| HCOL | HO2 – VSS | 500 fF |
| HCPAL | HA2 – VSS | 5 fF |
| HCPGL | HG2 – VSS | 3 fF |
| HCPNL | HN2 – VSS | 2 fF |

## 3. Column Input and Ramp Coupling

Six switches select what the two input capacitors C_S and C_L see: the column line (SXS, SXL), the H reset S&H (SXSH, SXLH) or the L reset S&H (SXS2, SXL2). C_RAMP couples the ramp. In DG HCG the coarse gain steps add C_RAMP2 (67 fF, via SM2) and C_RAMP4 (134 fF, via SM4), giving 67 / 134 / 268 fF; the ISO 400 netlist uses 67 fF only.

| Device | Type | Model | W (µm) | L (µm) | m | Drain | Gate | Source |
|---|---|---|---|---|---|---|---|---|
| SXS | NMOS | `nch_25od33` | 2 | 0.6 | 1 | AB | XSP | XS |
| SXSH | NMOS | `nch_25od33` | 2 | 0.6 | 1 | HO | XSH0 | XS |
| SXS2 | NMOS | `nch_25od33` | 2 | 0.6 | 1 | HO2 | XSH2 | XS |
| SXL | NMOS | `nch_25od33` | 2 | 0.6 | 1 | AB | XLP | XL |
| SXLH | NMOS | `nch_25od33` | 2 | 0.6 | 1 | HO | XLH | XL |
| SXL2 | NMOS | `nch_25od33` | 2 | 0.6 | 1 | HO2 | XLH2 | XL |

| Name | Nodes | Value |
|---|---|---|
| CS | XS – CIN | 100 fF |
| CL | XL – CIN | 100 fF |
| CRAMP | SLOPE – CIN | 67 fF |
| CINP | CIN – VSS | 10 fF |
| CXS | XS – VSS | 5 fF |
| CXL | XL – VSS | 5 fF |

## 4. Comparator

The comparator follows the two-stage structure of Sony US 8,749,424 B2. The first stage is an NMOS differential pair with PMOS loads and the auto-zero switches MAZ1 and MAZ2. The second stage is a PMOS common-source stage M5 with an NMOS current source M6, whose gate is self-biased through MAZ3 and C521. MCLP clamps O1 after the decision. CO1 limits the first-stage bandwidth and scales inversely with the ramp slope: 154 fF at ES ISO 1000 and 231 fF in DG HCG.

| Device | Type | Model | W (µm) | L (µm) | m | Drain | Gate | Source |
|---|---|---|---|---|---|---|---|---|
| MT | NMOS | `nch_18` | 2 | 1 | 1 | TAIL | VBT | VSS |
| M1 | NMOS | `nch_18` | 32 | 1 | 1 | O1A | CIN | TAIL |
| M2 | NMOS | `nch_18` | 32 | 1 | 1 | O1 | CR | TAIL |
| M3 | PMOS | `pch_18` | 1 | 3 | 1 | O1A | O1A | VDDA |
| M4 | PMOS | `pch_18` | 0.9 | 3 | 1 | O1 | O1A | VDDA |
| MLA | PMOS | `pch_18` | 0.5 | 3 | 1 | O1 | O1 | VDDA |
| MAZ1 | NMOS | `nch_18` | 0.5 | 0.15 | 1 | CIN | AZ | O1A |
| MAZ2 | NMOS | `nch_18` | 0.5 | 0.15 | 1 | CR | AZ | O1 |
| M5 | PMOS | `pch_18` | 2 | 3 | 1 | O2 | O1 | VDDA |
| M6 | NMOS | `nch_18` | 1 | 16 | 1 | O2 | N6G | VSS |
| MAZ3 | NMOS | `nch_18` | 0.5 | 0.15 | 1 | O2 | AZ | N6G |
| MCLP | PMOS | `pch_18` | 0.5 | 0.15 | 1 | VSS | O2 | O1 |

| Name | Nodes | Value |
|---|---|---|
| CREF | CR – VSS | 277 fF |
| CO1 | O1 – VDDA | 231 fF (DG HCG) |
| C530 | O1 – O2 | 10 aF |
| C521 | N6G – VSS | 50 fF |
| CO2 | O2 – VSS | 5 fF |
| CTL | TAIL – VSS | 5 fF |
| CO1A | O1A – VSS | 5 fF |

## 5. Column Bias

VBN biases all column current sources; VBSHP biases both reset S&H loads and follows VDDH through CBS. VBT biases the comparator tail and is buffered by a five-transistor OTA in unity gain (MP1/MP2, MA1/MA2, MTT). VTB is an ideal reference.

| Device | Type | Model | W (µm) | L (µm) | m | Drain | Gate | Source |
|---|---|---|---|---|---|---|---|---|
| MBN | NMOS | `nch_33` | 16 | 4 | 1 | VBN | VBN | VSS |
| MBS | PMOS | `pch_25od33` | 64 | 4 | 1 | VBSHP | VBSHP | VDDH |
| MBT | NMOS | `nch_18` | 2 | 8 | 1 | VBTR | VBTR | VSS |
| MA1 | NMOS | `nch_18` | 100 | 0.5 | 1 | TBT_X | VBTR | TBT_S |
| MA2 | NMOS | `nch_18` | 100 | 0.5 | 1 | VBT | VBT | TBT_S |
| MP1 | PMOS | `pch_18` | 100 | 0.5 | 1 | TBT_X | TBT_X | VDDA |
| MP2 | PMOS | `pch_18` | 100 | 0.5 | 1 | VBT | TBT_X | VDDA |
| MTT | NMOS | `nch_18` | 100 | 1 | 1 | TBT_S | TBT_VB | VSS |

| Name | Nodes | Value |
|---|---|---|
| RBN | VDDH – VBN | 17.6 kΩ |
| RBS | VBSHP – VSS | 3.79 kΩ |
| RBT | VDDA – VBTR | 102 kΩ |

| Name | Nodes | Value |
|---|---|---|
| CBN | VBN – VSS | 190 pF |
| CBS | VBSHP – VDDH | 1.52 nF |
| CBT | VBT – VSS | 190 pF |
| CBTX | TBT_X – VSS | 5 fF |
| CBTS | TBT_S – VSS | 5 fF |

## 6. Ramp DAC

The ramp is generated by an NMOS current-steering DAC that drives the ramp bus directly. Each segment has a switch pair MD/MX (to SLOPE and DUMP, respectively), a cascode MC and a long-channel current source MI. The lower 8 bits are binary-weighted; the upper bits are 63 thermometer segments of 256 units each.

| Segment | MD / MX W (µm) | MC / MI W (µm) | m | Unit weight |
|---|---|---|---|---|
| B0 | 0.5 | 0.5 | 1 | 0.5 |
| B1 | 1 | 0.5 | 1 | 0.5 |
| B2 | 2 | 1 | 1 | 1 |
| B3 | 2 | 1 | 2 | 2 |
| B4 | 2 | 1 | 4 | 4 |
| B5 | 2 | 1 | 8 | 8 |
| B6 | 2 | 1 | 16 | 16 |
| B7 | 2 | 1 | 32 | 32 |
| B8 | 2 | 1 | 64 | 64 |
| B9 | 2 | 1 | 128 | 128 |
| T1–T63 | 2 | 1 | 256 | 256 each |

B0 and B1 are the two fractional branches. Their design values are 1/4 and 1/2 unit, but because of the 0.5 µm minimum width both are 1/2 unit in the netlist. This affects only steps smaller than one code.

Unit-cell connections (segment B2 shown):

| Device | Type | Model | W (µm) | L (µm) | m | Drain | Gate | Source |
|---|---|---|---|---|---|---|---|---|
| MDB2 | NMOS | `nch_25od33` | 2 | 0.6 | 1 | SLOPE | S2 | B2_X |
| MXB2 | NMOS | `nch_25od33` | 2 | 0.6 | 1 | DUMP | SB2 | B2_X |
| MCB2 | NMOS | `nch_25od33` | 1 | 1 | 1 | B2_X | CASC | B2_Y |
| MIB2 | NMOS | `nch_25od33` | 1 | 32 | 1 | B2_Y | BIAS | VSS |

Reference and bias devices. H and L are the two references used by the DG HCG and LCG conversions; ES and EFCS use H only.

| Device | Type | Model | W (µm) | L (µm) | m | Drain | Gate | Source |
|---|---|---|---|---|---|---|---|---|
| MRBH | PMOS | `pch_25od33` | 10 | 1 | 400 | REFH | RBBH | DAC_VDD |
| MRFH | PMOS | `pch_25od33` | 10 | 0.6 | 400 | VSS | REFGH | REFH |
| MDMH | NMOS | `nch_25od33` | 10 | 1 | 400 | REFH | DLH | VSS |
| MSH | PMOS | `pch_25od33` | 10 | 0.6 | 2000 | TOP | SWH | REFH |
| MSLH | PMOS | `pch_25od33` | 10 | 0.6 | 2000 | LTH | SWH | REFH |
| MRBMH | PMOS | `pch_25od33` | 10 | 1 | 25 | RBBH | RBBH | DAC_VDD |
| MRBL | PMOS | `pch_25od33` | 10 | 1 | 400 | REFL | RBBL | DAC_VDD |
| MRFL | PMOS | `pch_25od33` | 10 | 0.6 | 400 | VSS | REFGL | REFL |
| MDML | NMOS | `nch_25od33` | 10 | 1 | 400 | REFL | DLL | VSS |
| MSL | PMOS | `pch_25od33` | 10 | 0.6 | 2000 | TOP | SWL | REFL |
| MSLL | PMOS | `pch_25od33` | 10 | 0.6 | 2000 | LTL | SWL | REFL |
| MRBML | PMOS | `pch_25od33` | 10 | 1 | 25 | RBBL | RBBL | DAC_VDD |
| MBMI | NMOS | `nch_25od33` | 1 | 32 | 1024 | BIAS | BIAS | VSS |

| Name | Nodes | Value |
|---|---|---|
| RBREF | DAC_VDD – BIAS | 1.41 kΩ |
| RC1 | DAC_VDD – CASC | 19.7 kΩ |
| RC2 | CASC – VSS | 20.3 kΩ |
| R1H | DAC_VDD – REFGH | 24.8 kΩ |
| R2H | REFGH – VSS | 16.7 kΩ |
| R1L | DAC_VDD – REFGL | 29.6 kΩ |
| R2L | REFGL – VSS | 15.1 kΩ |
| RBMH | RBBH – VSS | 1.31 kΩ |
| RBML | RBBL – VSS | 1.31 kΩ |
| RLOADH | SLOPE – LTH | 60.1 Ω |
| RLOADL | SLOPE – LTL | 59.4 Ω |
| RDUMP | DUMP – TOP | 33.6 Ω |

| Name | Nodes | Value |
|---|---|---|
| CCASC | CASC – VSS | 1 nF |
| CLVLH | REFGH – VSS | 1 nF |
| CLVLL | REFGL – VSS | 1 nF |
| CEXTH | REFH – VSS | 10 µF |
| CEXTL | REFL – VSS | 10 µF |
| CLTH | LTH – VSS | 1 pF |
| CLTL | LTL – VSS | 1 pF |
| CTOP | TOP – VSS | 20 pF |
| CDUMP | DUMP – VSS | 50 pF |
| CBUS | SLOPE – VSS | 178 pF |

C_BUS represents the total capacitance on the ramp bus of the series C_RAMP and C_IN of all other columns.

## 7. Supply Regulators

Each supply rail comes from a board-level PMOS LDO with the same topology (shown for VDDA): a five-transistor error amplifier (M1–M4, tail MT), a gain stage MN with load RG, and the pass device MP. RR/MR and RF/CF form the filtered reference; RTB/MTB set the tail bias; R1/R2 set the output; RESR/COUT model the output capacitor.

| Device | Type | Model | W (µm) | L (µm) | m | Drain | Gate | Source |
|---|---|---|---|---|---|---|---|---|
| MR | NMOS | `nch_25od33` | 10 | 2 | 1 | REF | REF | VSS |
| MTB | PMOS | `pch_25od33` | 1000 | 1 | 1 | TB | TB | VIN |
| MT | PMOS | `pch_25od33` | 1000 | 1 | 50 | TAIL | TB | VIN |
| M1 | PMOS | `pch_25od33` | 1000 | 1 | 4 | X | REFF | TAIL |
| M2 | PMOS | `pch_25od33` | 1000 | 1 | 4 | Y | FB | TAIL |
| M3 | NMOS | `nch_25od33` | 100 | 8 | 1 | X | X | VSS |
| M4 | NMOS | `nch_25od33` | 100 | 8 | 1 | Y | X | VSS |
| MN | NMOS | `nch_25od33` | 60 | 1 | 1 | G | Y | VSS |
| MP | PMOS | `pch_25od33` | 10 | 0.6 | 3386 | VDDA | G | VIN |

| Name | Nodes | Value |
|---|---|---|
| RR | VIN – REF | 68.4 kΩ |
| RF | REF – REFF | 1 MΩ |
| RTB | TB – VSS | 81.5 kΩ |
| RG | VIN – G | 333 Ω |
| R1 | VDDA – FB | 50.9 kΩ |
| R2 | FB – VSS | 39.1 kΩ |
| RESR | VDDA – ESR | 10 mΩ |
| RLOAD | VDDA – VSS | 10.6 Ω |

| Name | Nodes | Value |
|---|---|---|
| CF | REFF – VSS | 1 µF |
| CFF | VDDA – FB | 10 nF |
| COUT | ESR – VSS | 10 µF |
| CX | X – VSS | 10 fF |
| CY | Y – VSS | 10 fF |
| CG | G – VSS | 10 fF |
| CTAIL | TAIL – VSS | 10 fF |
| CTB | TB – VSS | 10 fF |
| CFB | FB – VSS | 10 fF |

All rails use the amplifier sizes above and differ only in the following values:

| Rail | VIN | VOUT | MP m | RR | RTB | R1 | R2 | Load |
|---|---|---|---|---|---|---|---|---|
| VPIX | 3.15 V | 2.80 V | 1016 | 118 kΩ | 131 kΩ | 101 kΩ | 39.1 kΩ | 50 Ω |
| VRST | 2.65 V | 2.30 V | 170 | 93.4 kΩ | 106 kΩ | 75.9 kΩ | 39.1 kΩ | — |
| VDDA | 2.15 V | 1.80 V | 3386 | 68.4 kΩ | 81.5 kΩ | 50.9 kΩ | 39.1 kΩ | 10.6 Ω |
| VDDH | 3.5 V | 3.15 V | 1016 | 136 kΩ | 149 kΩ | 118 kΩ | 39.1 kΩ | 56.2 Ω |
| DAC_VDD | 3.5 V | 3.15 V | 1185 | 136 kΩ | 149 kΩ | 118 kΩ | 39.1 kΩ | — |
| VDRV_3300 | 3.65 V | 3.30 V | 170 | 143 kΩ | 156 kΩ | 126 kΩ | 39.1 kΩ | — |
| VDRV_3600 | 3.95 V | 3.60 V | 170 | 158 kΩ | 171 kΩ | 141 kΩ | 39.1 kΩ | — |

VOUT = (R1 + R2) × 20 µA. The load resistor stands for the DC current of the other columns on that rail; "—" means the rail feeds only the modeled circuit.

## 8. Gate Drivers

The pixel row lines and column control lines are driven by two-stage CMOS inverters from ideal logic inputs. Each driver supply is connected through a 1 Ω grid resistor and decoupled with 100 nF. C_L is the line load; C_M is the intermediate-node capacitance.

| Driver | Output | Supply | N1 | P1 | N2 | P2 | C_M | C_L |
|---|---|---|---|---|---|---|---|---|
| RST | RST | VDRV_3300 | 1.25/0.6 ×1 | 10/0.6 ×2 | 10/0.6 ×5 | 10/0.6 ×16 | 657 fF | 14.7 pF |
| FDG | FDG | VDRV_3600 | 1.25/0.6 ×1 | 10/0.6 ×2 | 10/0.6 ×5 | 10/0.6 ×15 | 627 fF | 14.7 pF |
| PHBH | PHB | VDDH | 10/0.6 ×3 | 10/0.6 ×8 | 10/0.6 ×17 | 10/0.6 ×58 | 2.34 pF | 53.3 pF |
| PSPLH | PSPL | VDDH | 10/0.6 ×3 | 10/0.6 ×8 | 10/0.6 ×17 | 10/0.6 ×58 | 2.34 pF | 53.3 pF |
| PFBH | PFB | VDDH | 10/0.6 ×3 | 10/0.6 ×8 | 10/0.6 ×17 | 10/0.6 ×58 | 2.34 pF | 53.3 pF |
| PHOLDH | PHOLD | VDDH | 10/0.6 ×3 | 10/0.6 ×8 | 10/0.6 ×17 | 10/0.6 ×58 | 2.34 pF | 53.3 pF |
| PHBL | PHB2 | VDDH | 10/0.6 ×3 | 10/0.6 ×8 | 10/0.6 ×17 | 10/0.6 ×58 | 2.34 pF | 53.3 pF |
| PSPLL | PSPL2 | VDDH | 10/0.6 ×3 | 10/0.6 ×8 | 10/0.6 ×17 | 10/0.6 ×58 | 2.34 pF | 53.3 pF |
| PFBL | PFB2 | VDDH | 10/0.6 ×3 | 10/0.6 ×8 | 10/0.6 ×17 | 10/0.6 ×58 | 2.34 pF | 53.3 pF |
| PHOLDL | PHOLD2 | VDDH | 10/0.6 ×3 | 10/0.6 ×8 | 10/0.6 ×17 | 10/0.6 ×58 | 2.34 pF | 53.3 pF |
| XSP | XSP | VDDH | 10/0.6 ×4 | 10/0.6 ×14 | 10/0.6 ×31 | 10/0.6 ×108 | 4.34 pF | 99.9 pF |
| XLP | XLP | VDDH | 10/0.6 ×4 | 10/0.6 ×14 | 10/0.6 ×31 | 10/0.6 ×108 | 4.34 pF | 99.9 pF |
| XLH | XLH | VDDH | 10/0.6 ×4 | 10/0.6 ×14 | 10/0.6 ×31 | 10/0.6 ×108 | 4.34 pF | 99.9 pF |
| XSH0 | XSH0 | VDDH | 10/0.6 ×4 | 10/0.6 ×14 | 10/0.6 ×31 | 10/0.6 ×108 | 4.34 pF | 99.9 pF |
| XSH2 | XSH2 | VDDH | 10/0.6 ×4 | 10/0.6 ×14 | 10/0.6 ×31 | 10/0.6 ×108 | 4.34 pF | 99.9 pF |
| XLH2 | XLH2 | VDDH | 10/0.6 ×4 | 10/0.6 ×14 | 10/0.6 ×31 | 10/0.6 ×108 | 4.34 pF | 99.9 pF |
| AZ | AZ | VDDA | 1.25/0.15 ×1 | 10/0.15 ×2 | 10/0.15 ×5 | 10/0.15 ×16 | 290 fF | 37.2 pF |

## 9. Supplies, References and Control Signals

DC references at the two exported operating points (VBN is higher in DG because the column current is 1.7 times larger):

| Node | DG HCG ISO 400 | ES HCG ISO 1000 |
|---|---|---|
| PD | 1.000 V | 1.000 V |
| SEL2 gate (MSEL2) | 0.000 V | 0.000 V |
| VCOLB | 1.200 V | 1.200 V |
| VBN | 1.227 V | 1.073 V |
| VBT | 1.025 V | 1.025 V |
| VBSHP | 1.448 V | 1.448 V |
| VTB | 0.914 V | 0.914 V |

Switch and clock signals are piecewise-linear sources: the DAC segment controls (`S`, `SB`), the DAC reference switches (`SWH`, `SWL`, `DLH`, `DLL`) and the logic inputs of the 17 gate drivers.

The following parts of the netlist remain ideal: the timing generator (driver and DAC-switch inputs), VTB, the LDO inputs VIN, and the counter and latch.
