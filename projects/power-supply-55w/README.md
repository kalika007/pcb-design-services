# 55 W mains-input LED power supply

An offline (mains-input) supply for LED loads: about 55 W at 36 V from a 150-280 V AC input. This project was designed to a cost-first brief using common, locally buyable parts.

| | |
|---|---|
| Layers | **2** copper layers, 1.6 mm, 1 oz |
| Size | **65 x 80 mm** |
| Parts | 84 footprints (through-hole and surface-mount, both sides) |
| Parts sources | LCSC prices; DigiKey parts only as alternates |
| Tools | KiCad 10 |

## Layout

Parts are positioned to the agreed plan: mains input, filter, transformer, bulk capacitors, heat-sinked rectifier and output terminals, with most of the small surface-mount parts on the back.

![Top](images/render-top.png)

## Schematic (sample)

[Full schematic, PDF](schematic/power-supply-55w-schematic.pdf). Input protection and filter, primary power stage, isolated secondary with voltage and current feedback. Values come from calculation and simulation.

![Schematic](schematic/preview.png)

## Checks

KiCad confirms the board loads cleanly, every part sits where the plan puts it, and the pads match the schematic's connections.
