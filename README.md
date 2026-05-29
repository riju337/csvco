# Current Starved VCO (CSVCO)
### B.Tech Mini Project — Electronics & Communication Engineering
**Government Engineering College Thrissur | APJ Abdul Kalam Technological University | April 2026**

---

## Team Members

| Name | Roll Number |
|---|---|
| Adithya S | TCR23EC004 |
| Arjun Krishna | TCR23EC009 |
| Nandana Rajesh | TCR23EC049 |
| Riju G | TCR23EC058 |

**Guide:** Prof. Soumithra, Assistant Professor, Dept. of ECE, GEC Thrissur  
**Project Coordinators:** Prof. Asha J & Prof. Sunny T D, Dept. of ECE, GEC Thrissur

---

## Abstract

A Current-Starved Voltage-Controlled Oscillator (CSVCO) is a modified ring oscillator where the current supplied to inverter stages is limited by additional control transistors, enabling precise frequency tuning via a bias voltage. This project designs, simulates, and analyzes a 5-stage CSVCO using Cadence Virtuoso with GPDK 90nm CMOS technology. Key metrics — oscillation frequency, tuning range, phase noise, power consumption, and VCO gain (Kvco) — were validated through Cadence Spectre simulations.

---

## Key Specifications

| Parameter | Value |
|---|---|
| Technology | CMOS (GPDK 90nm) |
| Supply Voltage (VDD) | 1.2 V |
| Control Voltage Range | 0.1 V – 1.2 V |
| Minimum Frequency | 3.001 MHz |
| Maximum Frequency | 1.194 GHz |
| Center Frequency | ~598.5 MHz |
| Tuning Range | ~1.191 GHz (~199%) |
| VCO Gain (Kvco) | ~1.08 GHz/V |
| Peak Kvco | ~1.87 GHz/V at Vctrl ≈ 0.55V |
| Number of Stages | 5 |
| EDA Tool | Cadence Virtuoso / Spectre |

---

## Circuit Description

The CSVCO consists of three key blocks:

1. **Ring Oscillator Core** — Five CMOS inverters (PMOS + NMOS pairs) connected in a loop. The odd number of stages ensures continuous oscillation via feedback.
2. **Current-Starving Transistors** — Additional PMOS transistors (top) limit charging current; NMOS transistors (bottom) limit discharging current. Gates driven by Vctrl.
3. **Control Voltage (Vctrl)** — Adjusts current through the starving transistors, directly controlling propagation delay and hence oscillation frequency.

**Frequency equation:**
```
fosc = Id / (N · Ctotal · (VDD - Vc))
```
where N = number of stages, Ctotal = total node capacitance, Id = bias current.

**Transistor roles:**

| Transistor | Type | Role |
|---|---|---|
| M1 | NMOS | Current sink — bottom starving, all stages |
| M2 | NMOS | Inverter pull-down |
| M3 | PMOS | Inverter pull-up |
| M4 | PMOS | Current source — top starving, all stages |
| M5 | NMOS | Diode-connected bias (Vctrl reference) |
| M6 | PMOS | Diode-connected bias (mirrors to M4) |

---

## Repository Structure

