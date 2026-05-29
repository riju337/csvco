# Transistor Sizing Analysis

## Technology: GPDK 90nm CMOS

---

## Transistor Roles in CSVCO

| Transistor | Type | Role |
|---|---|---|
| M1 | NMOS | Current sink (bottom starving) — all stages |
| M2 | NMOS | Inverter pull-down |
| M3 | PMOS | Inverter pull-up |
| M4 | PMOS | Current source (top starving) — all stages |
| M5 | NMOS | Bias transistor (sets Vctrl reference) |
| M6 | PMOS | Bias transistor (mirrors current to M4) |

---

## Sizing Principles

### 1. Inverter Transistors (M2, M3)
- PMOS width is typically 2× NMOS width to equalize rise/fall times
- Smaller W/L → higher delay → lower frequency ceiling
- Larger W/L → lower delay → higher frequency ceiling but more power

```
Symmetry condition (equal drive strength):
  µn · (W/L)n = µp · (W/L)p
  Since µn ≈ 2µp:  (W/L)p ≈ 2 · (W/L)n
```

### 2. Current-Starving Transistors (M1, M4)
- Must operate in saturation for current-source behavior
- W/L ratio sets the maximum current available to the inverter
- Larger W/L → more current → higher max frequency
- Must be sized to not bottleneck at high Vctrl

### 3. Bias Transistors (M5, M6)
- Form the reference current mirror
- M5 diode-connected NMOS; M6 diode-connected PMOS
- Mirrored current sets the starving current in every delay stage
- Matching M1:M5 and M4:M6 ratios determines current scaling

---

## Effect of W/L on Key Parameters

| W/L (NMOS) | Effect on Frequency | Effect on Power | Effect on Phase Noise |
|---|---|---|---|
| Increase | Increases (faster switching) | Increases | Decreases (higher gm) |
| Decrease | Decreases | Decreases | Increases |

---

## Key Design Trade-offs

1. **Frequency range vs power** — Wider transistors increase both fmax and average current draw.

2. **Phase noise vs tuning range** — High Kvco (wide tuning range) increases phase noise sensitivity to supply and control noise.

3. **Startup reliability** — If starving transistors are too small, gm at low Vctrl is insufficient to start oscillation (Barkhausen criterion not met).

4. **Symmetry** — Asymmetric rise/fall times (mismatched PMOS/NMOS) cause duty cycle distortion at the output.

---

## Notes from Simulation

- Undershoot observed (−0.8V) indicates aggressive current pull-down at startup — NMOS starving transistors may be slightly oversized relative to load capacitance.
- Overshoot above VDD observed at high Vctrl — suggests output slew rate exceeds load settling time.
- Optimal operating window for PLL integration: Vctrl = 0.4V to 0.8V (linear Kvco region).
