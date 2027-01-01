# Wireless Quadruped Spider Robot — Spider Quad V3.0

An Arduino Nano–based wireless quadruped robot platform using 12 SG90-class servo channels and an nRF24L01+ PA/LNA radio module. This repository contains the custom carrier PCB design, manufacturing outputs, bill of materials, assembly guidance and verification records.

> **Project status: PCB design package / prototype pending.** Digital KiCad checks are documented in `Hardware/PCB/Reports/Checks.txt`. Physical fit, powered bench testing, radio performance, servo-current margin and thermal performance have not yet been validated. Do not treat the design as a production-tested board.

## Hardware overview

| Item | Design specification |
|---|---|
| Controller footprint | Classic 5 V ATmega328P Arduino Nano, Mini-USB style |
| Servo outputs | 12 channels, arranged as 4 legs × 3 joints |
| Radio interface | 2×4 socket for HW-237-style nRF24L01+ PA/LNA module |
| PCB dimensions | 90 × 45 mm |
| PCB stack-up | 2-layer FR-4 design; fabrication package intended for 2 oz copper on each side |
| CAD | KiCad 10 project files |

The PCB guide specifies **two separate regulated supply rails with a common ground**: one for the servo branch and one for logic. A 2S battery pack, where used by the robot, must feed appropriately rated regulated converters and protection; never connect a raw battery pack directly to the PCB's 5 V inputs. Confirm the actual servo voltage rating and converter current capability before powering the assembly.

## Repository layout

```text
Hardware/PCB/KiCad/       KiCad schematic, PCB and project files
Hardware/PCB/Gerbers/     Gerber layers, plated drill and optional stencil
Hardware/PCB/Assembly/    BOM and assembly/build guide
Hardware/PCB/Reports/     ERC, DRC, drill and electrical-test records
Documentation/            Schematic, copper and 1:1 fit/stack PDFs
Images/                   PCB top and bottom previews
```

## Design verification

The supplied verification record reports zero configured ERC and DRC errors/warnings and zero unconnected pads. It also documents 127 schematic pins checked, including 11 intentional opens, and 118 plated drill hits. These are **digital design checks**, not proof of manufacturing quality or working hardware. Review the full record and reports in `Hardware/PCB/Reports/`.

## Before fabrication

1. Print `Documentation/Fit_1to1.pdf` and `Documentation/SpiderQuad_V3_Stack_Check.pdf` at 100% and check the actual Nano, radio module, antenna elbow, riser, connectors and enclosure clearances.
2. Upload `Hardware/PCB/Gerbers/SpiderQuad_V3_Gerbers_2oz.zip` to the board manufacturer's preview. Confirm 2 layers, 1.6 mm finished thickness, 2 oz finished copper on both sides, outline, plated drills, clearances and annular rings are accepted.
3. Confirm the manufacturer's preview and electrical test before ordering one prototype.
4. Bench-test both regulated rails separately with current limiting. Verify polarity, voltage, common ground, connector temperatures, servo peak current, radio startup and loss-of-link behaviour before fitting all servos.

The project documentation explicitly states that physical fit and powered/operational tests have not been run yet. Prototype testing is required before a batch order.

## Pin mapping

The assembly guide includes the detailed Nano pin assignment, radio socket pinout, servo channel order, component selections and bring-up procedure. Read `Hardware/PCB/Assembly/Assembly-Build-Guide.md` before assembly.

## Design files and use

The KiCad files are in `Hardware/PCB/KiCad/`. Open `SpiderQuad_V3.kicad_pro` using KiCad 10 or a compatible newer version. Fabrication layers and the plated drill file are in `Hardware/PCB/Gerbers/`.

No license has been assigned to this repository yet. All rights and reuse permissions remain unspecified until a license is added.
