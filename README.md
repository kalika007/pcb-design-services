# PCB design service

**Schematic, layout, BOM and manufacturing files for your electronics product, designed in KiCad and checked before they reach you.**
Based in India. Working with startups, manufacturers and individual makers worldwide. Pricing in INR or USD.

**Contact:** kumarkalika007@gmail.com. Send a short description of your product and I will reply with questions and a scope.

---

## What you receive

| Deliverable | Detail |
|---|---|
| Schematic | KiCad project and PDF, with a plain-language explanation of every block |
| PCB layout | 1, 2, 4 or 6 layers, sized to your enclosure and positioned to your mechanical drawing |
| Manufacturing files | Gerbers, drill files, pick-and-place file and assembly drawings, ready for the fabricator you choose |
| BOM | Part numbers with ratings and sources: **LCSC, Mouser and DigiKey**, with alternates where stock is low |
| Checks | ERC and DRC reports from KiCad, a manufacturability (DFM) review against your fabricator's published limits |
| Simulation | ngspice simulation files of the critical circuits (power, filters, sensing), with the results explained |
| Documentation | Design notes and decision log, so a second engineer or an auditor can follow the choices |
| Firmware (optional) | Firmware for the same board, so hardware and software come from one person |

Every figure we quote in a deliverable is labelled as read from a datasheet, calculated, simulated, or an estimate that is not yet checked.

## How a project runs

1. **Brief.** Your function, size, power source, volume and budget.
2. **Architecture and positioning.** Before any routing, we agree a to-scale drawing of the board outline and where the connectors, display, buttons and large parts go. You approve it first (example in the IV Flow project below).
3. **Schematic and parts.** Parts are chosen against stock, price and ratings, then checked.
4. **Layout.** Routed and checked in KiCad.
5. **Review.** DRC, DFM and your sign-off.
6. **Hand-over.** Files, BOM and notes.

## What we can build

- **Layers:** 1, 2, 4 and 6 layers.
- **Fine-pitch and high-density:** via-in-pad fan-out of a 0.4 mm pitch chip-scale package onto a 6-layer board (see the AS7058 project).
- **Power:** battery chargers and regulators, and mains-input supplies.
- **Signal and sensing:** low-noise analogue front-ends, optical sensing, microcontroller and wireless modules.

## Projects shown here

| Project | Layers | Size | What it shows |
|---|---|---|---|
| [IV Flow v3 Lite](projects/iv-flow-v3-lite/) | 2 | 35 x 75 mm | Battery-powered, Wi-Fi/Bluetooth optical sensor with display and USB-C charging. Layout planned from a to-scale concept. |
| [AS7058 adaptor module](projects/as7058-adaptor/) | 6 | 21.7 x 20.5 mm | 0.4 mm pitch chip-scale package fanned out to 42 castellated pins. Delivered as a 12-up panel. |
| [55 W mains power supply](projects/power-supply-55w/) | 2 | 65 x 80 mm | Offline LED supply. Placement stage shown, routing not done. |

Schematics are not published here. They are shared with clients under agreement.

## Tools

KiCad for schematic and layout, ngspice for simulation, KiCad's own DRC/ERC for checks. Sourcing from LCSC, Mouser and DigiKey.

## Status of the examples

These projects are our own design work. Each project page states what has been checked in the design files and whether the board has been built. **Nothing here claims bench testing or certification unless the project page says so.**
