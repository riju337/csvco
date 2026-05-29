# Simulation Results

All simulations performed using Cadence Spectre in Virtuoso ADE Explorer.  
Library: `vco90` | Cell: `csvco90` | Technology: GPDK 90nm | Date: Feb–Mar 2026

---

## Complete File Index

| File | Simulation Type | Description |
|---|---|---|
| `ade_explorer_results_table.png` | Parametric sweep | ADE Explorer results table — frequency at each Vctrl from 100mV to 1.2V |
| `ade_freq_transient_600m.png` | Dual view | ADE side-by-side: freq curve + transient, Vctrl=600mV highlighted |
| `ade_freq_transient_1v2.png` | Dual view | ADE side-by-side: freq curve + transient, Vctrl=1.2V highlighted (505ps period) |
| `transient_1us.png` | Transient | All Vctrl steps, 1µs window — shows full frequency range |
| `transient_100ns.png` | Transient | All Vctrl steps, 100ns window — individual cycles visible |
| `transient_lab_monitor.png` | Transient | Lab monitor photo (March 19, 2026) of /op_inverter transient |
| `freq_vs_voltage_plot.png` | Parametric | Frequency vs Vctrl S-curve |
| `kvco_with_deriv.png` | Derived | Frequency + instantaneous Kvco (dF/dV) overlay |
| `kvco_plot.png` | Derived | Clean Kvco magnitude across tuning range |
| `delay_vs_vctrl.png` | Derived | Per-stage delay = 1/(2·N·f) vs Vctrl |
| `pss_response.png` | PSS | Frequency-domain spectrum, fundamental at 1.2 GHz |
| `phase_noise.png` | PNoise | Phase noise vs offset freq — 4 Vctrl curves (Cadence export) |
| `phase_noise_phone.png` | PNoise | Phase noise plot — lab phone photo |
| `power_consumption.png` | Transient | Instantaneous power at all Vctrl values |
| `undershoot_startup.png` | Transient | Startup undershoot to −0.8V, full ps-scale view |
| `undershoot_100ns.png` | Transient | Undershoot close-up at 100ns timescale |
| `freq_vs_voltage.csv` | Data | Raw tabulated Vctrl → frequency values |
| `netlist.spi` | Netlist | SPICE netlist export of full CSVCO circuit |

---

## Simulation Setup Summary

| Analysis | Key Settings |
|---|---|
| Transient | Stop=1µs, step=1ps, Vctrl swept 0.1→1.2V in 12 steps |
| PSS | Autonomous mode, skipdc=yes, fund≈600MHz, 10 harmonics |
| PNoise | Offset 1kHz–100MHz, reference from PSS |
| Parametric | vc = {From/To} 0.1:1.2:1.2 (12 design points) |

---

## Key Numerical Results

| Metric | Value |
|---|---|
| fmin (Vctrl=0.1V) | 4.82 MHz |
| fmax (Vctrl=1.2V) | 1.234 GHz |
| Average Kvco | ~1.08 GHz/V |
| Peak Kvco | ~1.87 GHz/V at Vctrl≈0.55V |
| Best linear region | 0.4V – 0.8V |
| Startup undershoot | −0.8V |
| Phase noise slope (far-out) | ~20 dB/decade (1/f²) |
