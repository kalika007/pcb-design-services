# IV Flow v3 Lite

A low-cost, battery-powered drop counter: an infrared emitter and phototransistor watch a drip chamber, an ESP32-C3 module counts the drops and shows the result on an OLED display, and a USB-C port charges a single Li-ion cell. Not a medical device.

| | |
|---|---|
| Layers | **2** copper layers, 1.6 mm |
| Size | **35 x 75 mm**, rounded corners |
| Assembly | All surface-mount parts on the **back** (suited to one-sided assembly), display, button and LEDs on the front |
| Parts | 77 footprints; wireless module, op-amp detector stage, charger, regulator, USB-C, ESD protection |
| Parts sources | LCSC (assembly parts), Indian distributors for hand-fitted parts |
| Tools | KiCad; ngspice scripts for the detector stage |

## Positioning before layout

Before any routing we drew the board to scale: front (user side) and back, with the display, button, battery, antenna keep-out, charger, USB-C and buzzer placed and approved. The layout follows this drawing.

![Concept outline](images/concept-outline.png)

## The routed board

Front (display side), then back (components). The display, button, LEDs and buzzer are hand-fitted parts and are not drawn in these renders.

![Front](images/render-top.png)
![Back](images/render-bottom.png)

## Schematic (sample)

[Full schematic, PDF](schematic/iv-flow-v3-lite-schematic.pdf). Four blocks: power and charging, wireless microcontroller, user interface, and the optical drop detector.

![Schematic](schematic/preview.png)

## Checks (design files)

- **DRC (KiCad 10, run 7 Dec 2026): 0 errors, 0 unconnected items.** 8 warnings: 5 silkscreen close to the board edge, 3 library-footprint copies that differ from the stock library.
- The schematic and layout connections match (netlist comparison), per the project record of 19 Nov 2026.
- A manufacturability review against the assembler's published limits was run on the design files (report available on request).

## Status

Design complete and checked in the files. **The board has not been built or bench-tested**; this is a design example.