```
csvco-project/
├── README.md
├── .gitignore
├── LICENSE
│
├── docs/
│   ├── CSVCO_report.pdf
│   └── references.md
│
├── schematics/
│   ├── csvco_schematic_cadence.png     ← Virtuoso schematic editor view
│   ├── csvco_schematic_pdf.png         ← PDF export of full schematic
│   ├── csvco_layout_cadence.png        ← Physical layout (DRC/LVS clean)
│   └── README.md
│
├── simulations/
│   ├── transient_1us.png               ← VCO output, 1µs window
│   ├── transient_100ns.png             ← VCO output, 100ns window
│   ├── ade_freq_transient_600m.png     ← ADE: freq+transient, Vctrl=600mV highlighted
│   ├── ade_freq_transient_1v2.png      ← ADE: freq+transient, Vctrl=1.2V highlighted
│   ├── ade_explorer_results_table.png  ← ADE Explorer results table (all Vctrl points)
│   ├── freq_vs_voltage_plot.png        ← Frequency vs Vctrl curve
│   ├── kvco_with_deriv.png             ← Kvco + dF/dV overlay
│   ├── kvco_plot.png                   ← Kvco magnitude
│   ├── delay_vs_vctrl.png              ← Propagation delay per stage
│   ├── pss_response.png                ← PSS frequency spectrum
│   ├── phase_noise.png                 ← PNoise (Cadence export)
│   ├── phase_noise_phone.png           ← PNoise (lab photo)
│   ├── power_consumption.png           ← Transient power plot
│   ├── undershoot_startup.png          ← Startup undershoot, full view
│   ├── undershoot_100ns.png            ← Undershoot close-up, 100ns
│   ├── transient_lab_monitor.png       ← Lab monitor photo of transient
│   ├── freq_vs_voltage.csv             ← Raw tabulated data
│   ├── netlist.spi                     ← SPICE netlist
│   └── README.md
│
├── calculations/
│   ├── vco_performance.md
│   └── transistor_sizing.md
│
└── presentations/
    └── README.md
```

---

## Schematics

### Cadence Virtuoso Schematic Editor
The full CSVCO schematic as designed in Cadence Virtuoso. Shows the 5-stage ring oscillator core with current-starving PMOS (top row, W=860n/W=1.4u) and NMOS (bottom row, W=270n/W=700n) transistors. The bias stage (M5/M6) is visible on the left. Output port `vco_osc` and `op_inverter` buffer are on the right.

![CSVCO Schematic — Cadence Virtuoso](schematics/csvco_schematic_cadence.png)

### Schematic — PDF Export
High-resolution PDF export of the same schematic, showing transistor names (NM0–NM14, PM2–PM11), device parameters, and all net connections. Library: `vco90`, Cell: `csvco90`, Technology: GPDK 90nm.

![CSVCO Schematic — PDF Export](schematics/csvco_schematic_pdf.png)

### Physical Layout — Cadence Virtuoso Layout Editor
Layout of the CSVCO showing metal layer routing (green = M1, blue = M2), device placement, VDD rail at top, GND at bottom, `/vcontrol/` input on the left, and `op_inverter` output port on the right. Passed DRC and LVS checks.

![CSVCO Layout — Cadence](schematics/csvco_layout_cadence.png)

---

## Simulation Results

### ADE Explorer — Frequency Sweep Results Table
The Virtuoso ADE Explorer results table showing measured oscillation frequency at each Vctrl step from 100mV to 1.2V. Confirms the full tuning range from 4.82 MHz (at 100mV) to beyond 1.2 GHz (at 1.2V). Each point includes the `/op_inverter` output waveform thumbnail.

![ADE Explorer Results Table](simulations/ade_explorer_results_table.png)

| Vctrl | Frequency |
|---|---|
| 100 mV | 4.82 MHz |
| 200 mV | 24.55 MHz |
| 300 mV | 83.03 MHz |
| 400 mV | 202.7 MHz |
| 500 mV | 370.4 MHz |
| 600 mV | 550.1 MHz |
| 700 mV | 720.3 MHz |
| 800 mV | 875.4 MHz |
| 900 mV | 1.014 GHz |
| 1.0 V | 1.134 GHz |
| 1.1 V | 1.234 GHz |

---

### ADE Dual View — Frequency Curve + Transient (Vctrl = 600mV highlighted)
Side-by-side ADE view. **Left panel:** Frequency vs Vctrl S-curve (yellow). **Right panel:** Transient response of `/op_inverter` at all 12 Vctrl sweep points. The 600mV trace is highlighted in pink — at this bias point the output period is approximately 1.8 ns (frequency ≈ 550 MHz), showing clean square-wave switching.

![ADE Freq + Transient — 600mV highlighted](simulations/ade_freq_transient_600m.png)

---

