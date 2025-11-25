Astable LED Blinker (Day 1 Project)

This is my first electronics + PCB project: a simple astable multivibrator that blinks two LEDs alternately using BC547 transistors.

I designed, simulated, and PCB-routed this project as a beginner, so the PCB may have some mistakes — but it helped me understand timing, oscillation, and PCB workflow.

Folder Structure

ASTABLE_LED_BLINKER/
|
├── reference.png
│    
|
├── NIMultisim/
│   ├── circuit1.png
│   ├── circuit2.png
│   └── oscilloscope.png
|
├── EasyEDA/
│   ├── schematic.png
│   ├── pcb.png
│   ├── 3d.png
│   └── Gerber_aastable-blinker_PCB.zip
|
└── README.md

How the Circuit Works

Two identical stages charge and discharge capacitors alternately:

- When Q1 turns ON, LED1 glows and C2 charges.
- When Q2 turns ON, LED2 glows and C1 charges.
- This switching repeats, creating blinking.

Blink Time Formula

T ≈ 0.7 × R × C

With R = 47kΩ, C = 10µF:

T ≈ 0.7 × 47000 × 0.00001 ≈ 0.33 seconds per LED
Full cycle ≈ ~0.66 seconds

Blink rate confirmed in Multisim oscilloscope.

NI MULTISIM SIMULATION

Circuit 1 – LED2 ON
(NIMultisim/circuit1.png)

Circuit 2 – LED1 ON
(NIMultisim/circuit2.png)

Oscilloscope Output
(NIMultisim/oscilloscope.png)

The scope shows a square-wave switching pattern with ~0.6–0.7s period.

EasyEDA Design

Schematic
(EasyEDA/schematic.png)

PCB Layout (2-Layer)
(EasyEDA/pcb.png)

3D View
(EasyEDA/3d.png)

Gerber Files
Gerbers for PCB fabrication are available here:
EasyEDA/gerber/Gerber_aastable-blinker_PCB.zip

This is a 2-layer PCB designed in EasyEDA.


Note:
This PCB has minor beginner-level routing/clearance mistakes. It is a learning design, not a production-grade board.

Reference Circuit

This project was inspired by an online astable circuit.


What I Learned

- RC timing controls blink speed
- Transistor switching behavior
- Waveform analysis in Multisim
- PCB routing basics
- 2-layer PCB workflow
- DRC/clearance mistakes to avoid

Future Improvements

- Cleaner routing
- Better power trace widths
- Add ground plane
- Add polarity labels
- Use optimized R & C values

License
Free to use, modify, and learn from.

## 👤 Author
**Pranav85g**
GitHub: https://github.com/Pranav85g

