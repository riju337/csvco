# VCO Performance Calculations

## Extracted Simulation Parameters

| Parameter | Value |
|---|---|
| Minimum Frequency (fmin) | 3.001 MHz |
| Maximum Frequency (fmax) | 1.194 GHz |
| Control Voltage Range | 0.1 V to 1.2 V |
| Number of Stages (N) | 5 |
| Supply Voltage (VDD) | 1.2 V |

---

## 1. Tuning Range

```
Tuning Range = fmax − fmin
             = 1.194 GHz − 0.003001 GHz
             = 1.190999 GHz
             ≈ 1.191 GHz
```

---

## 2. Center Frequency

```
fcenter = (fmax + fmin) / 2
        = (1.194 + 0.003001) / 2
        = 0.5985 GHz
        ≈ 598.5 MHz
```

---

## 3. Percentage Tuning Range

```
Tuning Range (%) = (fmax − fmin) / fcenter × 100
                 = 1.191 / 0.5985 × 100
                 ≈ 199%
```

---

## 4. VCO Gain (Kvco)

```
Kvco = Δf / ΔVcontrol
     = (fmax − fmin) / (Vmax − Vmin)
     = 1.191 GHz / (1.2 V − 0.1 V)
     = 1.191 / 1.1
     ≈ 1.083 GHz/V
```

---

## 5. Oscillation Frequency Formula

The oscillation frequency of the CSVCO is governed by:

```
fosc = Id / (N · Ctotal · (VDD − Vc))
```

Where:
- `Id`     = bias current through current-starving transistors
- `N`      = number of inverter stages (= 5)
- `Ctotal` = total node capacitance per stage
- `VDD`    = supply voltage (1.2 V)
- `Vc`     = control voltage

---

## 6. Total Node Capacitance

```
Ctotal = Cout + Cin
       = Cox·Wp·Lp + Cox·Wn·Ln + (3/2)·Cox·(Wp·Lp + Wn·Ln)
       = (5/2)·Cox·(Wp·Lp + Wn·Ln)
```

Where:
- `Cox` = oxide capacitance per unit area
- `Wp`, `Wn` = PMOS and NMOS channel widths
- `Lp`, `Ln` = PMOS and NMOS channel lengths

---

## 7. Propagation Delay per Stage

```
fosc = 1 / (2 · N · td)
```

Therefore:
```
td = 1 / (2 · N · fosc)
```

At Vctrl = 0.6 V (fosc ≈ 575.53 MHz, N = 5):
```
td = 1 / (2 × 5 × 575.53×10⁶)
   ≈ 173.8 ps per stage
```

---

## 8. Final Results Summary

| Metric | Value |
|---|---|
| fmin | 3.001 MHz |
| fmax | 1.194 GHz |
| fcenter | ~598.5 MHz |
| Tuning Range | ~1.191 GHz |
| Tuning Range (%) | ~199% |
| Kvco | ~1.08 GHz/V |
| td at 0.6V | ~173.8 ps |