### ADE Dual View — Frequency Curve + Transient (Vctrl = 1.2V highlighted)
Same dual view with Vctrl = 1.2V (pink/magenta) highlighted. The marker reads **505.362 ps period, 883.115 mV amplitude** — corresponding to ~1.98 GHz at the op_inverter output node. Waveform shows sharp transitions at maximum frequency.

![ADE Freq + Transient — 1.2V highlighted](simulations/ade_freq_transient_1v2.png)

---

### Transient Response — 1µs Window
VCO output (`/net2`) swept across all Vctrl values from 100mV to 1.2V. Each row corresponds to one Vctrl step. At 100mV the signal barely oscillates; by 1.2V the output is a dense high-frequency square wave. Frequency visibly compresses with increasing Vctrl.

![Transient Response — 1µs](simulations/transient_1us.png)

---

### Transient Response — 100ns Window
Zoomed-in view of the same transient sweep over 100ns. Individual cycles are clearly visible at all Vctrl values. The progression from slow (300mV, ~3 cycles visible) to fast (1.2V, dense oscillation) confirms the wide tuning range.

![Transient Response — 100ns](simulations/transient_100ns.png)

---

### Lab Monitor — Transient Response (March 19, 2026)
Photo of the Virtuoso waveform viewer on the lab workstation (GEC Thrissur, EC874-A monitor) showing the `/op_inverter` transient response. Multiple Vctrl traces visible simultaneously. Taken during the simulation session on March 19, 2026 at 16:40.

![Transient — Lab Monitor Photo](simulations/transient_lab_monitor.png)

---

### Frequency vs Control Voltage
Measured oscillation frequency plotted against Vctrl from 0.2V to 1.2V. The curve is nonlinear — relatively flat below 0.3V (limited current), steeply rising between 0.4V–0.8V (high sensitivity region), and beginning to saturate above 1.0V. Full raw data in [`simulations/freq_vs_voltage.csv`](simulations/freq_vs_voltage.csv).

![Frequency vs Vctrl](simulations/freq_vs_voltage_plot.png)

---

### Kvco — Frequency and Derivative Overlay
Red curve = oscillation frequency vs Vctrl. Yellow curve = instantaneous Kvco (dF/dVctrl, the derivative). Peak Kvco of approximately **1.87 GHz/V** occurs near Vctrl ≈ 0.55V — this is the region of maximum VCO sensitivity. Above 0.8V, Kvco drops as the current mirrors approach saturation.

![Kvco with Derivative](simulations/kvco_with_deriv.png)

---

### Kvco — Magnitude Plot
Clean view of Kvco across the control voltage range. Confirms average gain of ~1.08 GHz/V across the full 0.1V–1.2V range, suitable for PLL integration where a stable, predictable gain is required.

![Kvco Plot](simulations/kvco_plot.png)

---

### Propagation Delay per Stage vs Vctrl
Plots `1/(2·N·f)` — the per-stage propagation delay derived from the oscillation frequency. At Vctrl = 0.1V the delay exceeds 22 ns/stage due to very limited current. As Vctrl rises above 0.3V, delay drops exponentially and plateaus near 0 above 0.5V. This inverse relationship directly governs the frequency tuning mechanism.

![Delay vs Vctrl](simulations/delay_vs_vctrl.png)

---

### Periodic Steady State (PSS) Response
Frequency-domain spectrum from the PSS analysis at Vctrl = 1.2V. The dominant spike at **1.2 GHz** is the fundamental oscillation frequency. Smaller harmonic spikes at 2×, 3×, etc. are visible, characterizing the total harmonic distortion (THD) of the output waveform.

![PSS Response](simulations/pss_response.png)

---

### Phase Noise — Cadence Export
PNoise analysis result showing four curves corresponding to four different Vctrl bias conditions. Two distinct regions are visible:
- **1/f³ region** (10³–10⁵ Hz offset): steep slope dominated by upconverted MOSFET flicker noise
- **1/f² region** (10⁶–10⁸ Hz offset): thermal noise floor shaped by the oscillator feedback loop (~20 dB/decade rolloff)

Higher Vctrl (blue curve, lowest) gives better phase noise due to higher transconductance.

