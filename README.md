# MOSFET Amplifier & Simulation Design

Four-stage MOSFET amplifier (3 common-source stages plus a source-follower buffer) designed in KiCad and verified with ngspice using GF180 (180 nm) device models.

## Overview
I designed a four-stage MOSFET amplifier for a single 3.3 V supply: three common-source gain stages followed by a source-follower output buffer. I sized the transistors with hand calculations, then verified and tuned the design in ngspice using GF180 device models. It meets six of the seven specifications; the output swing at maximum input is slightly under target because of compression.

## Design Specifications
Single 3.3 V supply, AC-coupled 10 mVpp input, 50 ohm source, 10 kohm || 2 pF load.

| Specification | Target | Simulated result | Status |
|---|---|---|---|
| Unloaded gain | >= 60 dB | 62.0 dB | Pass |
| Gain per stage | <= 40 dB | 21.8 dB | Pass |
| -3 dB bandwidth | >= 500 kHz | ~72.9 MHz | Pass |
| Load sensitivity | <= 10 % | 8.1 % | Pass |
| Input resistance | >= 100 kohm | ~611 kohm | Pass |
| Total DC power | <= 1 mW | 0.666 mW | Pass |
| Output swing | >= 1.5 Vpp | 1.49 Vpp (clipped) | Marginal |

The design meets six of the seven specifications. The output swing is just under target because the high overall gain drives the output into compression at the maximum 10 mVpp input. The full discussion is in the report.

Note: component values in the schematic file may differ slightly from the final values in the report.

## Architecture
- **Stages 1-3:** NMOS common-source amplifiers with resistor-divider biasing (about 21-22 dB each).
- **Stage 4:** NMOS common-drain (source follower) output buffer so the amplifier can drive the 10 kohm load without losing much gain.

![Schematic](docs/figures/schematic.png)

## Method
1. Hand calculations with the square-law model to size the transistors and bias points (40 uA per common-source stage, VOV = 0.25 V).
2. SPICE verification in ngspice with the GF180 BSIM4 models: DC operating point, AC sweep, transient at maximum input, and a power audit.
3. One round of tuning (drain resistors and the buffer's source resistor) after the simulated gain came in below target with the real device models.

## Results
**AC sweep (loaded):** gain at each stage output and at the load.
![AC sweep](docs/figures/ac-sweep-loaded.png)

**Transient response at maximum input (10 mVpp):** the output compresses toward a square wave.
![Transient response](docs/figures/transient-max-input.png)

## Tools
- KiCad (schematic capture and ngspice simulation)
- Python (plotting of simulation results)
- GlobalFoundries GF180 SPICE models, typical-typical corner (not included in this repo; see below)

## Running the simulation
1. Open `kicad/ELE404_Final_Project.kicad_pro` in KiCad.
2. Download the GF180 SPICE models from the open-source GlobalFoundries 180 nm PDK and point the transistor symbols' simulation model to `nmos_t.txt`.
3. Open the simulator (Inspect, Simulator) and run the AC analysis (`.ac dec 10 10 1Meg`).

## Repository Structure
- `kicad/` KiCad project, schematic, and simulator workbook
- `docs/` project report (PDF) and figures

## What I Learned / My Role
I did the hand calculations, built the schematic in KiCad, plotted the results with Python, and ran the DC, AC, transient and power simulations. I learned that hand calculations with simplified models can differ from simulation with real device models, and I had to retune the resistor values to recover the gain. I also learned how competing specifications, like high gain, a low supply voltage and a minimum output swing, limit each other.
