# PCB design service

**Schematic, PCB layout, BOM and manufacturing files for your electronics product, designed in KiCad, with ERC/DRC and manufacturability checks run before hand-over.**
I am an independent designer based in India, open to clients worldwide.

**Contact:** kumarkalika007@gmail.com. Send a short description of your product (what it does, size, power source, quantity, budget). I reply with questions and a scoped quote.

---

## Projects shown here

Ordered by how much of the design is finished. "Built" means a physical board was manufactured and tested.

| Project | Layers | Size | What it shows | Design status | Built? |
|---|---|---|---|---|---|
| [AS7058 adaptor module](projects/as7058-adaptor/) | 6 | 21.7 x 20.5 mm | A 0.4 mm pitch chip-scale package fanned out to 42 castellated pins; 12-up panel | Layout and panel complete, DRC clean; fabricator confirmation of fine vias pending | No |
| [IV Flow v3 Lite](projects/iv-flow-v3-lite/) | 2 | 35 x 75 mm | Battery-powered Wi-Fi/Bluetooth optical drip counter with display and USB-C charging; layout planned from a to-scale drawing | Layout complete, DRC 0 errors | No |
| [55 W mains power supply](projects/power-supply-55w/) | 2 | 65 x 80 mm | Offline LED supply, parts placement | **Work in progress:** placed, not routed | No |

These are my own design examples. No client references are listed yet. Sample schematics are included for the IV Flow and the 55 W supply (see each project page).

## What you receive

| Deliverable | Detail |
|---|---|
| Schematic | KiCad project and PDF, with a plain-language explanation of each block |
| PCB layout | Sized to your enclosure; positions agreed on a to-scale drawing before routing |
| Manufacturing files | Gerbers, drill files, pick-and-place file, ready for the fabricator you choose |
| BOM | Part numbers with ratings and sources: **LCSC, Mouser and DigiKey**, with alternates where stock is low |
| Checks | KiCad ERC (schematic) and DRC (layout) reports; a manufacturability (DFM) review against your fabricator's published limits |
| Simulation | ngspice simulation of critical circuits (power, filters, sensing); results explained |
| Notes | Design notes recording why each choice was made |
| Firmware (on request) | Firmware for the same board; no firmware example is shown here yet |

Every figure in a deliverable is labelled as read from a datasheet, calculated, simulated, or an estimate not yet checked.

## Layers and complexity

- **Shown above:** 2-layer and 6-layer boards.
- **Offered, not yet shown:** 1-layer and 4-layer boards.
- **Fine-pitch design:** via-in-pad escape of a 0.4 mm pitch package on 6 layers (design stage; fabricator confirmation pending, see the project page).
- **Mains-input supplies:** placement stage only so far. Any mains design needs a qualified safety review before use.

## How a project runs

1. **Brief:** function, size, power source, volume, budget.
2. **Positioning:** before routing, we agree a to-scale drawing of the outline and where connectors, display, buttons and large parts go. You approve it first.
3. **Schematic and parts:** parts chosen against stock, price and ratings, then checked.
4. **Layout:** routed and checked in KiCad.
5. **Review:** DRC, DFM and your sign-off.
6. **Hand-over:** files, BOM and notes.

Pricing and turnaround are quoted per project after the brief.

## What I do not do

- No certification (EMC, safety, medical) and no bench testing, unless agreed separately.
- Manufacturing and board ordering only if arranged; the default deliverable is the design files.

## Glossary

- **Via-in-pad:** a tiny plated hole placed directly in a component pad, used when pins are too close together to route out.
- **Castellated pins:** half-holes along a board edge, so a small module solders onto a bigger board.
- **ERC / DRC:** automatic rule checks on the schematic (electrical) and on the layout (copper spacing and size).
- **DFM:** design for manufacturability: will the factory be able to make this board as drawn.
- **ENIG:** a flat gold surface finish used for fine-pitch parts.

## Tools

KiCad (schematic, layout, DRC/ERC), ngspice (simulation), sourcing from LCSC, Mouser and DigiKey.
