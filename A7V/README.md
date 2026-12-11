# Sony A7 V (IMX910) Readout Chain Reproduction

English | [中文](README.zh-CN.md)

## Overview

This directory contains a transistor-level model of one column of the readout chain in the Sony A7 V image sensor. The model comprises the pixel, the column line, the reset sample-and-hold (S&H), the input coupling network, a two-stage comparator and a ramp DAC shared by all columns, together with the column bias, board-level regulators and gate drivers. Counting, digital correlated double sampling (CDS) and dual-gain merging are described behaviorally.

No circuit description of this sensor has been published. The work therefore takes as its starting point not a published circuit but measurements on a production camera, and proceeds in four steps:

1. Measure the read noise and related quantities in each readout mode (Section 1).
2. Identify the features of the data that constrain the circuit, and infer the readout architecture from them (Section 2).
3. Build each module at transistor level, taking device sizes from patents, the IMX610 teardown and the [A1 reproduction](../A1/) where possible (Section 3).
4. Compare the simulated full chain with all measured points, without adjusting any parameter (Sections 4 and 5).

Model parameters fall into four classes by source (summarized in [Section 3.10](#310-summary-of-parameter-sources)): *sourced* values backed by literature or the teardown; *data-derived* values chosen from the measurements; *tentative* values supported by indirect evidence; and *assumed* values chosen by convention without a source. The current version is baseline 13. It reproduces the read noise at 26 operating points with χ² = 44.6 and the row-correlated noise at 23 operating points with χ² = 47.5. The work is in progress.

Device sizes and connections are listed in [sizes.md](sizes.md); editable schematics are in [canvas/](canvas/).

## References

[1] Sony Corporation, US Patent 8,749,424 B2 (column comparator with capacitively coupled ramp and auto-zero).

[2] Y. Okada et al., "A 50.1-Mpixel 14-Bit 250-frames/s Back-Illuminated Stacked CMOS Image Sensor With Column-Parallel kT/C-Cancelling S&H and ΔΣ ADC," *IEEE J. Solid-State Circuits*, vol. 56, no. 11, pp. 3228–3235, 2021. DOI: [10.1109/JSSC.2021.3111154](https://doi.org/10.1109/JSSC.2021.3111154)

[3] TechInsights, Sony IMX610 teardown report (pixel schematic, device dimensions and metal thickness).

## 1. Measurements

### 1.1 Readout modes

The camera uses three readout modes; the mode in use is recorded in each RAW file.

| Mode | Condition of use | Conversion of the reset level | Counter clock | Measured operating points |
|---|---|---|---|---|
| ES | Electronic shutter, exposure ≥ 1/4 s | Held by an S&H, then converted | 1.152 GHz | HCG ISO 1000–8000 (8); LCG ISO 100–800 (4) |
| EFCS | Electronic front-curtain shutter, ISO ≥ 1000 | Converted directly | 0.45 GHz | HCG ISO 1000–8000 (6) |
| DG | Same shutter setting as EFCS, ISO ≤ 800 | Held by an S&H, then converted | 1.152 GHz | HCG ISO 100–400 (5); LCG ISO 100–400 (3) |

HCG and LCG denote the high and low pixel conversion gains. In DG mode each pixel is read once in each conversion gain within one row time, and the two results are merged into one output code. The counter clocks and timing of each mode (Section 3.9) are taken from the sensor configuration written by the camera.

### 1.2 Read noise

Read noise is measured on dark RAW frames with exposure times of at least 8 s. At shorter exposures the camera applies a spatial noise reduction to the RAW data that depends on ISO and exposure time. At exposures of 8 s or longer, the correlation coefficient between neighboring same-color pixels is at most 0.006 in all modes, and the data are regarded as spatially unprocessed. The blue channel carries an additional ×0.94 digital gain with random rounding, so only the R, Gr and Gb channels are used. Row and column means are removed from each channel, and the noise is computed from the body of the per-pixel noise distribution (the 10%–80% quantiles); the tail caused by random telegraph noise is evaluated separately. The conversion factor from output codes to electrons is calibrated with the photon-transfer curve. The output code widths vary by 1%–4% rms and add no measurable quantization noise.

In DG mode the merged output of a dark pixel comes from the HCG branch, so the DG LCG noise cannot be measured directly in the dark. The DG LCG target value is instead derived from the difference in flat-field variance between DG and ES within the LCG signal range.

### 1.3 Row-correlated noise

Row-correlated noise is the component shared by all pixels of a row. It is measured on the difference of two consecutive dark frames taken at the same setting, as the covariance between the left-half and right-half means of each row. Referred to the floating diffusion (FD), the measured values range from 22 to 69 µV².

### 1.4 Other measured quantities

| Quantity | Result | Method |
|---|---|---|
| HCG/LCG conversion-gain ratio | 6.95 | Ratio of means in the range where both gains are valid |
| Analog gain steps | Within 0.11% of the nominal 2^(n/3) | Ratio of means of interleaved frames under a stable light source |
| Code-gain difference between ES and EFCS | −0.02 ± 0.03% | Same |
| Spatial correlation of read noise | Correlation coefficient of about 2% for nearest neighbors along rows and columns; at most 0.001 at distances of 3 pixels or more | Dark frames |
| Rolling-shutter edge | Continuous across the sensor center | Flicker bands of an OLED light source |

## 2. Features of the Data and Inferred Architecture

This section summarizes the features of the measurements that bear on the circuit architecture, together with the inferences drawn from them. Noise quantities are referred to the FD.

### 2.1 Column line and pixel

The rolling-shutter edge shows no offset where it crosses the sensor center, and one conversion occupies two row periods (12.89 µs at a row period of 6.44 µs). Both observations indicate two column lines per column, each spanning the full pixel array and connected to the odd and even rows respectively, rather than a single line split at the array center, as in the A1.

The code gains of ES and EFCS agree within the measurement accuracy. Simulation shows that, because of the different column-line settling, a column current of 0.8 µA in EFCS against 4 µA in ES would make the code gains differ by 1.4%, which is 45σ away from the measured value. The two modes should therefore use the same column current.

The HCG/LCG conversion-gain ratio is 6.95, compared with about 4.27 in the A1, so the capacitances of the A7 V pixel differ from those of the A1. Moreover, the camera writes only a single global 12-bit gain word per frame. There is thus no per-column gain decision, and both the coarse and fine gain steps are decoded on chip from this word.

### 2.2 Comparator noise and ramp slope

The ES HCG, ES LCG and EFCS HCG data are described by a common power law, the three groups differing only by a constant:

`N = A_mode + B · (s / 2×10⁴ V/s)^β`

where N is the read-noise variance and s the ramp slope referred to the FD. The fit gives B = 9064 µV² and β = 0.71, with χ² = 22.8 for 18 points (Fig. 1).

![Fig. 1: measured read-noise variance against the ramp slope at the FD, with the common power law](figures/slope_law.png)

*Fig. 1. Measured read-noise variance against the ramp slope at the FD. The dotted lines show the power law shared by the three groups, which differ only by a constant.*

This noise component is governed by the ramp slope rather than by the gain setting. At equal ISO, the comparator noise of EFCS is 1/2.56 of that of ES, which equals the ratio of the counter clocks (1.152/0.45 GHz) and hence of the ramp slopes. A comparator that averages its input noise over a fixed voltage window swept by the ramp has a noise bandwidth proportional to the slope and would produce this behavior.

### 2.3 A mode-dependent constant term

At equal slope, the noise variance of ES HCG exceeds that of EFCS HCG by 4680 µV² (constant terms of 8871 and 4189 µV²). This additional term does not vary with ISO, slope, exposure time or signal and is spatially uncorrelated; it is also present in ES LCG and in DG, but absent in EFCS. Because its presence depends on the readout mode rather than on the conversion gain, it is inferred that in ES and DG the reset level is held by an S&H before conversion, so that the S&H sampling noise is frozen into the result, whereas EFCS converts the reset level directly.

### 2.4 Dual-gain mode

The DG HCG read noise at ISO 100, 125 and 160 is 1.795, 1.780 and 1.765 e⁻, respectively. Over this range the ramp slope changes by a factor of 1.6, yet the noise remains nearly constant; it decreases only where the coarse gain changes, at ISO 200 and 400. Within a coarse gain step, DG thus does not follow the slope law of Section 2.2: the coarse gain changes something other than the ramp slope, and the comparator bandwidth in DG is fixed.

The difference in flat-field variance between DG LCG and ES LCG is 42.7 ± 1.4, 49.6 ± 7.6 and 39.9 ± 0.6 e⁻² at ISO 100, 200 and 400, constant within the uncertainties. It is inferred that DG LCG is converted in the same way as ES LCG, with the slope set by ISO, apart from one additional fixed term.

### 2.5 Row-correlated noise

Row-correlated noise is present in all modes and decreases with increasing ISO. Since this noise is correlated across all columns of a row, it must originate at nodes shared by all columns, such as bias lines, the ramp DAC or the supplies. ES has an additional component of about 8–10 µV² proportional to 1/ISO that is absent in EFCS.

### 2.6 Summary

| Feature | Inference | Module |
|---|---|---|
| Rolling edge continuous across the center; conversion spans two row periods | Two full-height column lines per column | Column line (3.2) |
| Equal ES and EFCS code gain | Same column current in both modes | Column line (3.2) |
| HCG/LCG ratio of 6.95 | Pixel capacitances differ from the A1 | Pixel (3.1) |
| Single global gain word | No per-column gain decision; gain steps decoded on chip | Input network (3.4), comparator (3.5) |
| Noise follows a common power law in the slope | Comparator noise bandwidth proportional to the slope | Comparator (3.5) |
| Constant term of about 4700 µV² in all modes but EFCS | Reset level held by an S&H | Reset S&H (3.3) |
| DG HCG noise constant within a coarse step | Coarse gain by switched coupling capacitors; fixed comparator bandwidth in DG | Input network (3.4), comparator (3.5) |
| DG LCG differs from ES LCG by a constant | DG LCG converted as in ES | Input network (3.4) |
| Row-correlated noise in all modes | Noise from nodes shared by all columns | Column bias (3.6), ramp DAC (3.7), supplies (3.8) |

## 3. Circuit Model

Fig. 2 shows the top-level schematic of the full readout chain. The schematics of the individual modules are given in the following sections; the simulated netlist is identical to the drawn circuits. The noise contribution of each module is given in Section 5.2.

<img src="figures/schematic.svg" alt="Transistor-level schematic of the A7 V readout chain" width="100%">

*Fig. 2. Top-level schematic of the readout chain.*

### 3.1 Pixel

<img src="figures/blocks/pixel_col.svg" alt="Pixel and column line" width="100%">

*Fig. 3. Pixel and column line.*

The pixel topology and device dimensions are taken from the IMX610 teardown [3]. Two photodiodes share one FD; the gain switch MFDG connects the FD to the DC node, the reset transistor MRST is connected to the DC node, and two source followers MSF and MSF2 in parallel drive the column line through the row-select transistor MSEL. The devices are modeled with 65 nm 3.3 V transistors in place of those of the original CIS process. That the A7 V reuses the A1 pixel is an assumption. Because the teardown shows no explicit capacitor at the DC node, the conversion gain cannot be derived from the layout.

The model uses conversion gains of 108.0 µV/e⁻ in HCG and 15.54 µV/e⁻ in LCG. Only their ratio is measured; in dark data the absolute value is degenerate with the pixel and comparator noise. The physical range of the source-follower noise factor confines the absolute value to 97–115 µV/e⁻, within which 108.0 µV/e⁻ is chosen from the data. The A1 value of 85.7 µV/e⁻ lies outside this range.

White pixel noise arises almost entirely from the channel thermal noise of MSF and MSF2, each biased at 2 µA with gm/Id = 12.6 V⁻¹ in moderate inversion. It enters the result only during the 150–300 ns preceding each comparator decision and is of the order of kT/C of the column-line capacitance. The 1/f noise model uses the coefficient of 0.026 obtained from the A1 calibration, scaled with the CDS interval by a factor of 1.45 in ES and 1.11 in DG HCG; these two modes hold the reset level early, which lengthens the interval. The voltage gain from the FD to the comparator input difference is about 0.30, determined by the source follower and column line (0.818), the input capacitive divider (about 0.5) and the coupling on the reference side.

In DG HCG the reset level is sensitive to the FDG turn-off edge. After FDG opens, the FD continues to discharge slowly through the subthreshold conduction of MFDG; the edge shape changes the injection at the FD by 3–7 mV and alters the residual noise. No source is currently available for the parameters of the FDG driver.

### 3.2 Column line and column current

Following Section 2.1, each column has two 23.83 mm column lines, each connected to 1168 source followers. Each line is modeled by 12 RC segments of 637 Ω, with the comparator connected at the line center. The copper thickness of 130 nm is taken from the A1 teardown, and the line width of 0.6 µm is data-derived (optimum range 0.6–0.7 µm). This gives a resistance of 321 Ω/mm and a capacitance of 140 fF/mm, the latter estimated with the Sakurai–Tamaru formula.

The column current is 4 µA in both ES and EFCS. In DG it is 1.7 times higher, 6.8 µA (tentative), because in DG the HCG reset level must be converted about 1 µs after FDG opens, which requires faster settling.

In simulation, a 24.6 mV step settles from 10% to 90% in 280–296 ns. The thermal noise of the line resistance scales with the resistance rather than as kT/C and is included in the per-pixel noise.

### 3.3 Reset sample-and-hold

<img src="figures/blocks/reset_sh_h.svg" alt="Reset sample-and-hold, H path" width="100%">

*Fig. 4. Reset sample-and-hold, H path. The L path is identical; see [reset_sh_l.svg](figures/blocks/reset_sh_l.svg).*

Following Section 2.3, the reset level in ES and DG is held by an S&H before conversion. The reset level is sampled onto a 300 fF capacitor and held by a single-ended amplifier consisting of the NMOS common-source transistor HAB (16/2 µm) and the PMOS load HAM (4/4 µm); the capacitive feedback network follows the A1 S&H [2]. The held level is connected to the input capacitors through the switch SXSH or SXLH. The model contains two identical S&H circuits: the H path serves the ES and DG HCG reset levels, and the L path the DG LCG reset level. EFCS does not use an S&H.

The 300 fF sampling capacitance is data-derived (χ² minimum at about 293 fF). With this value fixed, the constant term of Section 2.3 follows from the simulated S&H noise without a free amplitude. The hold instants (1.2 and 1.8 µs in ES, 5.85 µs in DG HCG) are assumed.

The model satisfies the following constraints. The negative offset of the held level stays below about 4 mV. The DG HCG reset S&H has only about 0.9 µs between the opening of FDG and its conversion and must be correspondingly fast. With both S&H circuits on the same column, the HCG path affects the LCG CDS result by no more than 0.011 e⁻. An alternative in which the signal level is also held by an S&H would reduce the code gain and is therefore excluded.

### 3.4 Input coupling network and gain

<img src="figures/blocks/col_input_ramp.svg" alt="Column input switches and ramp coupling capacitors" width="60%">

*Fig. 5. Column input switches and ramp coupling capacitors.*

The comparator input node CIN receives the signal through C_S and C_L (100 fF each), which are switched either to the column line or to an S&H output; the ramp is coupled to CIN through C_RAMP. Following Section 2.4, the coarse gain of DG HCG is realized by adding the ramp coupling capacitors C_RAMP2 (67 fF) and C_RAMP4 (134 fF), for a total coupling capacitance of 67, 134 or 268 fF, while the DAC slope remains the same in all steps. Because the ramp level is close to the supply voltage, the gain switches must be thick-oxide devices.

This coarse-gain mechanism is tentative: it is not directly described in Sony patents, and the measured ×2→×1 gain step is 1.82 rather than 2. DG LCG does not use the coarse-gain capacitors and is converted as in ES, with the slope set by ISO.

### 3.5 Comparator

<img src="figures/blocks/col_cmp.svg" alt="Two-stage comparator" width="100%">

*Fig. 6. Two-stage comparator.*

The comparator uses the two-stage structure of patent [1]. The first stage is an NMOS differential pair (32/1 µm) with PMOS loads (1/3, 0.9/3 and 0.5/3 µm) and a 2/1 µm tail transistor MT; the ramp and the signal are coupled capacitively, and MAZ1 and MAZ2 are the auto-zero switches. The second stage consists of the PMOS common-source transistor M5 (2/3 µm) and the NMOS current source M6 (1/16 µm), whose gate voltage is sampled during auto-zero, so that no external bias line is needed. The second-stage output drives the counter directly without an output buffer; its slow transition and incomplete swing are inherent to this structure. The clamp transistor MCLP, taken from [1] with mirrored polarity in this model, acts only after the decision.

Following Section 2.2, a capacitor CO1 from the first-stage output to VDDA limits the bandwidth. Connecting CO1 to VDDA rather than ground prevents VDDA noise from being converted into decision-time error through M5. CO1 is inversely proportional to the ramp slope, CO1 = 154 fF × (slope at ES ISO 1000 / slope), with an upper limit of 2 pF; in DG it is fixed at 231 fF (Section 2.4). This is equivalent to averaging the noise over a 0.23 mV input window swept by the ramp, corresponding to an averaging time of about 15 ns at ES ISO 1000 and about 195 ns at EFCS ISO 8000. At ES ISO 1000 the first stage has a DC gain of 14.5, a 3 dB bandwidth of 14.3 MHz and a unity-gain frequency of 137 MHz.

CO1 is a behavioral stand-in, and the physical realization of the slope law in the chip remains open. A capacitor array selected by the gain word would require steps of no more than 2 dB and at least 12 settings. A window comparator with fixed internal timing would match ES only and give EFCS too steep a slope dependence.

After the terms above are accounted for, ES and EFCS retain a residual term that is constant in output codes: 2.08 DN² in ES HCG and 0.75 DN² in ES LCG and EFCS. Referred to the FD, it decreases as 1/ISO², equivalent to a decision-time jitter of about 1.2 ns. The latch input noise of 2–6 µV² and the picosecond-level digital delay jitter are both insufficient to produce it, so its origin should lie in the comparator decision itself. The model retains it as a fitted constant.

### 3.6 Column bias

<img src="figures/blocks/bias_gen.svg" alt="Column bias generator" width="100%">

*Fig. 7. Column bias generator.*

The bias lines are shared by all columns, so noise on them appears in every column simultaneously; they are the main source of row-correlated noise (Section 2.5). VBN, the gate voltage of all column current sources, is generated by a diode-connected master transistor (16/4 µm) with 190 pF of line capacitance. VBT, the bias of the comparator tail transistors, is generated by a low-current reference transistor (2/8 µm) and buffered by a five-transistor OTA in unity-gain configuration, with 190 pF on the line. With a passive VBT line the row-correlated noise would be about two orders of magnitude below the measurement; agreement requires a buffer bandwidth of about 10 MHz or more. VBSHP biases the loads of both S&H circuits and follows VDDH through a 1.52 nF capacitor. All of these sizes are assumed.

### 3.7 Ramp DAC

<img src="figures/blocks/ramp_dac.svg" alt="Ramp DAC: bias, current-steering array, SLOPE and DUMP buses, H and L references" width="100%">

*Fig. 8. Ramp DAC. First row, from left to right: the BIAS and CASC generators, three representative current-steering cells (binary bit B2 with m = 1, binary bit B9 with m = 128, and a thermometer segment with m = 256), and the SLOPE and DUMP buses. Second row: the H reference and the dump network (R_DUMP, C_DUMP, C_TOP). Third row: the L reference. The rows are connected through the nets SLOPE, DUMP and TOP.*

The ramp is generated by a 14-bit NMOS current-steering DAC with two additional fractional branches. The DAC drives the ramp bus directly, without a source follower. Each cell consists of a long-channel current source MI (1/32 µm) and a cascode MC; the switches MD and MX steer the current to SLOPE and DUMP, respectively. The lower 8 bits are binary-weighted and the upper bits are formed by 63 thermometer segments of 256 units each; a purely binary array produces glitches of up to 124 mV with a 30–40 ns recovery at major carries. SLOPE is pulled up through R_LOAD (60 Ω) to a reference voltage that is constant throughout each conversion. The unselected current flows through R_DUMP into the same reference, so that the reference always carries the full array current. Each reference consists of a PMOS current source MRB, a source follower MRF whose level is set by the divider R1/R2, a compensating pull-down MDM and a 10 µF capacitor. The HCG and LCG conversions of DG use the H and L references respectively; ES and EFCS use the H reference only. C_BUS represents the coupling load of the other columns on the ramp bus. The DC level of the ramp is shifted up by 0.8 V.

The DAC device sizes and the pull-up resistance are assumed; the circuit operates correctly with R_LOAD between about 40 and 100 Ω. The two fractional branches are designed as 1/4 and 1/2 unit, but because of the 0.5 µm minimum width both are 1/2 unit in the netlist.

The simulated ramp shows a ripple of about 0.1 mV with a period of 256 codes, a −0.5 mV start-up transient over the first 64 codes, an overall slope error of 0.13% and an integral nonlinearity of about ±1% over large swings. DAC noise is common to the whole row and contributes only to row-correlated noise. The DAC switch drivers are kept ideal: transistor-level drivers change the noise by 0.7%–1.2%, below the evaluation resolution, while increasing the simulation time about tenfold.

### 3.8 Regulators and gate drivers

[Regulator schematic](figures/blocks/ldo.svg) · [Gate driver schematic](figures/blocks/gate_drv.svg)

The five supplies for the pixel, reset, analog, S&H and DAC circuits, and the two supplies for the pixel row-line drivers, are provided by board-level PMOS LDOs of identical topology. The row-correlated noise requires ultra-low-noise regulators: at an output noise of about 2.5 nV/√Hz, each supply contributes no more than 0.6 µV² of row-correlated noise, whereas a standard low-noise LDO would raise the row-noise χ² to 2078.

The 17 pixel row lines and column control lines, of 11 types, are driven by two-stage CMOS inverters from ideal logic inputs, with an edge time constant of 0.6 ns. Each driver supply is connected through a 1 Ω grid resistance with 100 nF of decoupling. The driver noise is below 0.003 µV², and the edge rate matters only for FDG (Section 3.1). All regulator and driver sizes are assumed.

### 3.9 Digital back end and timing

[Column counter and latch](figures/blocks/column_count.svg) · [Digital CDS](figures/blocks/digital_cds.svg) · [Dual-gain merge](figures/blocks/dg_merge.svg)

When the comparator output switches, the counter latches the current count; digital CDS subtracts the reset code from the signal code. In DG mode the two branches are first gain-aligned and then merged into one output code. These modules are behavioral. The merge window and weights have not been determined, and the noise is evaluated separately for each branch before merging.

The timing is taken from the sensor configuration, which specifies time in units of 27.8 ns.

| Mode | Timing |
|---|---|
| ES | Reset ramp starts at 2.50 µs (window 0.889 µs; a dark pixel decides about 775 ns after the start); charge transfer at 3.53 µs; signal ramp starts at 5.69 µs |
| EFCS | Identical to ES up to the charge transfer, with all differences thereafter; reset window of 460 codes (assumed) |
| DG | LCG reset sampling at 4.01/4.36 µs; FDG opens at 4.96 µs; HCG reset conversion at 5.97 µs; first charge transfer at 7.48–8.01 µs; HCG signal conversion at 10.17 µs; second charge transfer at 11.93–12.45 µs; LCG reset conversion (from the S&H) at 15.32 µs; LCG signal conversion at 18.49 µs |

The ramp starts 0.1 V below its conversion range and overdrives the comparator for at least 200 ns (assumed). The DG HCG reset window is 1024 codes with the dark target at code 512 (assumed); a 256-code window would leave a margin of only about 2.5 mV at ISO 400.

### 3.10 Summary of parameter sources

| Class | Parameters |
|---|---|
| Sourced | Pixel topology and dimensions [3]; column-line copper thickness [3]; comparator structure [1]; S&H feedback network [2]; counter clocks and timing (sensor configuration); HCG/LCG ratio (measured) |
| Data-derived | Absolute conversion gain; column-line width; S&H sampling capacitance; proportionality of CO1 to the slope; regulator noise level; code-domain residual |
| Tentative | DG column-current factor; capacitive realization of the DG HCG coarse gain; ES-like conversion of DG LCG |
| Assumed | Device sizes of the comparator, DAC, bias, regulators and gate drivers; DAC pull-up resistance; S&H hold instants; reset window and overdrive; driver edge rate |

## 4. Simulation and Evaluation Method

Each operating point is simulated in three passes on the full transistor-level netlist. The first pass uses an ideal ramp with adaptive time steps and records the time grid. The second pass repeats the first on the same grid with fixed steps, as a self-check. The third pass uses the transistor-level DAC, regulators and gate drivers on the same grid. The final noise is computed as (first pass × third pass) / second pass, which agrees with a single adaptive simulation to within 1%–3%. Noise is computed by linear time-varying analysis of the simulated trajectory; at EFCS ISO 8000 this analysis differs from an analytic result by −4.6%. The gain of the third pass is taken from the slope of a straight line fitted over the conversion window rather than from a two-point secant, so that local DAC nonlinearity is not counted as gain error.

The per-point read noise includes all noise sources that are independent between columns. The row-correlated noise is the sum of the noise sources shared by all columns: VBN, VBT, VBSHP, the DAC, the regulators and the gate drivers.

The per-point χ² carries a sampling error of about ±9. The DAC ramp forms a step every 32 codes, and the position of the decision within a step changes the computed noise by up to 3.4% at DG HCG ISO 400, and by no more than 0.5% at most operating points. Averaging over four phases gives χ² = 53.3 for the read noise and 49.8 for the row-correlated noise.

## 5. Results

### 5.1 Read noise

![Fig. 9: modeled and measured read noise at 26 operating points](figures/noise.png)

*Fig. 9. Modeled and measured read noise at 26 operating points.*

| Mode | ISO | Measured (e⁻ rms) | Model (e⁻ rms) | Residual (σ) |
|---|---|---|---|---|
| ES HCG | 1000 / 1250 / 1600 / 2000 | 1.511 / 1.432 / 1.359 / 1.293 | 1.500 / 1.431 / 1.343 / 1.288 | −1.1 / −0.1 / −1.8 / −0.6 |
| ES HCG | 2500 / 4000 / 5000 / 8000 | 1.246 / 1.158 / 1.101 / 1.062 | 1.243 / 1.151 / 1.108 / 1.035 | −0.4 / −0.7 / +0.8 / −3.0 |
| EFCS HCG | 1000 / 1250 / 1600 | 1.085 / 1.012 / 0.942 | 1.087 / 1.020 / 0.965 | +0.3 / +0.9 / +2.5 |
| EFCS HCG | 2000 / 4000 / 8000 | 0.899 / 0.801 / 0.742 | 0.913 / 0.778 / 0.733 | +1.4 / −2.2 / −0.8 |
| DG HCG | 100 / 125 / 160 / 200 / 400 | 1.795 / 1.780 / 1.765 / 1.523 / 1.332 | 1.815 / 1.773 / 1.762 / 1.507 / 1.323 | +2.0 / −0.6 / −0.3 / −1.8 / −1.1 |
| ES LCG | 100 / 200 / 400 / 800 | 10.32 / 8.94 / 7.94 / 7.15 | 10.40 / 8.90 / 7.85 / 6.98 | +0.3 / −0.2 / −0.4 / −0.8 |
| DG LCG | 100 / 200 / 400 | 12.27 / 11.45 / 10.20 | 12.19 / 10.92 / 9.85 | −0.3 / −1.3 / −1.9 |

The residual is defined as (model − measurement) / σ. For LCG, σ is 6% of the noise variance; for HCG it is the larger of 150 µV² and 1% of the variance.

### 5.2 Noise composition

![Fig. 10: composition of the modeled read-noise variance at each operating point](figures/noise_budget.png)

*Fig. 10. Composition of the modeled read-noise variance at each operating point.*

The comparator is the largest single noise source, accounting for 33%–55% in ES and EFCS, 48%–71% in DG HCG and 43%–50% in DG LCG. The pixel and the column current source together account for 15%–45% in HCG. The reset S&H contributes 12%–18% in ES, 7%–13% in DG HCG, 35%–37% in DG LCG and nothing in EFCS. The column-line resistance and switches contribute 3%–17%. The code-domain residual is significant only in ES and EFCS at low ISO, reaching about 17% in ES HCG at ISO 1000.

### 5.3 Row-correlated noise

| Mode | ISO | Measured | Model | of which VBN | of which VBT | of which DAC | Residual (σ) |
|---|---|---|---|---|---|---|---|
| DG HCG | 100 | 63.8 ± 3.4 | 76.4 | 21.2 | 24.6 | 29.1 | −3.7 |
| DG HCG | 125 | 68.6 ± 4.2 | 75.2 | 21.2 | 24.7 | 27.9 | −1.6 |
| DG HCG | 160 | 68.8 ± 3.7 | 74.6 | 21.4 | 24.7 | 27.1 | −1.6 |
| DG HCG | 200 | 50.6 ± 2.7 | 52.8 | 21.4 | 21.9 | 8.2 | −0.8 |
| DG HCG | 400 | 39.8 ± 2.2 | 44.8 | 21.6 | 19.8 | 2.3 | −2.3 |
| ES HCG | 1000 | 52.8 ± 2.8 | 48.1 | 18.1 | 21.5 | 6.3 | +1.7 |
| ES HCG | 2000 | 43.5 ± 2.4 | 41.5 | 18.4 | 17.2 | 3.9 | +0.8 |
| ES HCG | 4000 | 33.9 ± 1.9 | 35.2 | 18.5 | 12.6 | 2.2 | −0.7 |
| ES HCG | 8000 | 28.8 ± 1.6 | 29.2 | 18.1 | 8.2 | 1.1 | −0.3 |
| EFCS HCG | 1000 | 37.9 ± 2.0 | 39.8 | 18.0 | 15.8 | 5.1 | −0.9 |
| EFCS HCG | 2000 | 27.4 ± 1.6 | 32.2 | 17.8 | 11.0 | 2.8 | −3.1 |
| EFCS HCG | 4000 | 26.3 ± 1.6 | 25.9 | 17.1 | 6.9 | 1.4 | +0.2 |
| EFCS HCG | 8000 | 22.6 ± 1.5 | 23.8 | 16.6 | 5.8 | 0.8 | −0.8 |
| ES LCG | 100 | 46.8 ± 2.9 | 42.8 | 8.2 | 24.8 | 7.9 | +1.4 |
| ES LCG | 200 | 34.4 ± 2.6 | 35.3 | 8.1 | 20.2 | 5.3 | −0.3 |
| ES LCG | 400 | 28.7 ± 2.5 | 28.0 | 8.0 | 15.4 | 3.1 | +0.3 |
| ES LCG | 800 | 22.3 ± 1.3 | 21.9 | 8.0 | 10.7 | 1.7 | +0.3 |

Values are in µV² referred to the FD. The residual is defined as (measurement − model) / σ. The table lists 17 of the 23 evaluated points; the remaining six (ES HCG ISO 1250, 1600, 2500 and 5000, and EFCS ISO 1250 and 1600) are also included in χ². The model values additionally include the contributions of VBSHP and the supplies, at most 2.2 µV² in total.

## 6. Discussion

### 6.1 Open questions

| Question | Status |
|---|---|
| Physical origin of the slope law (2.2) | CO1 is a behavioral stand-in; a window comparator with fixed internal timing matches ES only |
| Code-domain residual (3.5) | Treated as a fitted constant; ES HCG exceeds EFCS by 1.33 DN², origin unknown |
| ES row-noise deficit (2.5) | Specific to ES, proportional to 1/ISO, about 8–10 µV²; bias lines, DAC, supplies, comparator band-limiting window and filter bypass have been excluded |
| DG HCG ISO 100 row noise | Model 3.7σ too high, with the DAC as the largest contribution |
| Absolute conversion gain (3.1) | Requires an independent voltage-domain calibration |
| Realization of the DG HCG coarse gain (3.4) | Capacitor switching is tentative; measured ×2→×1 step of 1.82 |
| Conversion of DG LCG (2.4) | No direct evidence from the sensor configuration or patents |
| DG merge window and weights (3.9) | Not yet determined; whether DG ISO 800 uses digital gain has not been checked |

### 6.2 Limitations of the model

- The timing generator, DAC switch drivers, VTB reference, regulator inputs, counter and latch are ideal or behavioral; CO1 and the code-domain residual are behavioral.
- Only one column is simulated. The other columns are represented as a DC load and as lumped capacitance on the ramp bus; the package, on-chip power distribution beyond the driver grid, and row-line RC are not modeled.
- At DG LCG ISO 100 the DAC output reaches its upper limit from code 5100 onward, so bright signals are clipped; the dark noise is unaffected.
- The pixel devices are 65 nm 3.3 V transistors rather than the original CIS process.
