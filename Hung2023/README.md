# Sony Gain-Adaptive Single-Slope Column ADC (Hung, VLSI 2023) Reproduction

English | [中文](README.zh-CN.md)

## Overview

This directory contains a transistor-level model of one column of the 7.3-megapixel stacked image sensor in Hung et al. [1]. The column ADC detects bright signals and attenuates them by half before conversion, so a 13-bit counter plus a one-bit Flag gives a 14-bit result in 11 µs. The model covers the 2-shared dual-conversion-gain pixel, the split column line, the noise-cancelling sample-and-hold (S&H), the input capacitors C_S and C_L with their selectors, the comparator, the ramp, the counter and the digital gain correction. The ramp generator, counter and digital logic are behavioral.

The circuit topology follows Figs. 1–3 of [1]. The pixel layer uses TSMC 65 nm 3.3 V device models, and the logic layer uses TSMC 40 nm LP device models; the paper's chip uses a 90 nm pixel layer and a 40 nm logic layer. The paper shows the comparator only as a symbol, so the model uses the common Sony column comparator of [2], and the S&H amplifier is the one from the [A1 reproduction](../A1/).

No parameter is fitted to the measured read noise or nonlinearity. With the published circuit and these assumptions, the model reproduces the read noise within −9% to +5%, the DCG dynamic range (92.0 dB against 91 dB) and the conversion times. The SCG nonlinearity is about five times the measured value in HCG; the excess comes from the pixel source follower and depends on pixel voltages that the paper does not give (see [Nonlinearity](#nonlinearity)).

Device sizes and connections are listed in [sizes.md](sizes.md); editable schematics are in [canvas/](canvas/).

## References

[1] L. Hung et al., "An 0.08 e⁻·pJ/step 14-bit gain-adaptive single-slope column ADC with enhanced HDR function for high-quality imagers," *Symposium on VLSI Technology and Circuits*, 2023, paper C22-3. DOI: [10.23919/VLSITechnologyandCir57934.2023.10185372](https://doi.org/10.23919/VLSITechnologyandCir57934.2023.10185372)

[2] Y. Nitta et al., "High-Speed Digital Double Sampling with Analog CDS on Column Parallel ADC Architecture for Low-Noise Active Pixel Sensor," *ISSCC Dig. Tech. Papers*, 2006.

[3] Y. Okada et al., "A 50.1-Mpixel 14-Bit 250-frames/s Back-Illuminated Stacked CMOS Image Sensor With Column-Parallel kT/C-Cancelling S&H and ΔΣ ADC," *IEEE J. Solid-State Circuits*, vol. 56, no. 11, pp. 3228–3235, 2021. DOI: [10.1109/JSSC.2021.3111154](https://doi.org/10.1109/JSSC.2021.3111154)

## Circuit

<img src="figures/schematic.svg" alt="Top level of the Hung 2023 column ADC model" width="100%">

*Figure 1. Top level of one column. The pixel, S&H, input network and comparator are transistor-level (Figures 2–5); the ramp DAC, counter with Flag latch, and digital CDS with gain correction are ideal behavioral blocks.*

- **Pixel.** Two photodiodes share one floating diffusion (FD) through MTG and MTG2 [1, Fig. 1]. In high conversion gain (HCG), MFDG is off during readout; in low conversion gain (LCG), it stays on and adds the DC node. The source follower MSF drives the column line through MSEL.
- **Column line.** The line is split at mid-array, and each half has its own Cu–Cu bond and ADC. The model uses one 10 mm half as a six-segment RC ladder with the load MBA at the bond.

<img src="figures/blocks/pixel.svg" alt="Pixel and column line" width="100%">

*Figure 2. Pixel and half column line. COL is the Cu–Cu bond, where the ADC input sits.*

- **S&H** [1, Fig. 2c]. It samples the column during the reset read and holds the reset level. Its feedback network (HCF1–HCF3, switched by Φspl and Φfb) cancels the amplifier's own sampled noise, as in [3].

<img src="figures/blocks/sh.svg" alt="Noise-cancelling sample-and-hold" width="90%">

*Figure 3. Noise-cancelling S&H. SSPL, SHOLD and SFB connect HG, HA and HN to the output line HO along the bottom; HCF1–HCF3 form the noise-cancelling divider. Parasitic capacitors of a few fF, listed in sizes.md, are not drawn.*

- **Input network** [1, Fig. 2b]. C_S and C_L both connect to the column for the reset conversion. After charge transfer the ramp jumps to a threshold, and the comparator decides whether the signal is dim or bright. For a bright signal C_L switches to the S&H output, which holds the reset level, so the comparator sees C_S/(C_S + C_L) = 1/2 of the signal. The ramp couples through C_RAMP = C_S + C_L.

<img src="figures/blocks/inp.svg" alt="Input capacitors, selectors and ramp coupling" width="70%">

*Figure 4. Input capacitors and selectors.*

- **Comparator** (completed). An NMOS pair with a PMOS mirror and a PMOS common-source second stage, auto-zeroed through MAZ1 and MAZ2 [2]. C_O1 limits the first-stage bandwidth.

<img src="figures/blocks/cmp.svg" alt="Two-stage comparator" width="85%">

*Figure 5. Comparator. Each auto-zero switch connects an input transistor's gate to its drain; C_REF holds the reference side.*

- **Digital correction** [1, Fig. 4]. The counter runs at an effective 1 GHz (the paper's lower 5 bits are shared) over 512 codes for the reset ramp and 8192 codes for the signal ramp. The output is signal minus reset; codes with Flag = 1 are multiplied by the capacitor ratio (C_S + C_L)/C_S. The paper obtains this factor by calibration at the start of each frame. The model measures it the same way, by converting one input in both modes, and subtracts each mode's own dark level first.

### Operation

![One SCG conversion](figures/conversion.png)

*Figure 6. One SCG conversion in HCG for a dim (2000 e⁻) and a bright (9000 e⁻) signal. From the top: the column at the ADC input and the S&H output; the ramp; the comparator input CIN; the comparator output. In the bright case the threshold ramp (2.4–2.6 µs) flips the comparator, C_L moves to the S&H output, and CIN steps back by half of the signal before counting.*

| Phase (SCG) | Time (µs) |
|---|---|
| Reset released, comparator auto-zero ends | 0.2, 0.75 |
| Reset conversion (512 codes) | 1.30–1.81 |
| S&H noise cancelling, hold | 1.0–1.83 |
| Charge transfer | 1.85–2.10 |
| Threshold decision (Flag) | 2.4–2.6 |
| C_L to S&H output (Flag = 1) | 2.65 |
| Signal conversion (8192 codes) | 3.15–11.34 |
| Total | 11.4 (paper 11) |

In DCG mode the order is LCG reset, HCG reset, HCG signal and LCG signal [1, Fig. 3b], 22.05 µs in total (paper 23 µs). The LCG reset level is taken from the S&H, which samples it before the HCG readout.

Each ramp is preceded by a 200 ns overdrive 0.1 V below its start, then starts rising 300 ns before counting begins. Counting therefore starts after the comparator has tracked the ramp for 300 ns. If the ramp waits at its start level instead and starts together with the counter, the comparator's start-up transient (decay constant about 100 ns) shifts codes below about 400 by up to 15 codes, which shows up as a bend at the dark end of the transfer curve.

## Parameter sources

| Class | Parameters |
|---|---|
| Published [1] | Topology (Figs. 1–3); supplies 3.15 / 2.2 / 1.8 / 1.1 V; conversion gains 86 / 17 µV/e⁻; saturation 11,860 / 60,000 e⁻; 13-bit counter + Flag = 14 bit, hence C_S = C_L; operation order in SCG and DCG; gain factor (C_S + C_L)/C_S from per-frame calibration; array 1584 × 4806 at 4.16 µm (column line length) |
| Calibrated to published data | CFDP 0.960 fF and CDC 6.477 fF (conversion gains) |
| Assumed | Device models and all sizes; comparator topology [2]; S&H amplifier and network [3]; all capacitors (C_RAMP 200 fF, C_S = C_L = 100 fF, C_O1 200 fF); pixel rails VDD 2.8 V, VRST 2.3 V and gate high 3.3 V (as in the A1 reproduction); column current 4 µA and load 4/4 µm; column line 640 Ω/mm and 120 fF/mm (A1 teardown estimate); phase timing; ramp overdrive and lead; shared FD and DC diffusions; 27 °C; pixel-layer 1/f scaled as in the A1 reproduction |

Two of the assumed values were chosen for an engineering reason, not by fitting the measurements: C_O1 sits at the read-noise minimum for the given timing (100, 150, 200 and 250 fF give 2.01, 1.78, 1.65 and 1.69 e⁻ in HCG before the ramp lead was added), and the 4/4 µm load keeps the load transistor in saturation at full well (with a 1/4 µm load it enters the triode region, and the HCG end-point nonlinearity was twice as large).

Still ideal: the ramp (noiseless and exactly linear), all bias voltages and supplies, the clock, counter and digital logic, the charge transfer (current injection at FD), and the row drivers. Dark current is not modeled.

## Results

### Conversion gain and saturation

| Quantity | Measured [1] | Model |
|---|---|---|
| Conversion gain HCG / LCG (µV/e⁻) | 86 / 17 | 86.0 / 17.0 (calibrated) |
| Saturation HCG / LCG (e⁻) | 11,860 / 60,000 | 14-bit full scale at 11,860 / about 60,000 |
| FD swing at saturation | 1.02 V in both gains | 1.00 V (HCG), 1.01 V (LCG) |
| Bright-signal gain factor | (C_S + C_L)/C_S | 2.000 / 2.000 (SCG), 2.005 (DCG LCG) |
| HCG / LCG code ratio (DCG) | 86 / 17 = 5.06 | 5.08 |

### Read noise

| Mode | Measured [1] | Model | Ratio |
|---|---:|---:|---:|
| SCG, HCG | 1.7 e⁻ (146 µV at FD) | 1.55 e⁻ (133 µV) | 0.91 |
| SCG, LCG | 7.5 e⁻ (128 µV) | 7.85 e⁻ (134 µV) | 1.05 |
| DCG, HCG | 1.6 e⁻ | 1.50 e⁻ | 0.94 |
| DCG dynamic range, 20·log(60000 / RN_HCG) | 91 dB | 92.0 dB | |

![Read noise](figures/noise.png)

*Figure 7. Read noise after CDS, including thermal and 1/f noise of every device. The comparator is the largest contributor in all modes.*

![Noise budget](figures/noise_budget.png)

*Figure 8. Largest device contributions in SCG.*

Referred to FD, the model gives nearly the same noise in both gains (133 and 134 µV), because the comparator dominates and its input-referred noise does not depend on the pixel gain. The measurement has LCG 12% lower than HCG in µV; the model has no source for this difference. In DCG the LCG conversion reads 16.5 e⁻ (not given in [1]): pixel 11.9 e⁻ (mostly MFDG), S&H and switches 8.7 e⁻, comparator 7.4 e⁻.

### Nonlinearity

Fig. 6 of [1] is a vector graphic, so its data points can be read exactly from the PDF. The digital output in SCG deviates from a straight line by at most 0.09% up to 16,370 codes; the plotted nonlinearity curve, whose definition is not stated, stays between 0 and +0.25%. The figure does not say which conversion gain it shows.

| | Measured [1, Fig. 6a] | Model HCG | Model LCG |
|---|---|---|---|
| Best-fit residual, full range | ≤ 0.09% (digital output) | −0.93 … +0.47% | −0.36 … +0.21% |
| End-point | | +1.29% | +0.56% |
| DCG best-fit residual | (Fig. 6b, about 0 … +0.1%) | −0.42 … +0.24% | |

![Nonlinearity](figures/nonlinearity.png)

*Figure 9. Deviation from a best-fit line after digital gain correction. Left: SCG, with the digitized Fig. 6a output. Right: DCG; HCG data are used below the switching point. The LCG saturation point coincides with the 14-bit full scale and is left out of the fit.*

**Where it comes from.** Splitting the chain at the settled node voltages shows that the comparator and S&H paths are linear: in bright mode the code per millivolt at the ADC input is 9.4165 at every point, within 0.02 codes. The bow is in the pixel. From dark to full well in HCG the FD conversion gain falls from 86.1 to 81.5 µV/e⁻ and the source-follower gain from 0.828 to 0.787:

- **Source follower.** Its gain is about 1/n with n = 1 + γ/(2√(2φ + V_SB)). As the source falls from 1.07 V to 0.27 V, n grows; γ ≈ 0.55–0.6 reproduces the simulated gain. Widening the load to 8 µm, which lowers its saturation voltage, changes the result by less than 0.1%.
- **FD.** The remaining junction capacitance of the shared FD diffusion grows as FD falls (about 1.5%), and the Miller part of the source follower's gate–source capacitance, Cgs(1 − A), grows as A falls (about 2%).

Within each half of the range the model's bow is small: +0.13% (HCG) and +0.14% (LCG) below the stitching point, the same order as the measurement. The difference is that the gain of the bright half is lower (−5.2% in HCG, −2.4% in LCG), while [1] calibrates the gain factor as a capacitor ratio, which does not absorb a pixel-gain change.

**Pixel operating point.** Both pixel effects depend on how high FD and the source follower sit, which is set by the assumed pixel rails. Shifting all three rails together, with the reset margin (gate high − VRST) fixed at 1.0 V:

| Gate high / VRST / VDD (V) | FD reset (HCG) | HCG best fit | LCG best fit | Read noise HCG / LCG |
|---|---|---|---|---|
| 3.15 / 2.15 / 3.15 | 1.94 V | −2.51 … +0.91% | −0.58 … +0.29% | 1.55 / 7.84 e⁻ |
| 3.3 / 2.3 / 2.8 (model) | 2.09 V | −0.93 … +0.47% | −0.36 … +0.21% | 1.55 / 7.85 e⁻ |
| 3.6 / 2.6 / 3.15 | 2.38 V | −0.49 … +0.29% | −0.33 … +0.18% | 1.54 / 7.90 e⁻ |
| 4.0 / 3.0 / 3.15 | 2.76 V | −0.30 … +0.18% | −0.30 … +0.15% | 1.53 / 8.14 e⁻ |

![Operating point](figures/operating_point.png)

*Figure 10. Peak-to-peak best-fit nonlinearity against the FD reset level.*

At 4.0 V the source-follower gain changes by only −1.9% across the swing, against −5% at the model's rails. Read noise is nearly unchanged. Staying within the paper's highest supply (gate high 3.15 V) makes it worse: at full well the column falls to 0.17 V and the load leaves saturation. Reaching the measured linearity needs either an FD reset near 2.8 V or higher, which needs row drivers boosted to about 4 V (above the 3.3 V device rating, and not listed in [1]), or a pixel transistor with a smaller body-effect coefficient than the substitute device. Neither is published, so the model keeps the A1 rails and reports the dependence.

## Limitations

- The SCG nonlinearity in HCG is about five times the measurement. It comes from the pixel source follower and FD, and it depends on unpublished pixel rails and on the 65 nm substitute devices.
- The model has the same read noise in µV for both gains, while the measured LCG noise is 12% lower; LCG reads 5% above the measurement.
- The pixel layer uses 65 nm device models in place of the paper's 90 nm process. The comparator topology and all device sizes are assumed.
- The model's gate high level (3.3 V) is above the highest supply in [1] (3.15 V); the use of the 2.2 V supply is not stated in [1] and is not modeled.
- The ramp, bias and supplies are noiseless; the charge transfer is an ideal current injection.
- Column FPN (< 15 µV in the dark) and power (1.38 W) are not compared.
