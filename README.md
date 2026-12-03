# Lead Compensator: Design to PCB

Design, simulation and hardware implementation of a lead compensator for a second-order plant, built with op-amps on a single-layer PCB and verified on the oscilloscope. Control systems course project by Elif Deniz Yılmaz and Ümmühan Elif Şan, November–December 2026.

![Board under test](docs/board.jpg)

## Problem

Plant:

```
G(s) = 4 / (s(s + 4))
```

With gain adjustment alone the closed loop cannot be both fast and well damped. The target was **ζ = 0.5 (16.3 % overshoot)** and **settling time T_s = 1 s**.

## Design

The compensator zero cancels the plant pole at s = −4; the pole and gain follow from matching the desired characteristic polynomial s² + 8s + 64:

```
Gc(s) = 16 (s + 4) / (s + 8)        →   closed-loop poles at  s = −4 ± j6.93
```

| | Root locus |
|---|---|
| Uncompensated | ![](docs/root_locus_uncompensated.jpg) |
| Compensated | ![](docs/root_locus_compensated.jpg) |

## Verification at four levels

**1. MATLAB/Simulink** (`simulink/lead_project.slx`): both loops side by side.

![Simulink step responses](docs/step_response_simulink.jpg)

**2. Op-amp circuit in LTspice** (`ltspice/lead_compensator.asc`): every block is one op-amp stage: a difference amplifier for the error, a gain stage and a lead stage for the compensator, an integrator and a first-order stage for the plant. ±15 V supplies, 0.5 V pulse input, step parameters taken with `.meas`.

![Op-amp circuit](docs/opamp_circuit_ltspice.jpg)
![LTspice step response](docs/ltspice_step_response.jpg)

**3. PCB** (`pcb/`, Autodesk Fusion; Gerber files in `pcb/gerber/`):

- Single layer, 160 × 87.3 mm, ground pour on the bottom copper, four wire jumpers for the connections that could not be routed on one layer
- TL081 single op-amps in DIP-8 sockets, so routing stays on one layer and a faulty op-amp can be swapped without soldering
- 1N4007 reverse-polarity diode and 10 µF decoupling capacitor on each supply rail
- Screw terminals for supply and input, test points for r, y₁, y₂ and GND
- 0.61 mm tracks, 0.51 mm minimum clearance

| Board (rendered from the Gerber files) | Layout in Fusion |
|---|---|
| ![PCB render](docs/pcb_render.png) | ![PCB layout](docs/pcb_layout.jpg) |

Full schematic of both loops, power input and test points:

![Schematic](docs/schematic.png)

**4. Measurement** on a Rigol DS1072CA, ±15 V supply, 0.5 V square wave with a 10 s period as the step input.

| Uncompensated (yellow: y₂, blue: r) | Lead (yellow: r, blue: y₁) |
|---|---|
| ![](docs/scope_uncompensated.jpg) | ![](docs/scope_compensated.jpg) |

Both outputs together (yellow: y₂, blue: y₁). The lead loop rises much faster and overshoots by about 17 %; the uncompensated loop rises slowly without overshoot:

![Oscilloscope: both loops](docs/scope_both_loops.jpg)

## Results

| | Parameter | Theory | MATLAB | LTspice | Measured |
|---|---|---|---|---|---|
| Uncompensated | %OS | 0 | 0 | 0 | 0.1 |
| | T_r (s) | 1.679 | 1.679 | 1.679 | 1.68 |
| | T_s (s) | 2.92 | 2.917 | 2.918 | ≈ 3.0 |
| Lead | %OS | 16.3 | 16.29 | 16.30 | 17.4 |
| | T_r (s) | 0.205 | 0.205 | 0.205 | 0.22 |
| | T_p (s) | 0.453 | 0.449 | 0.454 | ≈ 0.5 |
| | T_s (s) | 1.00 | 1.0095 | 1.010 | ≈ 1.1 |
| | e_ss (%) | 0 | 0 | 0 | 0.6 |

The lead compensator made the measured rise time about **7.6× shorter** and the settling time about **3× shorter**, with near-zero steady-state error. The measured overshoot (17.4 % vs 16.3 %) is slightly higher, mainly because of the 1 µF capacitor tolerances: the compensator zero no longer cancels the plant pole exactly, which lowers the damping a little. Settling times were read from the 1 s/div grid, so they carry about ±0.2 s uncertainty.

Hardware resistor values are the nearest standard values, so they differ slightly from the ideal values in the LTspice file.

## Repository

```
simulink/   Simulink model of both loops (MATLAB R2025b)
ltspice/    Op-amp circuit simulation
pcb/        Fusion schematic (.fsch) and board (.fbrd), Gerber files
docs/       Figures
```

## References

- N. S. Nise, *Control Systems Engineering*, Wiley
- K. Ogata, *Modern Control Engineering*, Pearson
