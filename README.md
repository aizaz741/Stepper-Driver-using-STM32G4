# Stepper Driver using STM32G4

A standalone stepper motor driver board built around an **STM32G431CBT6** microcontroller and the **L6474** stepper driver, designed as a 4-layer PCB in **Altium Designer**. The project focuses on PCB design practice: input and ESD protection, EMC, thermal management and IPC-referenced design rules. The design is complete and backed by simulation and datasheet references. It passes its design rule check, but it has not been fabricated or tested.

### Tools

Altium Designer 23 23.1.1.15, LTspice 24.1.5.0

## Project status

| Step | Content | Doc |
|------|---------|-----|
| 1 | LTspice simulation | [Simulation](Simulation/) |
| 2 | Altium schematics | [Schematics](Schematics/) |
| 3 | Altium PCB layout | [PCB Layout](PCB_Layout/) |

## Design goals

- **Protection circuits:** fuse, reverse-polarity P-FET, TVS clamp, bulk capacitance, input filtering and ESD protection.
- **EMC design practice:** with reference to EN 61000-6-2/ EN 61000-6-4 (industrial environments) and the ESD, EFT and surge tests of IEC 61000-4-2/-4-4/-4-5.
- **Thermal management:** heat path of the motor driver, copper pours and via strategy.
- **Signal routing:** short SPI and SWD routes. No impedance control or length matching is needed at these speeds.
- **IPC standards:** IPC-2221/2222 for spacing, annular rings and vias; IPC-2152 for current capacity; IPC-7351 for footprints; IPC Class 2 for fabrication.

## Step 1 Scope: Simulation

LTspice simulations of the power-input with input protection and regulator circuits. Plots are in [`Simulation/`](Simulation/).

## Step 2 Scope: Schematics

Altium Designer schematics covering input protection and the 3.3 V buck regulator, the STM32G431 microcontroller with SWD, and the L6474 motor driver with a TLE5012B angle sensor.

The schematic sheets (PDF) and ERC Verficiation are in [`Schematics/`](Schematics/).

## Step 3 Scope: PCB Layout

A 50 × 50 mm, 4-layer board (signal, ground, split power, signal) that mounts behind a NEMA 17 motor, with input and ESD protection, buck, microcontroller and motor driver placed and routed.

Layer images, 3D views, design rules, known limitations and the DRC report are in [`PCB_Layout/`](PCB_Layout/).

## References

Manufacturers' datasheets are considered for application circuits. Individual components' references are provided in their respective steps.

---

© 2027 Aizaz Ahmad Malik. All rights reserved.
