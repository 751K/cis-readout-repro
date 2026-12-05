# Sony A1 (IMX610) Readout Chain Reproduction

English | [中文](README.zh-CN.md)

This directory presents a transistor-level reproduction of the readout chain of the 50.1-Mpixel back-illuminated stacked CMOS image sensor used in the Sony A1. The original design is described in [1], [2].

The reproduction covers:
- The pixel (two-pixel shared FD with dual conversion gain) and the column line, which is split at the array center by Cu-Cu bonding
- The kT/C-cancelling flip-around sample-and-hold
- R_CDS-based voltage-to-current conversion (analog CDS) with two-step automatic gain control (AGC)
- The second-order continuous-time ΔΣ modulator

All results are obtained with a single circuit and a single set of parameters.

## References

[1] Y. Okada et al., "A High-Speed Back-Illuminated Stacked CMOS Image Sensor with Column-Parallel kT/C-Cancelling S&H and Delta-Sigma ADC," *ISSCC Dig. Tech. Papers*, 2021. DOI: [10.1109/ISSCC42613.2021.9366024](https://doi.org/10.1109/ISSCC42613.2021.9366024)

[2] Y. Okada et al., "A 50.1-Mpixel 14-Bit 250-frames/s Back-Illuminated Stacked CMOS Image Sensor With Column-Parallel kT/C-Cancelling S&H and ΔΣ ADC," *IEEE J. Solid-State Circuits*, vol. 56, no. 11, pp. 3228–3235, 2021. DOI: [10.1109/JSSC.2021.3111154](https://doi.org/10.1109/JSSC.2021.3111154)

## Performance Comparison

| Metric | [1] | This work |
|---|---|---|
| Read noise (HCG, AGC +18 dB) | 1.18 e⁻ rms | 1.14 e⁻ rms |
| Nonlinearity, HCG (0.9 FS / FS) | −0.42% | −0.01% / −0.29% |
| Nonlinearity, LCG (0.9 FS / FS) | −0.42% | −0.15% / −0.32% |
| AGC switching-point error (HCG / LCG) | — | −0.025% / −0.026% |
| Full-well capacity (LCG) | 60,000 e⁻ | 60,000 e⁻ (INL 0.14%) |
| Power consumption | 2.76 W | 2.74 W |

## Circuit Architecture

![Transistor-level schematic](figures/schematic.svg)

The readout chain consists of the pixel and column line, two sample-and-hold circuits, a voltage-to-current converter and a second-order continuous-time ΔΣ modulator, totaling 94 transistors. The schematic is generated directly from the simulation netlist. Device sizes and connections, passive components and supply voltages are listed in [sizes.md](sizes.md) (in Chinese).

In the architecture of [2], each horizontal period of 8.1 µs is divided into a readout phase and a conversion phase. The readout phase performs, in sequence, pixel reset, sampling and kT/C cancellation of the reset level (ΦR), charge transfer, sampling and kT/C cancellation of the signal level (ΦS), and the AGC decision. In the conversion phase, eight sample-and-hold pairs share one ΔΣ ADC, which performs four conversions per horizontal period.

### Pixel and Column Line

![Pixel and column line](figures/blocks/pixel.svg)

Two pixels share one floating diffusion (FD). Transfer gates T1 and T2 move the photodiode charge to the FD; source followers T5 and T6 are connected in parallel and drive two column lines through row-select transistors T7 and T8. T3 is the dual-conversion-gain (DCG) switch: for HCG readout T3 is off and the conversion gain is set by the FD capacitance alone; for LCG readout T3 is on and the DC-node capacitance C_DCG is added to the FD, reducing the conversion gain. T4 resets the FD through the DC node.

The column line is split at the array center by Cu-Cu bonding, which halves its length and reduces its load capacitance and RC time constant. Only the half line from the pixel to bond pad AB is drawn, modeled by six RC segments whose capacitance includes the drain junctions of the remaining row-select transistors. MBA is the column bias current source.

### kT/C-Cancelling Flip-Around Sample-and-Hold

![Sample-and-hold](figures/blocks/sample_hold.svg)

The reset level and the signal level are each sampled by an identical sample-and-hold circuit; the reset (ΦR) side is shown. Each circuit consists of a sampling capacitor C_S, a five-transistor PMOS-input amplifier, switches SW1–SW3 and a feedback capacitor network C_FB1–C_FB3.

The operation proceeds in four steps:
1. SW1 and SW2 are closed; the amplifier is auto-zeroed in unity-gain configuration and C_S tracks the column voltage.
2. SW2 opens to complete sampling, freezing the kT/C noise charge on C_S.
3. SW3 closes, and the amplifier, through the capacitor network, forms a negative-feedback loop that returns the input node to the auto-zero level, cancelling the frozen kT/C charge. The feedback factor is approximately C_FB/(3C_S).
4. SW1 and SW3 open simultaneously, and the sampled value is held on C_S.

In the hold phase, switch F flips the bottom plate of C_S to the V–I node X_R, and switch G connects the amplifier output to the gate of the V–I PMOS. The amplifier thus closes a loop that forces X_R to the sampled voltage.

### Voltage-to-Current Conversion (Analog CDS) and First Integrator

![V–I conversion and first integrator](figures/blocks/vi_integrator1.svg)

The two sample-and-hold circuits clamp nodes X_R and X_S to the reset and signal levels. Resistor R_CDS between them therefore carries (V_ΦR − V_ΦS)/R_CDS, performing correlated double sampling (CDS) in the analog domain. Current source DMFW supplies I_fullwell; the reset-side PMOS DTR sinks the remainder, and the signal-side PMOS DTS delivers the signal current to the modulator. DMPED provides a dark bias current that keeps DTS conducting in the dark. AGC is implemented by switching R_CDS: when the signal is below 1/8 of full scale, R_CDS is reduced to 1/8, raising the gain by 18 dB.

The signal current is integrated directly on capacitor C1 (node X1) without an amplifier, forming the first integrator of the modulator. DMDAC is a 1-bit current DAC; DSW1 and DSW0, controlled by the retimed decisions DRQ and DRQB, steer the full-scale current I_FS between X1 and a dump node. DMOFF and DMOFC form an offset-trim branch, and DRS1 resets the integrator before each conversion. Node X1 obeys

C1 · dV_X1/dt = I_FS · (1 − b) − (V_ΦS − V_ΦR)/R_CDS

where b is the comparator output.

### Second Integrator

![Second integrator](figures/blocks/integrator2.svg)

The second stage is a gm-C integrator. A five-transistor PMOS-input transconductor converts the difference between X1 and reference VREF1 into a current that is integrated on capacitor C2 (node X2). A second current DAC, formed by DMD2, DS2A, DS2B and DMD2N, is likewise controlled by DRQ and DRQB. DRS2 resets the integrator before each conversion.

### Comparator and SR Latch

![Comparator](figures/blocks/comparator.svg)

![SR latch](figures/blocks/sr_latch.svg)

The quantizer is 1-bit. The comparator is a PMOS-input StrongARM dynamic latch: it compares X2 with VREF2 when CLKB is low, and its internal nodes are reset to ground when CLKB is high. A NOR SR latch holds the comparator output until the next comparison.

### Retiming Latch

![Retiming latch](figures/blocks/retiming.svg)

The retiming latch is added in this work. The SR-latch output passes through inverters, a clocked transmission-gate latch and two buffer stages, and is retimed on the clock edge to produce DRQ and DRQB, which drive both DAC switches. Retiming aligns the DAC switching instants with the clock, independent of the comparator decision time. The modulator clock is 288 MHz, and each conversion spans 446 clock cycles (1.55 µs). The output bitstream is decimated digitally to obtain the conversion result; the decimation filter is modeled behaviorally.

## Read Noise

![Read noise](figures/noise.png)

(a) Read-noise breakdown by block. (b) Read noise versus the output load of the S/H amplifier.

## Linearity

![Linearity](figures/nonlinearity.png)

Nonlinearity after stitching the two AGC gains: (a) HCG, (b) LCG. Nonlinearity is defined as the deviation of the output from the straight line through the origin and the 50% full-scale point, following Fig. 12 of [2].

## SNDR

![SNDR](figures/sndr.png)

(a) Integral nonlinearity. (b) SNR, THD and SNDR of the HCG, +18 dB setting. (c) SNR, THD and SNDR of LCG with two-step AGC stitching.

## Design Parameters

References [1], [2] specify the circuit topology and the overall performance but not the device parameters below; these values were chosen in this work.

| Block | Parameter | Value |
|---|---|---|
| Sample-and-hold | Sampling capacitor C_S | 2 pF |
| | Feedback capacitors C_FB1–C_FB3 | 100 fF |
| | Amplifier | Five-transistor PMOS-input OTA; input pair 32/2 µm, load 1/8 µm |
| | Amplifier output load | 50 fF |
| | Amplifier tail current | 1.25 µA (sampling, kT/C cancellation); 4 µA (conversion) |
| | Supply domain | 3.15 V, thick-oxide devices |
| | Hold-level shift | 0.8 V |
| V–I and AGC | Full-scale current I_FS | 1.9 µA |
| | I_fullwell | 1.25 I_FS |
| | Dark bias current | 0.25 I_FS |
| | 0 dB full scale | 1.4 V |
| | +18 dB setting | R_CDS reduced to 1/8 of the 0 dB value |
| | AGC threshold | 1/8 of the sensor full scale (0.3 V); ideal decision circuit |
| | V–I PMOS | 24/2 µm, n-well tied to 3.15 V |
| ΔΣ modulator | Sampling clock | 288 MHz (72 MHz input clock × 4) |
| | Output | Retimed by a latch |
| Timing | Conversion | Immediately after the readout phase (in [2], one of four slots in the next row period) |
| | Settling before conversion | 0.45 µs (flip-around settling and integrator reset) |
| Pixel | Additional FD parasitic capacitance | 0.05 fF |
| | Transfer-gate capacitance on FD | 0.25 fF each |
| | DC node capacitance | 4.9 fF |
| | Pixel supply / gate high level | 3.15 V / 4.5 V |
| | Column bias current | 2 µA |
| Power estimate | S/H amplifiers | 16 per ADC, enabled only during sampling, kT/C cancellation and the channel's own conversion slot |

## Limitations

- The pixel devices are 65 nm 3.3 V transistors (7.3 nm gate oxide), which differ from the thick-oxide devices of the original 90 nm CIS process.
- The FD junction capacitance is modeled as linear.
- PVT variation, device mismatch and fixed-pattern noise are not included.
- Two-gain calibration is assumed ideal.
- The pixel structure and dimensions are taken from the TechInsights teardown of the IMX610; [1] shows only a standard 4T pixel.
