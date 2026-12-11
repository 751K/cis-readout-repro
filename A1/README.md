# Sony A1 (IMX610) Readout Chain Reproduction

English | [中文](README.zh-CN.md)

This is a transistor-level reproduction of one readout channel of the 50.1-megapixel stacked, back-illuminated CMOS image sensor used in the Sony A1. The channel runs from the shared floating diffusion and split column line through two kT/C-cancelling sample-and-hold circuits, analog correlated double sampling (CDS), and a second-order continuous-time ΔΣ modulator. The model also includes digital decimation and gain stitching. The circuit follows Okada et al. [1, 2], with pixel topology and dimensions informed by the IMX610 teardown.

The final circuit produces **1.14 e⁻ rms** input-referred read noise in HCG at +18 dB analog gain. At full scale, the stitched transfer curve deviates by **−0.29% in HCG** and **−0.32% in LCG** under the definition below. These figures use the same circuit parameters across gain settings. The amplifier-load sweep is labeled separately.

## References

[1] Y. Okada et al., "A High-Speed Back-Illuminated Stacked CMOS Image Sensor with Column-Parallel kT/C-Cancelling S&H and Delta-Sigma ADC," *ISSCC Dig. Tech. Papers*, 2021. DOI: [10.1109/ISSCC42613.2021.9366024](https://doi.org/10.1109/ISSCC42613.2021.9366024)

[2] Y. Okada et al., "A 50.1-Mpixel 14-Bit 250-frames/s Back-Illuminated Stacked CMOS Image Sensor With Column-Parallel kT/C-Cancelling S&H and ΔΣ ADC," *IEEE J. Solid-State Circuits*, vol. 56, no. 11, pp. 3228–3235, 2021. DOI: [10.1109/JSSC.2021.3111154](https://doi.org/10.1109/JSSC.2021.3111154)

## Performance Comparison

| Metric | Published silicon [1, 2] | Reproduction |
|---|---|---|
| Read noise (HCG, +18 dB analog gain) | 1.18 e⁻ rms | 1.14 e⁻ rms |
| Stitched nonlinearity at 90% / 100% FS | −0.42% published reference | HCG −0.01% / −0.29%, LCG −0.15% / −0.32% |
| AGC switching-point error (HCG / LCG) | No visible discontinuity reported | +0.046% / −0.078% FS |
| LCG full-well operating point | 60,000 e⁻ measured full well | Transfer curve evaluated through 60,000 e⁻ |
| Full-chip power | 2.76 W measured | 2.74 W estimated |

HCG and LCG are the pixel's high and low conversion-gain modes. Within either mode, AGC selects the analog gain by switching the CDS resistor. The paper's 1.18 e⁻ figure is reported at 0 dB overall gain, with +18 dB analog gain and −18 dB digital gain. Its −0.42% nonlinearity figure is a reference for the reconstructed output. The paper reports 250 frames/s for effective-pixel readout and 44 frames/s for full-resolution output under the quoted power condition.

## Circuit Architecture

<img src="figures/schematic.svg" alt="Transistor-level schematic" width="100%">

The readout chain consists of the pixel and column line, two sample-and-hold circuits, a voltage-to-current converter and a second-order continuous-time ΔΣ modulator, totaling 94 transistors. The overall and standalone schematics use the same simulation netlist. Port labels identify the connections between modules. Device sizes and connections, passive components and supply voltages are listed in [sizes.md](sizes.md) (in Chinese). Editable schematics are in [canvas/](canvas/).

In [2], readout and conversion are pipelined across an 8.1 µs horizontal period. The readout phase resets the pixel, samples the reset level (ΦR), transfers photocharge, and samples the signal level (ΦS). Each sample has its own kT/C cancellation window. The AGC decision follows signal sampling. Eight S/H pairs share one ΔΣ ADC, with four conversion slots per horizontal period. The single-channel simulation runs its conversion immediately after readout and allocates 0.45 µs to flip-around settling and integrator reset before modulation.

### Single-Channel Readout Timing

![A1 simulation timing with pixel reset, charge transfer, both sample-and-hold paths, AGC and ΔΣ conversion](figures/readout_timing.png)

The time axis starts when DCG turns off in HCG. Pixel reset releases 50 ns later. The reset and signal sampling switches open at 2.03 µs and 5.86 µs, respectively. Their cancellation loops close 20 ns later and run for 1.0 µs each. Charge transfer starts at 3.10 µs. At 7.47 µs, both sampling capacitors flip to the V–I stage. The following 0.45 µs is allocated to settling and integrator reset, and modulation starts at 7.92 µs for 446 cycles at 288 MHz (1.55 µs). The hatched AGC interval marks the reserved decision window. The single-channel model selects the gain branch behaviorally.

### Pixel and Column Line

<img src="figures/blocks/pixel.svg" alt="Pixel and column line" width="100%">

Two pixels share one floating diffusion (FD). Transfer gates T1 and T2 move the photodiode charge to the FD; source followers T5 and T6 are connected in parallel and drive two column lines through row-select transistors T7 and T8. T3 is the dual-conversion-gain (DCG) switch. During HCG readout it isolates the DC node so that the effective FD capacitance sets the gain. During LCG readout it connects the DC-node capacitance C_DCG to FD, increasing the capacitance and reducing conversion gain. T4 resets the FD through the DC node.

The column line is split at the array center by Cu-Cu bonding, which halves its length and reduces its load capacitance and RC time constant. Only the half line from the pixel to bond pad AB is drawn, modeled by six RC segments whose capacitance includes the drain junctions of the remaining row-select transistors. MBA is the column bias current source.

The front-end calibration uses approximately **85.8 µV/e⁻ in HCG** and **20.1 µV/e⁻ in LCG**. The modeled half-column has **7.72 kΩ** of series resistance and **1.68 pF** of total shunt capacitance, obtained by summing the six resistors and seven node capacitances in the simulation. These are layout-based model estimates. [Component values](sizes.md#9-电阻)

#### Pixel and Column-Line Simulation

![Pixel and column transient and charge conversion](figures/pixel_performance.png)

The transient retains the final split-column RC ladder and S/H loading. The left panel subtracts the matching dark trajectory from a 1,000 e⁻ transfer. At the signal sample, 2.76 µs after transfer starts, the FD and AB drops are **80.7 and 67.5 mV in HCG**, and **18.8 and 15.8 mV in LCG**. The right panel repeats the measurement at 300, 1,000 and 3,000 e⁻ for each mode.

### kT/C-Cancelling Flip-Around Sample-and-Hold

<img src="figures/blocks/sample_hold.svg" alt="Reset-side sample-and-hold" width="100%">

[Signal-side sample-and-hold schematic (ΦS)](figures/blocks/sample_hold_signal.svg)

The reset level and the signal level are each sampled by an identical sample-and-hold circuit; the reset (ΦR) side is shown. Each circuit consists of a sampling capacitor C_S, a five-transistor PMOS-input amplifier, switches SW1–SW3 and a feedback capacitor network C_FB1–C_FB3.

The operation proceeds in four steps.

1. SW1 and SW2 are closed; the amplifier is auto-zeroed in unity-gain configuration and C_S tracks the column voltage.
2. SW2 opens to complete sampling, freezing the kT/C noise charge on C_S.
3. SW3 closes, and the amplifier, through the capacitor network, forms a negative-feedback loop that returns the input node to the auto-zero level, cancelling the frozen kT/C charge. The feedback factor is approximately C_FB/(3C_S).
4. SW1 and SW3 open simultaneously, and the sampled value is held on C_S.

In the hold phase, switch F flips the bottom plate of C_S to the V–I node X_R, and switch G connects the amplifier output to the gate of the V–I PMOS. The amplifier thus closes a loop that forces X_R to the sampled voltage.

During the HCG +18 dB dark-readout simulation, the two S/H amplifiers contribute **0.74 e⁻ rms** of input-referred white noise during the combined reset and signal sampling and cancellation windows, and **0.46 e⁻ rms** during conversion. The window contributions are combined in variance. Each cancellation loop has **1.0 µs** to settle.

#### Standalone S/H Simulation

![Standalone sample-and-hold settling, static linearity, and estimated SNDR](figures/sample_hold_performance.png)

The standalone test keeps the final S/H circuits and their V–I load, with the first-integrator node clamped to 0.5 V. An ideal column source steps down from 1.8 V at the charge-transfer instant. The test sweeps step amplitudes from 0 to 175 mV, the nominal HCG +18 dB input span, and observes the differential held voltage `X_R − X_S` 0.45 µs after flip-around.

**(a)** Settling error relative to the value 1 µs after the observation instant. The vertical line marks the 0.45 µs observation instant, and the dotted line marks 0.1 mV. **(b)** Over 49 input steps, best-fit INL spans **−0.011% to +0.031% FS**. **(c)** A centered sine applied to the interpolated transfer curve gives **44.3 dB SNDR at 0 dBFS**. This estimate combines transfer-curve distortion with time-varying S/H amplifier and switch noise. The sampled differential noise is **0.37–0.38 mV rms** over the nine noise test points. The excitation models a sequence of independent input steps, so the estimate characterizes the held output before ΔΣ filtering.

![Sample-switch noise with and without cancellation](figures/sample_hold_cancellation.png)

Holding both SW3 switches open raises the contribution from the two SW2 sampling switches from **3.24 to 10.42 µV rms** at the differential held output. This comparison isolates the SW2 white-noise contribution. The amplifier remains the larger contributor to total S/H noise.

### Voltage-to-Current Conversion, Analog CDS and AGC

<img src="figures/blocks/analog_cds.svg" alt="Analog CDS and gain selection" width="100%">

The two sample-and-hold circuits clamp nodes X_R and X_S to the reset and signal levels. Resistor R_CDS between them therefore carries (V_ΦR − V_ΦS)/R_CDS, performing correlated double sampling (CDS) in the analog domain. Current source DMFW supplies I_fullwell; the reset-side PMOS DTR sinks the remainder, and the signal-side PMOS DTS delivers the signal current to the modulator. DMPED provides a dark bias current that keeps DTS conducting in the dark. AGC is implemented by switching R_CDS: when the signal is below 1/8 of full scale, R_CDS is reduced from approximately 737 kΩ to 92.1 kΩ, raising the analog gain by 18 dB. The digital output is scaled back to the 0 dB branch before the two ranges are joined.

#### Analog CDS and AGC Branch Simulation

![CDS transconductance and signal-side gate headroom in both analog gain branches](figures/analog_cds_performance.png)

The test applies a column-voltage step, holds the first integration node at 0.5 V, and reads the current through R_CDS after the 0.45 µs settling interval. After dark subtraction, a common 20–150 mV input fit gives **1.344 µA/V at 0 dB** and **10.695 µA/V at +18 dB**, a ratio of **7.96×**. In the 0 dB branch at the 1.4 V test endpoint, the DTS gate falls to **0.16 V** and the signal current is **1.76% below** the low-level fit. Each branch is forced separately. Behavioral gain selection and the 1/8-scale crossover are evaluated in the stitched readout. [Stitched linearity](#linearity)

#### AGC Crossover Detail

![Simulated branch outputs and stitching steps near the one-eighth-scale crossover](figures/agc_crossover.png)

Markers are simulated points with each branch forced separately. The solid segments indicate which branch supplies the stitched output. Each branch has its dark code removed, and the +18 dB branch is divided by the calibrated gain ratio. The vertical axis subtracts a common local reference line. The signed step is the 0 dB output minus the gain-corrected +18 dB output at the same input, divided by the full-scale output. The step is **+0.046% FS** at **1,750 e⁻ in HCG** and **−0.078% FS** at **7,500 e⁻ in LCG**.

### Second-Order Continuous-Time ΔΣ Modulator

<img src="figures/blocks/sdm_integrators.svg" alt="Both ΔΣ integrators connected by DX1, with shared DRQ and DRQB inputs to the feedback DACs" width="100%">

The modulator is one closed loop. The CDS signal current integrates directly on C1 at X1. A five-transistor PMOS-input transconductor converts the difference between X1 and VREF1 into current, which integrates on C2 at X2. The 1-bit PMOS-input StrongARM comparator compares X2 with VREF2 when CLKB is low and resets its internal nodes to ground when CLKB is high. A NOR SR latch holds the result, and the transmission-gate retiming latch added in this reproduction produces DRQ and DRQB on the clock edge.

The same retimed decision controls both feedback DACs. DMDAC and switches DSW1–DSW0 steer the full-scale current I_FS between X1 and a dump node. At the second stage, DS2A steers DMD2 current to X2 under DRQ control. The complementary DRQB signal controls DS2B, which steers the current to the DDMP2 dump node. Matching DRQ and DRQB labels denote shared nets across the two DACs. Retiming aligns both DACs to the clock and reduces the effect of input-dependent comparator delay. DMOFF and DMOFC provide offset trim, while DRS1 and DRS2 reset the two integrators before each conversion. Ignoring the bias and trim branches, the signal and feedback currents at X1 give

`C1 · dV_X1/dt = I_FS · (1 − b) − (V_ΦS − V_ΦR)/R_CDS`

where `b` is the retimed comparator decision. The 288 MHz loop runs for 446 cycles (1.55 µs) per conversion. Behavioral digital decimation filters the resulting bitstream to recover the conversion result.

C1 and C2 are 90 fF and 120 fF, respectively. In the HCG +18 dB dark-readout replay used for noise analysis, X1 ranges from 0.384 to 0.515 V and X2 from 0.639 to 0.717 V.

#### Standalone Modulator Simulation

![Modulator static transfer residual, estimated SNDR, and behavioral bitstream noise shaping](figures/sdm_performance.png)

The incremental modulator uses **446 clock cycles** per conversion at 288 MHz. Its nominal OSR is **446** when expressed using the Nyquist bandwidth of a uniformly sampled 1.55 µs conversion, about **323 kHz**. The cumulative decimation weights give a **428 kHz** equivalent white-noise bandwidth.

**(a)** A transistor-level test drives the first integration node with an ideal held current in place of the V–I stage. The sweep covers 33 levels from 0 to 72% of the nominal DAC full-scale current. **(b)** Applying a centered sine to that transfer curve and adding the modulator's dark-noise contribution gives about **49 dB SNDR at 0 dBFS**, with a peak of about **57 dB near −6.5 dBFS**. Here 0 dBFS spans the tested current range. The estimate uses the simulated DAC and modulator noise terms from the final circuit's dark operating point.

**(c)** The pre-decimation PSD comes from a continuous-run behavioral loop with the same second-order architecture and a half-clock feedback delay. The test removes the 149 kHz stimulus tone from the PSD and uses a small quantizer dither. Between 0.5 and 6 MHz the noise floor rises at about **40 dB per decade**. This plot characterizes quantization noise shaping. The incremental converter resets each 446-cycle record, and the transistor noise terms used in panel (b) come from a separate analysis.

#### SDM Conversion-Length Sweep

![Dark input-referred noise and estimated SNDR at four conversion lengths](figures/sdm_conversion_sweep.png)

At **288 MHz**, the sweep compares **112, 224, 336 and 446 cycles**. Each run uses the same 33 held-current inputs and the same cumulative decimation rule. Time-varying noise is evaluated by replaying the respective dark bitstream and referring the result to the SDM input current. Using the common 0–72% I_FS test span, input-referred noise falls from **0.297 to 0.142 nA rms** from 112 to 446 cycles. Peak SNDR rises from **54.0 to 56.9 dB**. Full-amplitude SNDR stays near **49 dB** across all four lengths, where transfer distortion dominates. The estimates use the transfer curve and dark noise for each length.

#### StrongARM Comparator

<img src="figures/blocks/comparator.svg" alt="StrongARM comparator" width="100%">

![StrongARM regeneration and decision delay versus input overdrive](figures/strongarm_performance.png)

The comparator test retains the downstream SR latch and retiming stages with their modeled node capacitances. The input pair is driven around the 0.7 V reference at 288 MHz. For +1 and +20 mV input overdrive, the differential StrongARM output reaches 0.9 V **260 and 204 ps** after the evaluation edge, respectively. The effective regeneration time constants over the 20-to-200 mV output interval are **28 and 33 ps**. The overdrive sweep covers both polarities from 0.1 to 50 mV.

#### NOR SR Latch

<img src="figures/blocks/sr_latch.svg" alt="NOR SR latch" width="100%">

![SR latch retains its decision while the StrongARM outputs reset](figures/sr_latch_performance.png)

With alternating ±20 mV comparator inputs, the SR latch updates its output during evaluation and holds it through the shaded comparator reset interval.

#### Retiming Latch

<img src="figures/blocks/retiming.svg" alt="Retiming latch that drives both feedback DACs" width="100%">

![Unretimed and retimed DAC drive waveforms](figures/retiming_performance.png)

DQ changes as soon as the SR latch resolves. The retimed DAC drive changes after the falling clock edge instead. Across the two output polarities, DRQ reaches its 0.9 V crossing **153–180 ps** after that edge in this test. The test uses the modeled driver-node capacitances with the DAC switch devices removed.

#### Retiming Bypass Comparison

![Transfer residual and DAC edge-phase distribution with and without retiming](figures/retiming_comparison.png)

Both cases use **446 cycles**, identical device dimensions and biases, and the same input sweep and decimation. The bypass case feeds DQ and DQB directly from the SR latch to both DACs, with the retiming latch still present in the netlist. The histogram pools transitions of the primary DAC control from nine input levels (DQ with bypass and DRQ with retiming), measured from each rising clock edge. Retiming moves the median switching phase from **0.321 ns to 1.934 ns**. The 5th-to-95th-percentile spread changes from **116 ps to 26 ps**. Best-fit RMS INL over the same test span is **0.267% FS with bypass** and **0.104% FS with retiming**.

## Read Noise

![Read noise](figures/noise.png)

**(a)** The S/H amplifier contributes 0.88 e⁻ rms at the final operating point, followed by the pixel and column line at 0.53 e⁻ rms. The block contributions add in variance. The estimate uses time-varying noise analysis of the simulated readout sequence and includes thermal and 1/f noise. The pixel-layer 1/f variance uses a factor of 0.026 from the A1 noise calibration.

**(b)** At 1 µA amplifier tail current, raising the output load to 1 pF increases total read noise to about 1.55 e⁻ rms. The larger load slows the cancellation loop, leaving more sampled noise after the 1 µs cancellation window. The final 50 fF load and 1.25 µA tail bias yield 1.14 e⁻ rms. The bias is 4 µA during conversion.

### Input-Referred Noise by Circuit Block

The table gives simulated dark read noise in e⁻ rms. The LCG +18 dB and 0 dB columns characterize the two gain branches individually. The 0 dB column holds that branch selected at the dark operating point to allow direct comparison.

| Noise source | HCG +18 dB | LCG +18 dB | LCG 0 dB |
|---|---:|---:|---:|
| Pixel and column line | 0.53 | 1.51 | 1.84 |
| S/H amplifiers | 0.88 | 3.77 | 3.93 |
| S/H switches | 0.18 | 0.79 | 0.83 |
| CDS resistor | 0.33 | 1.41 | 3.89 |
| V–I transistors and bias sources | 0.20 | 0.82 | 6.41 |
| ΔΣ modulator and feedback DACs | 0.22 | 0.88 | 6.33 |
| **Total** | **1.14** | **4.53** | **10.76** |

At +18 dB, the S/H amplifiers dominate in both pixel conversion-gain modes. At LCG 0 dB, the V–I stage and modulator together contribute about 70% of the input-referred variance.

## Linearity

![Linearity](figures/nonlinearity.png)

**(a)** HCG over a 14,000 e⁻ input range. **(b)** LCG over a 60,000 e⁻ input range. The dotted vertical line marks the AGC crossover at one eighth of each range. The horizontal dashed line is the published −0.42% reference.

The stitching calculation subtracts each branch's dark code and estimates the gain ratio from common reference levels below or at the crossover. A fit through the origin gives ratios of 8.031 for HCG and 7.868 for LCG. The +18 dB branch is divided by its fitted ratio and used below the crossover. Above the crossover, the 0 dB branch supplies the output. The plotted error is relative to the line through the origin and the half-scale output, normalized to the full-scale output, following the comparison with Fig. 12 of [2].

## SNDR

![SNDR](figures/sndr.png)

**(a)** Integral nonlinearity (INL) relative to a best-fit straight line, evaluated on the individual HCG +18 dB and LCG 0 dB transfer curves. **(b)** HCG +18 dB spectral estimates. **(c)** LCG spectral estimates across the stitched AGC range.

SNR and SNDR are estimated by applying a coherent sine wave to the interpolated simulated transfer curves. The spectrum gives the distortion power, and the simulated read noise sets the noise power. The plots show −THD so that higher values correspond to lower harmonic distortion. In LCG the read noise follows the selected gain branch. The dashed shot-noise curve is an optical reference shown separately from the electrical SNR and SNDR estimates.

## Design Parameters

The table lists the main settings of the final simulation. The references give the architecture, AGC threshold ratio and external clock. Device sizes, internal biases and timing allocations come from the reproduction or the pixel teardown.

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
| | Nominal 0 dB V–I scaling voltage | 1.4 V |
| | +18 dB setting | R_CDS reduced to 1/8 of the 0 dB value |
| | AGC threshold | 1/8 of full scale, applied as an ideal branch selection |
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
| Power estimate | S/H amplifiers | 16 per ADC, with duty cycles assigned for sampling, kT/C cancellation and conversion |

## Power Estimate

The full-chip estimate scales the modeled biases by 104,376 column lines and 26,094 ADCs. It allocates 1.36 W to the S/H amplifiers, 0.66 W to column bias, 0.23 W to V–I conversion and 0.09 W to the ΔΣ analog core. An assumed 0.40 W covers digital processing, timing and output. The S/H estimate uses 16 amplifiers per ADC, with active intervals assigned according to the two-row pipeline.

## Limitations

- The pixel devices are 65 nm 3.3 V transistors (7.3 nm gate oxide), which differ from the thick-oxide devices of the original 90 nm CIS process.
- The FD junction capacitance is modeled as linear.
- PVT variation, device mismatch and fixed-pattern noise are not included.
- AGC selection and digital decimation are behavioral. Gain stitching uses the simulated codes directly, without simulating the on-chip calibration circuit.
- The model covers a single analog channel. Full-chip power depends on the assumed bias duty cycles and digital budget.
- The pixel structure and dimensions are taken from the TechInsights teardown of the IMX610; [1] shows only a standard 4T pixel.
