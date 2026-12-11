# Masterboard G14: Low-Voltage Interconnect Board

> Main interconnect PCB of the **Arjuna EV UGM** Formula SAE electric car (Generation 14), designed in KiCad and fabricated through PCBWay.

![Masterboard G14 3D render](images/3d-top.png)

## Overview

The Masterboard is the backbone of the car's front low-voltage (LV) box. It carries and connects four other boards:

| Board | Role |
|---|---|
| **VCU G14** | Vehicle Control Unit |
| **BSPD** | Brake System Plausibility Device (safety) |
| **SIM7600G** | Cellular telemetry module |
| **Powerstage G14** | Shutdown-circuit power stage |

It also links them to the rest of the LV system, such as the Tractive Battery Container (TBC) and the Rear Sensor Module (RSM). All off-board connections go through a single **TE Superseal 1.0, 60-position** automotive connector, chosen for its weatherproofing and reliability.

## Design highlights

- **One connector instead of four.** The G13 board used four Molex MX150 connectors, which wasted space and pins. G14 consolidates everything onto one 60-pin Superseal and uses the pins more fully.
- **Smaller board.** Width went from 18.4 cm to 17.1 cm, and length from 23 cm to 15.4 cm.
- **4-layer stack-up** to route the dense 1.0 mm-pitch connector, with traces as narrow as 0.2 mm to reach the middle pins.
- **Designed for integration.** Mounting footprints for all four boards, solder-jumper options and a BSPD jumper allow configuration changes.

## Photos

| | |
|---|---|
| ![Schematic](images/schematic.png) | ![PCB layout in EasyEDA](images/pcb-layout.png) |
| ![Bench integration](images/integration-1.jpeg) | ![Integration](images/integration-4.jpeg) |

## Lessons learned

This board is redesigned every year, so I documented what I would do differently:

1. **Plan the pinout with every subdivision first.** Late changes from other teams led to many jumper wires on the back of the board. Hand-soldered pin-to-pin fixes risk wrong connections and shorts.
2. **Use at least four layers for this connector density.** My suggested split: power on layer 1, signals on layers 2 and 3, ground on layer 4.
3. **Communication is part of the design.** Most rework came from interface misunderstandings, not from the layout itself.

## Repository contents

| Path | Contents |
|---|---|
| `hardware/` | KiCad project: schematic, PCB, project file and a STEP 3D model |
| `production/` | PCBWay fabrication exports (Gerbers, BOM, pick-and-place, IPC netlist) from two board revisions. A contact number was removed from the silkscreen Gerber for privacy; the fabricated board differs only in that text. |
| `images/` | Renders, schematic and integration photos |

## Tools

KiCad · 3D render via `kicad-cli` · EasyEDA (sponsor submission) · Autodesk Inventor (enclosure parts) · PCBWay

## My role

Sole designer: I did the schematic, PCB layout, connector pin assignment, fabrication files and logbook as a member of the Safety System subdivision of Electronics & Control at Arjuna EV UGM. The names on the board's silkscreen are a commemoration of my Safety System 14th Gen teammates, who are credited there.
