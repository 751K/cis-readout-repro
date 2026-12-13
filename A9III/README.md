# Sony A9 III Pixel-Parallel ADC Reproduction

English | [中文](README.zh-CN.md)

## Overview

This directory contains a transistor-level model of one pixel of the Sony A9 III global-shutter image sensor. Each pixel has its own single-slope ADC. The model covers the photodiode transfer gate, the dual-gain floating diffusion (FD), the two-stage subthreshold comparator split across the Cu–Cu bonded pixel and logic layers, the VPFB capacitor C2nd, the ramp, the 36 MHz counter, and digital correlated double sampling (CDS). The ramp generator and counter are behavioral. The pixel latches and the repeater are modeled at transistor level in a separate one-bit model; the noise simulations use an ideal latch.

The circuit topology follows the published comparator schematic [1], [3]. The pixel layer uses TSMC 65 nm thick-oxide device models, and the logic layer uses TSMC 40 nm LP device models. The paper's chip uses a 90 nm pixel layer and a 40 nm logic layer, and its noise simulations use transistor parameters fitted to those processes; those parameters are not published.

The comparator runs at nA currents, where the transistors are in weak inversion. There the foundry device models overestimate the white noise, giving 1.2–1.75 times the physical shot noise 2qI, so the model uses the weak-inversion noise formula instead; see [Subthreshold device noise](#subthreshold-device-noise).

With the published circuit and these models, the conversion gain and saturation match the measurements, and the end-point INL is close (LCG matches; HCG is 1.3 times the measured value). The read noise, however, is 1.11–1.34 times the measured value. One parameter closes this gap: a noiseless 40 MΩ equivalent output resistance between the two first-stage outputs. It is a *completed parameter*: its value is fitted to the measured read noise, and no device data support it. See [Completed parameter](#completed-parameter). With it, the four measured read-noise points are reproduced within −4% to +1%, including the dependence on ramp slope.

Device sizes and connections are listed in [sizes.md](sizes.md); editable schematics are in [canvas/](canvas/).

## References

[1] M. Sakakibara et al., "A 5.94-µm Pixel-Pitch 25.2-Mpixel 120-Frames/s Full-Frame Global Shutter CMOS Image Sensor With Pixel-Parallel 14-bit ADC," *IEEE J. Solid-State Circuits*, vol. 60, no. 11, pp. 3884–3894, 2025. DOI: [10.1109/JSSC.2025.3616033](https://doi.org/10.1109/JSSC.2025.3616033)

[2] T. Kainuma et al., "A 25.2Mpixel 120frames/s Full-Frame Global-Shutter CMOS Image Sensor with Pixel-Parallel ADC," *ISSCC Dig. Tech. Papers*, 2025, paper 6.5. DOI: [10.1109/ISSCC49661.2025.10904642](https://doi.org/10.1109/ISSCC49661.2025.10904642)

[3] M. Sakakibara et al., "Noise Analysis of Pixel-Parallel ADC," *International Image Sensor Workshop (IISW)*, 2025, paper P12.

[4] M. Sakakibara et al., "A 6.9-µm Pixel-Pitch Back-Illuminated Global Shutter CMOS Image Sensor With Pixel-Parallel 14-Bit Subthreshold ADC," *IEEE J. Solid-State Circuits*, vol. 53, no. 11, pp. 3017–3025, 2018. DOI: [10.1109/JSSC.2018.2863947](https://doi.org/10.1109/JSSC.2018.2863947)

[5] R. Sarpeshkar, T. Delbrück and C. A. Mead, "White noise in MOS transistors and resistors," *IEEE Circuits and Devices Magazine*, vol. 9, no. 6, pp. 23–29, 1993. DOI: [10.1109/101.261888](https://doi.org/10.1109/101.261888)

## Circuit

<img src="figures/schematic.svg" alt="Top level of the A9 III pixel-parallel ADC model" width="100%">

*Figure 1. Top level of one pixel's ADC. The pixel layer and the comparator are transistor-level (Figures 2 and 3); the ramp DAC, Gray-code counter, latches and digital CDS are ideal behavioral blocks in the noise simulations. The latches are modeled separately at transistor level (Figures 8–11).*

- **Pixel.** The transfer gate MTG moves the photodiode charge onto FD. In high conversion gain (HCG), MFDG is pulsed together with the reset switch MRST and is off during conversion. In low conversion gain (LCG), MFDG stays on and adds the DC node capacitance to FD. MRST connects DC to the comparator output VCR, so reset also auto-zeroes the comparator.
- **First stage.** The NMOS pair MA (gate FD) and MR (gate REF) with the tail MB at 25 nA sits in the pixel layer. The PMOS mirror MPL/MPR sits in the logic layer at VDDH = 2.9 V. VCL and VCR cross the Cu–Cu bonds.
- **Second stage.** MP2 (gate VCR) charges the floating node VPFB through the thick-oxide NMOS MN2, whose gate is at VDDL = 1.1 V and limits VPFB to the core-voltage domain. C2nd (+11.4 fF) loads VPFB. MINI resets VPFB before each conversion. MPI2 and MPF give positive feedback, and the NOR gate drives the counter latch.

<img src="figures/blocks/pixel.svg" alt="Pixel layer: photodiode, transfer gate, dual conversion gain and the comparator input pair" width="80%">

*Figure 2. Pixel layer.*

<img src="figures/blocks/comparator.svg" alt="Comparator, logic layer: PMOS mirror, RO, second stage, positive feedback and NOR output" width="100%">

*Figure 3. Comparator, logic layer. RO is the completed parameter described below.*

- **Conversion.** The counter runs at 36 MHz. Each pixel has a 13-bit reset latch and a 15-bit signal latch [1], so the reset ramp spans 2^13 codes and the signal ramp spans the reset range plus the 14-bit signal (2^13 + 2^14 codes). The output is the signal code minus the reset code, limited to 14 bits.

## Parameter sources

| Class | Parameters |
|---|---|
| Published [1]–[3] | Topology; Icm = 25 nA; VDDH 2.9 V, VDDL 1.1 V; C2nd +11.4 fF; 0 dB ramp slope 2161 V/s; 13-bit reset and 15-bit signal latches, 14-bit output; conversion gains 62.7 / 24.8 µV/e⁻ |
| Calibrated to published data | CFD 1.837 fF and CDC 2.716 fF (conversion gains); Cu–Cu parasitic 5.7 fF per node (effect of C1st in [1, Fig. 4]); RO 40 MΩ (read noise, see below) |
| Assumed | Device models and W/L (white noise of weak-inversion devices replaced as described below); tail bias voltage; 60 °C; auto-zero REF 1.9 V; ramp start 0.15 V above the post-reset FD level, at most 85% of the reset ramp ([Ramp start offset](#ramp-start-offset)); charge-transfer time constant 50 ns; MTG and MFDG share one FD diffusion, and MFDG and MRST share one DC diffusion (each shared terminal gets half of the default junction area and perimeter); NOR load 1 fF; pixel-layer 1/f scaled by 0.026 as calibrated in the [A1 reproduction](../A1/) |

Still ideal: the ramp (noiseless), the tail bias voltage, all supplies, the counter, latches and CDS, and the charge transfer (current injection at FD). Dark current and the FORCE signal are not modeled.

## Results

### Conversion gain, saturation and nonlinearity

| Quantity | Measured [1] | Model |
|---|---|---|
| Conversion gain HCG / LCG (µV/e⁻) | 62.7 / 24.8 | 62.69 / 24.84 (calibrated at small signal) |
| Saturation HCG / LCG (e⁻) | 15.8k / 40.0k | 15.9k / 40.2k (14-bit output) |
| Maximum end-point INL, HCG / LCG | +0.32% / +0.33% | +0.42% / +0.32% |

![Nonlinearity](figures/nonlinearity.png)

*Figure 4. End-point INL of the full chain. The bow has two sources. First, the junction capacitance on FD grows as the FD voltage falls, so large signals see a slightly larger capacitance. Second, during the ramp the common source of the input pair falls with REF and pulls the floating FD down through the gate–source capacitance of MA; most of this happens near the crossing, so the pull grows more slowly than the signal. In HCG they contribute +0.08% and +0.34%; in LCG +0.19% and +0.13%, because the larger FD capacitance there reduces the pull. The paper does not state its INL definition. With a best-fit line the model gives −0.28…+0.17% (HCG) and −0.20…+0.12% (LCG).*

### Read noise

| Operating point | Measured [1] | Model | Ratio | Model without RO | Ratio |
|---|---:|---:|---:|---:|---:|
| HCG 0 dB, 2161 V/s | 166.8 µV (2.66 e⁻) | 168.2 µV | 1.01 | 223.7 µV | 1.34 |
| HCG +6 dB, 1080 V/s | 138.6 µV | 140.1 µV | 1.01 | 176.3 µV | 1.27 |
| HCG +12 dB, 540 V/s | 121.6 µV | 122.8 µV | 1.01 | 135.4 µV | 1.11 |
| LCG 0 dB, 2161 V/s | 7.02 e⁻ (174.1 µV) | 166.7 µV (6.72 e⁻) | 0.96 | 224.7 µV | 1.29 |

![Read noise](figures/noise.png)

*Figure 5. Read noise referred to the ramp. The model includes thermal noise, 1/f noise and quantization noise after CDS.*

At HCG 0 dB the model's 168.2 µV consists of 162.6 µV thermal noise, 35.3 µV 1/f noise and 24.5 µV quantization noise. The largest thermal contributors are MA, MPR, MP2, MPL and MR. With higher analog gain the second stage and MINI take a larger share (Figure 6).

![Noise budget](figures/noise_budget.png)

*Figure 6. Share of the modeled read-noise variance by device group.*

From 0 dB to +12 dB the measured noise falls by a factor of 1.37, which corresponds to K^0.23, where K is the ramp slope. The model falls by the same factor. [1] states that the measured noise follows K^0.2 to K^0.25.

### Subthreshold device noise

In weak inversion the drain current is carried by diffusion, and its white noise is shot noise: S_id = 2qI·coth(V_DS/2U_T), which is 2qI in saturation. This is the EKV result with γ = 1/2 and has been confirmed by measurement [5]. The BSIM4 models used here give more than that at the comparator's operating points:

| Device | Current | Model S_id / 2qI |
|---|---:|---:|
| Pixel NMOS (MA, MR) | 12.5 nA | 1.52 |
| Pixel NMOS | 1 nA | 1.75 |
| Logic HV PMOS (MPL, MPR, MP2) | 12.5 nA | 1.21 |
| Logic HV PMOS | 1 nA | 1.32 |

The model therefore replaces the white noise of each weak-inversion device, evaluated at its operating point at the decision instant, with the EKV long-channel form S_id = 2qI·coth(V_DS/2U_T)·n_WI/n_eff. Here n_eff = I/(U_T·gm) at the operating point and n_WI is the same device's slope factor deeper in weak inversion (0.1–0.3 V lower gate drive), both taken from the device model's own I–V. The factor n_WI/n_eff accounts for devices near moderate inversion. Devices with n_eff/n_WI ≥ 1.5, and switches that are on, keep the model's noise. At HCG 0 dB the resulting scale factors are 0.59 for MA and MR, 0.71–0.73 for MPL, MPR and MP2, and 2.2 for the common-mode tail MB. Without this correction the model reads 1.15–1.21 times the measurement.

### Ramp start offset

The paper does not give how far above the reset level the ramp starts. In the model this offset matters only when it is small. The comparator's noise builds up over several window times W = nU_T/(A·K) after it enters its linear range; if the ramp starts too close to the reset level, the comparator decides before the noise has built up, and the result is too low. Above a certain offset the result no longer changes. At the 2018 prototype's 111 nA, 2266 V/s point with RO:

| Ramp start offset | Decision after ramp start | Read noise |
|---|---:|---:|
| 30 mV | 0.8 µs | 53 µV |
| 0.15 V | 54 µs | 210 µV |
| 0.30 V | 124 µs | 213 µV |
| Measured [4] | | 238 µV |

The model therefore uses an offset in the region where the result does not depend on it: 0.15 V, capped at 85% of the 2^13-code reset ramp (105 mV at +12 dB, where 70, 90 and 105 mV give 115.8, 117.3 and 118.2 µV thermal noise). An offset of this size is plausible for the chip: the reset ramp spans 0.49 V at 0 dB, and [1] notes that comparator fixed-pattern noise and reset kT/C noise spread the flip times across it. The saturation does not constrain the offset either: the 15-bit signal latch lets the signal ramp cover the whole reset range, and the measured saturation (15.8k e⁻ × 62.7 µV/e⁻ = 0.99 V) is the 14-bit output limit (2^14 × 60 µV = 0.98 V).

### Comparator alone ([1, Fig. 4])

The paper also simulates the comparator alone with no added capacitor, with C1st = +10 fF on VCR, and with C2nd = +10 fF on VPFB. These are simulations with fitted device models, not measurements.

![Fig. 4 comparison](figures/fig4_comparison.png)

*Figure 7. Comparator-only read noise, ramp start offset 0.15 V.*

- **C2nd.** The relative effect matches. C2nd/default is 0.67, 0.78 and 0.90 at 566, 2266 and 9064 V/s, against 0.68, 0.84 and 0.93 in the paper. Without RO the model gives 0.95–0.98, so C2nd has almost no effect; RO is what restores the second stage's share of the noise.
- **Absolute level and slope dependence.** These are not reproduced, and the paper's own measurement does not follow its simulation either. Without an added capacitor the paper's simulation is nearly flat from 566 to 2266 V/s, which [1] attributes to the noise becoming wide-sense stationary. The measured read noise, however, rises as K^0.2 to K^0.25, which [1] states is "a closer alignment with our prediction model calculation than with the simulation." The model is compared with the measurements above, not with this figure.

### Sony's 2018 prototype

The same comparator was also run at the six measured operating points of the 2018 prototype [4] (7.74, 50 and 111 nA; 9064 and 2266 V/s), with the same ramp start rule and noise correction. Here RO is scaled inversely with the bias current, 40 MΩ × 25 nA / Icm. This keeps the first-stage gain the same at every current, which is how a subthreshold output conductance behaves (gds ∝ Ids).

| | 7.74 nA, 9064 V/s | 7.74 nA, 2266 V/s | 50 nA, 9064 V/s | 50 nA, 2266 V/s | 111 nA, 9064 V/s | 111 nA, 2266 V/s |
|---|---:|---:|---:|---:|---:|---:|
| Measured (µV) | 526 | 379 | 349 | 277 | 309 | 238 |
| Model / measured, with RO | 0.82 | 0.77 | 0.72 | 0.74 | 0.71 | 0.88 |
| Model / measured, without RO | 0.74 | 0.81 | 0.80 | 0.67 | 0.74 | 0.60 |

The model is 12–29% below the prototype measurement with RO, and 19–40% below without it. Part of this is expected: the measurement includes noise from outside the comparator (ramp generator, bias, supplies), the prototype's logic layer is 65 nm while the model uses 40 nm devices, and [4] does not state the measurement temperature (the model uses 60 °C). Taken as an independent noise source, the missing part is 112–300 µV and is not constant across the six points, so it is not explained by a single added floor. The prototype is not reproduced as well as the A9 III.

### Latches and repeater

The pixel latches and the repeater that writes the Gray code into them are modeled separately, at transistor level, as a one-bit slice: one repeater stage with its write and read buffers, one local bit line (LBL), two pixels with a reset-latch bit and a signal-latch bit each, and the next repeater stage. This model checks that conversion results are written and read out correctly. It does not feed the noise results above, which use an ideal latch.

From [1]:

- **Latch** (Fig. 7): each pixel has 13+1 reset bits and 15+1 signal bits. Each bit is a switch T_X to the bit line and a loop of two inverters, one of which is enabled by L_X. The truth table maps VCO, WORD and EN_X to T_X and L_X: while VCO is high the latch follows the bit line, when the comparator flips it holds, and WORD connects it to the bit line for readout. The model implements this as T = EN·(VCO + WORD) and L = ¬(EN·VCO).
- **Repeater** (Figs. 7 and 11): one 15+1-bit TSPC flip-flop stage per cluster, 114 stages. The Gray code enters at the north end and moves one stage per ADCK cycle, while ADCK travels the other way. Each stage's output is a segment of the master bit line (MBL). Bidirectional buffers connect it to the left and right LBLs: WEN for writing, REN_L and REN_R for reading. During readout ADCK is held low, so the TSPC output is high-impedance and the buffers can drive the MBL.

Added in the model: all device sizes; a transmission gate for T; a clocked CMOS inverter for the L-controlled inverter; NOR gates for the control logic; a Yuan–Svensson TSPC flip-flop with an input inverter, so that Q = D; the bit-line capacitances in [sizes.md](sizes.md#latches-and-repeater-one-bit).

<img src="figures/blocks/latch_bit.svg" alt="Latch bit: transmission gate, inverter and clocked inverter" width="60%">

*Figure 8. One latch bit. T, TB, L and LB come from the latch control.*

<img src="figures/blocks/latch_control.svg" alt="Latch control logic: inverters and NOR gates" width="90%">

*Figure 9. Latch control for one channel (EN = EN_R or EN_S). Nets with the same name are connected.*

<img src="figures/blocks/repeater_bit.svg" alt="Repeater bit: TSPC flip-flop and bidirectional buffers" width="90%">

*Figure 10. One repeater bit: TSPC flip-flop and the write and read buffers to one LBL.*

![Latch and repeater waveforms](figures/latch_timing.png)

*Figure 11. Transient at 36 MHz and 60 °C. Left: the reset latch follows the bit line and holds when VCO falls. Right: the signal latch drives the bit line and MBL, and the next repeater stage takes the value on the following ADCK edge.*

Results:

- **Write.** With the comparator flip placed at 12 phases across the ADCK period, the latch always holds the bit-line value at the flip. A finer scan within ±1 ns of a bit-line edge shows one case, a flip 0.09 ns after the edge, that holds the previous value. The storage node returns to a full logic level within 0.4 ns, so there is no lasting metastability. Because only one Gray-code bit changes per cycle, this can shift a result by at most one code, which acts as a fixed delay of about 0.1–0.2 ns.
- **Read.** The LBL is not precharged, so the latch must drive 66 fF through T without flipping. This sets a ratio, as in an SRAM cell: T must be weaker than the latch's own feedback. For T lengths from the minimum 0.04 µm up to 0.6 µm, reading a 1 onto an LBL at 0 flips the latch; 0.7 µm is the first length that holds. The model uses 1.0 µm. Reading a 1 then lowers the storage node by at most 0.40 V (to 0.70 V), and reading a 0 raises it by at most 0.18 V. The LBL settles to 90% in 18 ns for a 1 and 8 ns for a 0. The unselected pixel's latches are not disturbed.
- **Shift.** REN must be off before the ADCK edge that moves the data on. If it is still on, the read buffer and the flip-flop output drive the MBL against each other (it settled at 0.43 V in a test). With REN off first, the MBL holds the value on its capacitance and the next stage takes it correctly.

### Fixed-pattern noise

[1] reports a dark fixed-pattern noise (FPN) of 0.27 LSB rms in HCG and 0.20 LSB rms in LCG at 0 dB (16.2 and 12.0 µV; 1 LSB = 60 µV). Digital CDS removes any per-pixel offset that is the same in the reset and signal conversions, so only effects that differ between the two conversions remain.

The model has one such effect. In the dark, the CDS result is not zero but about 77 µV (HCG) and 67 µV (LCG), the same in every pixel. It scales roughly with 1/C_FD, which points to a small charge (about 0.2 aC) coupled onto the floating FD when the comparator switches. Its pixel-to-pixel variation is a source of FPN. The table gives its sensitivity to each parameter and the resulting spread for assumed mismatch values:

| Parameter | Assumed spread | HCG (µV) | LCG (µV) |
|---|---|---:|---:|
| Tail MB threshold | 6 mV | 2.85 | 3.58 |
| Input pair MA / MR threshold | 15 mV each | 0.87 / 0.86 | 0.67 / 0.68 |
| Mirror MPL / MPR threshold | 5 mV each | 0.57 / 1.11 | 0.20 / 0.91 |
| RO | 15% | 1.45 | 1.36 |
| CFD (and CDC in LCG) | 1% | 0.46 | 0.18 / 0.26 |
| **Total (rms)** | | **3.7 µV = 0.06 LSB** | **4.1 µV = 0.07 LSB** |
| Measured [1] | | 16.2 µV | 12.0 µV |

The threshold spreads follow the usual area scaling (Pelgrom) with generic coefficients; they are assumptions, not foundry data. Other devices contribute less than 0.03 µV/mV.

The model accounts for about a quarter of the measured FPN. The measurement itself suggests what is missing. If the two gains shared a voltage-domain term v and a charge-domain term q (in electrons), then v² + (q·CG)² = FPN² for each gain, which gives v ≈ 11 µV and q ≈ 0.19 e⁻. A charge-domain part, such as transfer-gate charge injection or dark-current non-uniformity, is not in the model: the transfer is modeled as an ideal current injection, and dark current is not modeled. The voltage-domain part is about three times what the modeled mismatch gives. FPN is therefore reported but not used as a target.

### Power

[1] reports 1545 mW at 120 frames/s and 14 bits, measured at 75 °C. 70% of it, about 1080 mW, is the pixel-ADC block: pixel drivers, comparators, DAC and DAC buffer, latches, Gray-code generation and repeaters. An estimate from the modeled circuits:

| Part | Basis | Estimate |
|---|---|---:|
| Comparators | 25.2M × 25 nA × 2.9 V, on for the 1.04 ms of reset and signal conversion per frame | 228 mW |
| Repeaters and latches during conversion | 768 repeater chains (114 stages × 288 ADCs each); per ADCK cycle: clock line and flip-flop clock loads, TSPC internal nodes, and one Gray-code bit toggling on the MBL and two LBLs per stage; 32768 cycles per frame | 87 mW |
| Repeaters during readout | 30 bits per pixel, 16 bits per chain per cycle, 61.6k cycles per frame; random data on every MBL segment | 246 mW |
| Pixel drivers | RST, FDG and TG at 3.3 V, about 2 fF per pixel each, four pulses per frame | 0.3 mW |
| **Total** | | **≈ 560 mW** |

This is an order-of-magnitude check, not a validation. The wiring capacitance (0.2 fF/µm), the flip-flop loads and the readout clock are assumptions, and the DAC and its buffer, bias generation, the ADCK and Gray-code distribution to the 768 chains, and leakage at 75 °C are not included. The estimate covers about half of the reported 1080 mW. The comparators alone are about 21% of the 1080 mW, and that part rests only on published numbers: the 25 nA current, the 2.9 V supply and the conversion time.

## Completed parameter

**What RO does.** RO is a noiseless 40 MΩ resistor between VCL and VCR. It lowers the first-stage gain at the decision instant (dVCR/dREF) from about 17 to about 4.5. A lower first-stage gain lengthens the time over which the second stage integrates and lowers its noise bandwidth. The second stage's noise then has a larger share, so C2nd becomes effective. This single change lowers the read noise most at the steepest ramp, which flattens the slope dependence to the measured K^0.23, and brings HCG and LCG to nearly the same value in µV, as measured.

**Why it is a completed parameter.** The gain of about 4–5 is required by the data but has no device support in this model:

- The paper's analytical model (a single-stage Gm–C–R) is not how [1, Fig. 4] was produced; that figure comes from transient noise simulations with fitted device parameters.
- The subthreshold slope factor n of our devices (1.38 for MA, 1.51 for the mirror) against about 1.2–1.3 from [3, Fig. 2] explains at most 10% of the read noise.
- The circuit connections were compared device by device with [1, Fig. 7] and agree.
- Channel-length modulation in the available models is too weak to bring the gain this low: each transistor would need gm/gds ≈ 10, but the shortest 2.5 V devices in the 40 nm LP models give 36–37.
- A feedback capacitance Cfb between FD and VCR, which appears without a value in the equivalent circuit of [3], can lower the gain in HCG. In LCG the added DC capacitance dilutes it, and LCG stays well above the measurement. RO lowers the gain equally in both.

The most likely physical source is the output conductance of the 90 nm pixel-layer devices at nA currents, for which no data are published. In subthreshold, drain-induced barrier lowering gives gds = η·gm, so the first-stage gain is 1/(η_n + η_p) and does not depend on current. A gain of about 5 needs η_n + η_p ≈ 0.2; the device models used here give about 0.03. A transistor's output conductance does not add a noise source of its own, so RO is modeled as noiseless.

## Limitations

- RO is fitted, not derived. Its physical source is open.
- The weak-inversion noise correction replaces the device models' white noise with a textbook formula; the paper's own fitted device parameters are not published.
- The model reads 12–29% below the 2018 prototype measurements, and the gap is not a constant floor (see above).
- The ramp start offset is not published. The model uses the region where the result does not depend on it.
- The end-point INL in HCG is higher than measured (+0.42% against +0.32%); LCG matches (+0.32% against +0.33%). The paper does not define its INL, and the remaining HCG excess depends on the assumed MA size and junction geometry.
- The pixel layer uses 65 nm device models in place of the paper's 90 nm process.
- The ramp, bias and supplies are noiseless.
- The modeled mismatch accounts for about a quarter of the measured FPN; transfer-gate charge injection and dark current are not modeled.
- The power figure is an order-of-magnitude estimate; the DAC, bias, clock distribution and leakage are not included.
- The latch and repeater model is a one-bit slice with estimated bit-line capacitances. Its transmission-gate length is set by read stability, not taken from the chip.
