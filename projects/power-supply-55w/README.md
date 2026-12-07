# 55 W mains-input LED power supply (placement stage)

An offline (mains-input) supply for LED loads: about 55 W at 36 V from a 150-280 V AC input. This project was designed to a cost-first brief using common, locally buyable parts.

| | |
|---|---|
| Layers | **2** copper layers, 1.6 mm, 1 oz |
| Size | **65 x 80 mm** |
| Parts | 84 footprints (through-hole and surface-mount, both sides) |
| Parts sources | LCSC prices; DigiKey parts only as alternates |
| Tools | KiCad 10 |

## Placement (not routed)

Parts are positioned to the agreed plan, with the mains input, transformer, bulk capacitors and output terminals placed. **The connections are not routed yet**; copper shown is partial.

![Top](images/render-top.png)

## Schematic (sample)

[Full schematic, PDF](schematic/power-supply-55w-schematic.pdf). Input protection and filter, primary power stage, isolated secondary with voltage and current feedback. Values come from calculation and simulation; the notes on the sheet state it is not bench-tested.

![Schematic](schematic/preview.png)

## Checks

KiCad confirms the board loads, the parts are where the plan puts them, and the pads match the schematic's connections (DRC is not meaningful until the board is routed). Routing, creepage review, thermal and EMC were **not done**.

## Status

Placement stage only. **Not routed, not built, not tested, no safety or EMC claim.** Mains-voltage designs need a qualified safety review before use.
