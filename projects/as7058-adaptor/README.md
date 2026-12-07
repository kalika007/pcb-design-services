# AS7058 adaptor module

Fan-out of a **0.4 mm pitch, 42-ball chip-scale package** (ams OSRAM AS7058 biosensor front-end) onto a small 6-layer module with **42 castellated edge pins**. It solders onto any carrier board like a wireless module, so the carrier board can stay a simple, cheap board.

| | |
|---|---|
| Layers | **6** (top, four inner, bottom), 1.6 mm, ENIG finish |
| Size | **21.7 x 20.5 mm** |
| Edge pins | 42 plated half-holes, 1.27 mm pitch, one per ball |
| Escape | The 22 outer balls route out on the top layer with no via. The 14 middle-ring balls use laser vias in the pad to the second layer. The inner 2 x 3 block uses through-hole vias in the pad, 0.15 mm drill. |
| Panel | 12 modules per 81.5 x 100 mm panel, mouse-bite tabs, no V-cut (not allowed on castellated edges) |
| Parts | The chip plus 6 decoupling capacitors, all on the top; the bottom is a solid ground plane |
| Tools | KiCad 10 |

## Module

Top, then bottom.

![Top](images/module-top.png)
![Bottom](images/module-bottom.png)

## Panel

![Panel](images/panel-top.png)

## Checks (design files)

- **KiCad DRC (24 Nov 2026): 0 violations, 0 unconnected pads**, on the module and on the panel.
- Design rules follow the published capabilities of a named fabricator; each figure is recorded with where it came from.

## Open points before ordering

These need the manufacturer's engineering confirmation. We list them rather than assume they work:

- A 0.15 mm through-via in a 1.6 mm board (aspect ratio 10.7 : 1).
- Spacing between via pads in the dense inner block.
- Castellated edges combined with fine-via construction.

## Status

Design files and panel complete and checked. **Not yet manufactured or tested.**