![Phase Noise — Cadence](simulations/phase_noise.png)

---

### Phase Noise — Lab Photo
Photograph of the phase noise plot on the Virtuoso waveform viewer, taken on a phone during the lab session. Shows the characteristic straight-line 1/f² slope from 10³ to 10⁸ Hz offset, with output noise ranging from 0 dBc/Hz at close-in to approximately −120 dBc/Hz at 100 MHz offset.

![Phase Noise — Lab Photo](simulations/phase_noise_phone.png)

---

### Power Consumption
Transient power plot (`Total; tran P`) showing instantaneous power dissipation across all Vctrl sweep values. At low Vctrl (100–300mV) power is near-constant and minimal. Above 500mV, periodic power spikes appear corresponding to switching events. At 1.2V, peak spikes reach ~800 µW with average power increasing due to higher bias currents through the current-starved stages.

![Power Consumption](simulations/power_consumption.png)

---

### Startup Undershoot — Full View
Startup transient showing the initial undershoot to **−0.8V** before the feedback loop stabilizes. This occurs because capacitive coupling (Miller effect) pulls the intermediate nodes below ground before the ring oscillator establishes stable oscillation. The signals settle to their DC operating points between 80–160 ps depending on Vctrl.

![Undershoot — Startup](simulations/undershoot_startup.png)

---

### Undershoot — 100ns Close-up
Zoomed view of the net2 node during startup at 100ns timescale. The undershoot magnitude and recovery time both vary with Vctrl — lower control voltages show shallower undershoot but slower recovery, while higher Vctrl causes deeper undershoot with faster settling.

![Undershoot — 100ns Detail](simulations/undershoot_100ns.png)

---

## Design Challenges

- **Startup undershoot (−0.8V)** — Nodes pulled below GND before feedback stabilizes. Caused by Miller effect / inductive kickback at high switching speeds. Risk: forward-biasing parasitic diodes.
- **Output overshoot above VDD** — Charge dumping at high Vctrl causes output to momentarily exceed 1.2V, stressing gate oxide of subsequent stages.
- **Nonlinear tuning** — Frequency vs Vctrl is S-shaped. Linear region (0.4V–0.8V) is usable for PLL; outside this range sensitivity drops significantly.
- **Oscillator startup at low Vctrl** — At Vctrl < 0.2V, gm of inverter stages is insufficient to satisfy the Barkhausen criterion; circuit stalls at DC operating point instead of oscillating.
- **Slew rate limitation** — At very low bias current, charging rate of capacitive nodes is too slow to reach switching threshold within the required timeframe, causing stretched waveforms.

---

## How to Reproduce

### Prerequisites
- Cadence Virtuoso (with Spectre simulator)
- GPDK 90nm technology library attached
- Linux workstation (CentOS/RHEL recommended)

### Steps

```bash
# 1. Launch Virtuoso
virtuoso &

# 2. Open Library Manager → attach vco90 library with GPDK 90nm tech file
# 3. Open cell: csvco90 → view: schematic
# 4. Launch ADE Explorer: Launch → ADE Explorer → Create New Setup
# 5. Set analysis: tran, stop=1u, step=1p
# 6. Set variable: vc = {From/To} 0.1:1.2:1.2 (12 points)
# 7. Add output: frequency(VT("/op_inverter"))
# 8. Click Run
```

For phase noise: run PSS first (autonomous mode, fund ≈ 600MHz), then PNoise sweep 1kHz–100MHz.

---

## References

See [`docs/references.md`](docs/references.md) for full bibliography.

1. K. Peepra and R. C. Gurjar, "A Linear Current Starved Voltage Controlled Ring Oscillator," *ICRIEECE 2018*
2. B. Razavi, *Design of Analog CMOS Integrated Circuits*, McGraw-Hill, 2000
3. Cadence Design Systems, *Virtuoso ADE User Guide*, 2023

---

## License

MIT License — see [LICENSE](LICENSE). Submitted for academic purposes under APJ Abdul Kalam Technological University, 2026.
