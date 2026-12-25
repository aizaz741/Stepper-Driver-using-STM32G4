# Stepper Driver using STM32G4

A standalone stepper motor drive built around an **STM32G431CBT6** microcontroller and the **L6474** stepper driver, designed as a multi-layer PCB in **Altium Designer**. The project focuses on PCB design practice: input protection, EMC, thermal management, impedance-controlled signals and IPC-2221/2222 design rules. Every design decision is backed by simulation or by a datasheet reference.

### Tools

Altium Designer 23 23.1.1.15, LTspice 24.1.5.0

## Project status

| Step | Content | Doc |
|------|---------|-----|
| 1 | LTspice simulation | [Simulation](Simulation/) |
| 2 | Altium schematics | [Schematics](Schematics/) |
| 3 | Altium PCB layout | In progress |

## Design goals

- **Protection circuits:** fuse, reverse-polarity P-FET, TVS clamp, bulk capacitance, input filtering and ESD protection on external connectors.
- **EMC design practice:** with reference to EN 61000-6-2/ EN 61000-6-4 (industrial environments) and the ESD, EFT and surge tests of IEC 61000-4-2/-4-4/-4-5.
- **Thermal management:** heat path of the motor driver, copper pours and via strategy.
- **High-speed layout practice:** SPI signals (short routes, series termination, continuous return path).
- **IPC standards:** IPC-2221/2222 for spacing, annular rings and vias; IPC-2152 for current capacity; IPC-7351 for footprints; IPC Class 2 for fabrication.

## Step 1 Scope: Simulation

LTspice simulations of the power-input with input protection and regulator circuits. Files are in [`Simulation/`](Simulation/).

## Step 2 Scope: Schematics

Altium Designer schematics covering input protection and the 3.3 V buck regulator, the STM32G431 microcontroller with SWD, and the L6474 motor driver with a TLE5012B angle sensor. The PDF is in [`Schematics/`](Schematics/).

## References

Manufacturer's datasheet are considered for application circuits. Individual components' references are provided in their respective steps.