# PCB Layout & Design Rule Check (DRC)

A 50 × 50 mm, 4-layer stepper driver board with magnetic angle sensing, designed in Altium Designer to mount behind a NEMA 17 motor.

![Top 3D view](Layout_images/3D-1.png)

![Bottom 3D view](Layout_images/3D-2.png)

<img align="left" src="Layout_images/3D-1.png">

<img align="right" src="Layout_images/3D-2.png">

## Stackup

4 layers, symmetrical, about 1.6 mm, based on JLCPCB JLC04161H-7628.

| Layer | Use | Copper |
|---|---|---|
| L1 | Components, signals, power pours, GND pour | 1 oz |
| L2 | Solid ground plane | 0.5 oz |
| L3 | Split plane: VIN_MOTOR, GND, +3V3 | 0.5 oz |
| L4 | Signals, angle sensor, GND pour | 1 oz |

![Layer Stack View](Layout_images/Layer-Stack-Manager.png)

## Design rules

| Rule | Value |
|---|---|
| Clearance | 0.2 mm |
| Signal width (preferred) | 0.254 mm |
| Logic power width (preferred) | 0.5 mm |
| Motor traces | Mostly 0.5 mm, sized for 1.3 A peak |
| Input power | Copper pours |
| Vias (hole / diameter) | 0.3 / 0.6 mm signal, 0.4 / 0.8 mm power |
| Solder mask expansion / minimum sliver | 0.05 mm / 0.1 mm (green mask) |

Full report: [DRC report](Design_Rule_Verification-Report.pdf)

## Layout decisions

- **Input protection** sits in line at the power connector, so surges are clamped before they reach the rest of the board.
- **Buck converter:** input capacitor next to the regulator, short switch node, solid ground directly below.
- **Driver cooling:** exposed pad soldered to the board, with an array of about 30 vias to the ground plane. Estimated conduction loss is about 1.3 W at 1.3 A peak.
- **Angle sensor** at the board centre, away from the motor traces and the buck inductor.
- **ESD:** a TVS array (ESDALC6V1W5) on the SWD signals and a TVS (SMLVT3V3) on 3.3 V. Added after the first layout; the 3.3 V TVS is on the bottom side for space.

## References

The design was made **with reference to** the following. It has not been tested for compliance.

- EMC: EN 61000-6-2 / 6-4, IEC 61000-4-2 / 4-4 / 4-5 (design targets)
- IPC-2221 / 2222, IPC-2152, IPC-7351, IPC Class 2 (applied as general guidance)
- L6474, LT8609A and TLE5012B datasheets
- ST AN1709, AN5612; TI SLVA680, SLVA711, SNVA638, SZZA009

## Layers

| Top (L1) | Ground (L2) |
|---|---|
| ![L1](Layout_images/L1-Top-Layer.png) | ![L2](Layout_images/L2-Inner1-Layer.png) |

| Power (L3) | Bottom (L4) |
|---|---|
| ![L3](Layout_images/L3-Inner2-Layer.png) | ![L4](Layout_images/L4-Bottom-Layer.png) |

### Routing (GND pours hidden)

| Top (L1) | Bottom (L4) |
|---|---|
| ![L1 traces](Layout_images/L1-Top-Layer1.png) | ![L4 traces](Layout_images/L4-Bottom-Layer1.png) |


## Known limitations

- Not fabricated, so footprints, firmware, thermal and EMC behaviour are unproven.
- No external ESD protection on the motor outputs.

---

© 2027 Aizaz Ahmad Malik. All rights reserved.
