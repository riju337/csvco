# Schematics

All schematic and layout files exported from Cadence Virtuoso.  
Library: `vco90` | Cell: `csvco90` | Technology: GPDK 90nm

---

## File Index

| File | Description |
|---|---|
| `csvco_schematic_cadence.png` | Full CSVCO schematic in Cadence Virtuoso Schematic Editor. Shows all transistors (NM0–NM14, PM2–PM11), net connections, VDD/GND rails, Vctrl input, vco_osc and op_inverter output ports. |
| `csvco_schematic_pdf.png` | PDF export of the same schematic (high contrast, dark background). Clear view of all device parameters: PMOS W=860n–1.4u, NMOS W=270n–700n, L=130n throughout. |
| `csvco_layout_cadence.png` | Physical layout in Cadence Virtuoso Layout Editor. Metal layers: green=M1, blue=M2. VDD bus at top, GND at bottom, /vcontrol/ input left, op_inverter output right. DRC and LVS clean. |

---

## Circuit Topology (ASCII)

```
VDD ────────────────────────────────────────────────
     │         │         │         │         │
  [M4 PMOS] [M4 PMOS] [M4 PMOS] [M4 PMOS] [M4 PMOS]   ← current sources
     │         │         │         │         │
  [M3 PMOS] [M3 PMOS] [M3 PMOS] [M3 PMOS] [M3 PMOS]   ← inverter pull-up
     ├─out────►├─out────►├─out────►├─out────►├─out──► vco_osc → [buf] → op_inverter
  [M2 NMOS] [M2 NMOS] [M2 NMOS] [M2 NMOS] [M2 NMOS]   ← inverter pull-down
     │         │         │         │         │
  [M1 NMOS] [M1 NMOS] [M1 NMOS] [M1 NMOS] [M1 NMOS]   ← current sinks
     │         │         │         │         │
GND ────────────────────────────────────────────────

Feedback: op_inverter output → stage 1 input (ring closure)

Bias stage (left):
  Vctrl → [M5 NMOS diode] → Vbias_n → gates of all M1
          [M6 PMOS diode] → Vbias_p → gates of all M4
```

---

## Device Parameters (from schematic)

| Device | Type | W | L | Role |
|---|---|---|---|---|
| M1 (×5) | NMOS 1V | 270n | 130n | Current sink |
| M2 (×5) | NMOS 1V | 700n | 130n | Inverter pull-down |
| M3 (×5) | PMOS 1V | 1.4u | 130n | Inverter pull-up |
| M4 (×5) | PMOS 1V | 860n | 130n | Current source |
| M5 | NMOS 1V | 270n | 130n | Bias (diode-connected) |
| M6 | PMOS 1V | 2u | 130n | Bias (diode-connected) |
| Output buf | PMOS+NMOS | 2u / 700n | 130n | Output buffer |
