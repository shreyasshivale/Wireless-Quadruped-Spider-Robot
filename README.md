# Wireless Quadruped Spider Robot — Spider Quad V3.0

<p align="center">
  <img src="SpiderQuad-V3/Images/Project-Cover.png" alt="Spider Quad V3.0 wireless quadruped robot project cover" width="100%">
</p>

<p align="center">
  <strong>Custom 2-layer controller PCB for a 12-servo wireless quadruped robot.</strong><br>
  Arduino Nano · nRF24L01+ PA/LNA · 12 servo channels
</p>

> **Project status: PCB design package / prototype pending.** Digital KiCad checks are documented in `SpiderQuad-V3/Hardware/PCB/Reports/Checks.txt`. Physical fit, powered bench testing, radio performance, servo-current margin and thermal performance have not yet been validated. The cover image is a concept/illustrative project graphic, not a photograph of a completed tested robot.

## Hardware specifications

| Subsystem | Specification |
|---|---|
| Main controller | Classic 5 V ATmega328P Arduino Nano, Mini-USB style |
| Robot configuration | 4 legs × 3 joints (12 degrees of freedom) |
| Servo outputs | 12 SG90-class servo channels |
| Wireless link | nRF24L01+ PA/LNA module |
| Radio connector | 2×4 socket for HW-237-style module |
| Battery configuration | 2 × 3.7 V, 2000 mAh Li-ion cells in series (2S) |
| Battery pack voltage | 7.4 V nominal; 8.4 V fully charged |
| Power architecture | Separate regulated 5 V servo and logic rails with common ground |
| PCB dimensions | 90 × 45 mm |
| PCB construction | 2-layer FR-4; fabrication package intended for 2 oz copper on both sides |
| CAD software | KiCad 10 |

**Power note:** The 2S battery pack must feed appropriately rated regulated converters and protection. Never connect the raw battery pack directly to the PCB's 5 V inputs. Confirm the actual servo voltage rating and converter current capability before powering the assembly. The servo supply must be sized for peak/stall current, not just average current.

## PCB preview

| Top side | Bottom side |
|---|---|
| ![PCB top view](SpiderQuad-V3/Images/PCB-Top.png) | ![PCB bottom view](SpiderQuad-V3/Images/PCB-Bottom.png) |

## Repository layout

```text
SpiderQuad-V3/
├── Hardware/PCB/KiCad/       KiCad schematic, PCB and project files
├── Hardware/PCB/Gerbers/     Gerber layers, plated drill and fabrication ZIP
├── Hardware/PCB/Assembly/    BOM and assembly/build guide
├── Hardware/PCB/Reports/     ERC, DRC, drill and verification records
├── Documentation/            Schematic, copper and 1:1 fit/stack PDFs
└── Images/                   Project cover and PCB previews
```

## Design verification

The supplied verification record reports zero configured ERC and DRC errors/warnings and zero unconnected pads. It also documents 127 schematic pins checked, including 11 intentional opens, and 118 plated drill hits. These are **digital design checks**, not proof of manufacturing quality or working hardware. Review the full record and reports in `SpiderQuad-V3/Hardware/PCB/Reports/`.

## Before fabrication

1. Print `SpiderQuad-V3/Documentation/Fit_1to1.pdf` and `SpiderQuad-V3/Documentation/SpiderQuad_V3_Stack_Check.pdf` at 100% and check the actual Nano, radio module, antenna elbow, riser, connectors and enclosure clearances.
2. Upload `SpiderQuad-V3/Hardware/PCB/Gerbers/SpiderQuad_V3_Gerbers_2oz.zip` to the board manufacturer's preview. Confirm 2 layers, 1.6 mm finished thickness, 2 oz finished copper on both sides, outline, plated drills, clearances and annular rings are accepted.
3. Confirm the manufacturer's preview and electrical test before ordering one prototype.
4. Bench-test both regulated rails separately with current limiting. Verify polarity, voltage, common ground, connector temperatures, servo peak current, radio startup and loss-of-link behaviour before fitting all servos.

Physical fit and powered/operational tests have not yet been run. Prototype testing is required before a batch order.

## Pin mapping and assembly

The assembly guide includes the detailed Nano pin assignment, radio socket pinout, servo channel order, component selections and bring-up procedure. Read `SpiderQuad-V3/Hardware/PCB/Assembly/Assembly-Build-Guide.md` before assembly.

## Design files and use

The KiCad files are in `SpiderQuad-V3/Hardware/PCB/KiCad/`. Open `SpiderQuad_V3.kicad_pro` using KiCad 10 or a compatible newer version. Fabrication layers and the plated drill file are in `SpiderQuad-V3/Hardware/PCB/Gerbers/`.

No license has been assigned to this repository yet. All rights and reuse permissions remain unspecified until a license is added.
