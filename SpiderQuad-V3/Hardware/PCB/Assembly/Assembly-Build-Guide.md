# Spider Quad V3.0 | Assembly B | Wireless prototype build guide

For the classic 5 V ATmega328P Nano with Mini-USB, twelve SG90 servos and the pictured HW-237 nRF24L01+ PA/LNA module. There are no chassis holes. The carrier measures 90 x 45 mm. An ESP32 DevKit would need its own layout and different firmware.

**Order status — check the physical stack first.** The CAD checks and plotted connections passed. The assembled height, antenna sweep, fit of actual parts, radio range, servo peak current and temperature have not been measured. Build and test one prototype before a larger run.

## Assembly B supersedes the original V3 parts list

Use this BOM, schematic and build guide with the existing V3.0 bare PCB. C10 changes from 100 uF to **10 uF**. The PCB footprint, drills, prints and copper are unchanged. Fit Panasonic EEU-FR1H100, 10 uF 50 V, diameter 5 mm, length 11 mm, pitch 2 mm. Its voltage rating is a component rating. J15 remains 3.3 V.

[Microchip MCP1825S datasheet, section 4.3](https://ww1.microchip.com/downloads/aemDocuments/documents/APID/ProductDocuments/DataSheets/MCP1825-Family-Data-Sheet-DS20002056.pdf) recommends a maximum 22 uF output capacitor and at most 1 ohm ESR for an electrolytic. C9, C10 and C11 now total 14.8 uF nominal on the carrier, 17.76 uF with all three at +20%. The plug-in radio adds its own unknown capacitance. Check its input capacitance and scope the rail at startup and during radio bursts. Avoid adding extra bulk capacitance. [Panasonic C10 specifications](https://industrial.panasonic.com/ww/products/pt/aluminum-cap-lead/models/EEUFR1H100).

## Check fit before ordering

1. Print SpiderQuad_V3_Stack_Check.pdf on A4 at 100%. Verify the 50 mm bar. Print Fit_1to1.pdf at actual size for the detailed pad artwork. Check the Nano socket, USB shell, servo plugs, fuse, XT30 and JST against the drawings.
2. Lay the module component side up over J15. Align the eight pins with the SMA facing left and the square GND pin at the bottom right. With the antenna tilted vertically, check the entire elbow, body and connector against all four edges. The socket centre is 73.77 mm from the left and 28.01 mm from the top. Include the plug on J2 and any enclosure walls. There is 5.88 mm between the header centre and the start of the J2 courtyard on the right where the two overlap in plan. The nominal Nano USB footprint has just 0.45 mm to the left edge. Verify the actual connector shell. The illustration uses an estimated radio outline. Use your module for the decision.
3. Use a straight-through 2 x 4 female riser, 2.54 mm pitch in both directions. Confirm the tails fit the 1.0 mm finished holes and the radio pins engage fully. The KiCad male header footprint supplies the pad numbering only. **Install a raised female socket at J15.** A straight-through extension must preserve every pin. Check it with a meter.
4. Aim initially for 26 mm from the carrier top to the radio PCB underside. Increase as needed for the Nano ICSP header, metal SMA shell, capacitor cans and solder tails. Leave at least 2 mm free space between the closest surfaces and allow for flex. Measure the installed height including the vertical antenna and the space below the board for solder joints and U1. Verify the legs and cables can move freely.
5. Use an insulating tray or edge retention within the available footprint. Brace the SMA end independently so the riser never carries the antenna torque. Check access to the reset button and USB cable before fitting the brace. The socket, brace, antenna and tray are user-fitted hardware. The KiCad renders do not model the complete stack.

## Order a bare board after passing the fit check

Use only SpiderQuad_V3_Gerbers_2oz.zip in the fabricator's bare-board uploader. Select FR-4, 2 layers, 1.6 mm finished thickness, **2 oz finished copper on each side**, solder mask and legends on both sides, lead-free HASL or ENIG, tented vias and electrical testing. Verify the board house accepts its 2 oz clearances, annular rings and drill tolerances. Inspect the rectangular outline and the plated drill preview. There are 104 component holes plus 14 vias and no non-plated drills. No assembly service is specified. The optional bottom stencil file is in this source pack.

Open SpiderQuad_V3.kicad_pro with KiCad 10. BOM.csv lists the component locations and footprints. Also obtain the sockets, matching plugs, crimps, MINI fuse, support, insulated wiring, antenna and external supply hardware. Top.png and Bottom.png are partial model previews. Copper.pdf shows the two copper layers. The .d356 file is the bare-board electrical test netlist.

## Assembly and component choices

With the servo headers across the top and Mini-USB at left, fit the underside surface-mount parts first. Inspect the regulator tab and resistors under magnification. Fit the low through-hole parts, power devices and sockets next. Leave the removable boards and fuse out for the initial continuity check.

| Reference | Selection and orientation |
|---|---|
| U1 | MCP1825S-3302E/DB, fixed 3.3 V regulator, 3-pin SOT-223. Bottom. Pin 1 input, pin 2 and tab ground, pin 3 output. Verify suffix and pinout. |
| C8, C9, C11 | Bottom 0805 ceramic, X5R or X7R. 10 uF input, 4.7 uF output, 100 nF at J15. Choose parts retaining at least 1 uF on each regulator capacitor under operating bias. |
| R2/R4/R6/R8 and R3/R5/R7/R9 | Bottom 0805 1%. Even references 470 ohms series, odd references 1 kOhm to ground for CSN, MOSI, SCK and CE in that order. |
| C1, C2 | 1000 uF 16 V low-ESR radial each, 10 mm max diameter, 5 mm pitch. Prefer 16 mm or shorter if available. Check actual height. |
| C3 to C6 | 100 nF ceramic, 16 V or higher, 2.5 mm pitch, 5 x 2.5 mm body maximum. |
| C7, C10 | 47 uF 10 V radial D6.3 P2.5 and 10 uF 50 V Panasonic EEU-FR1H100 radial D5 P2, respectively. All four electrolytic capacitors have positive at left and negative stripe at right. |
| D1, D2, R1 | 1N5817 DO-41 band left at K. Red 3 mm LED cathode right on square pad. 1 kOhm axial 1/4 W. RUN shows logic voltage. |
| A1 | Two 1 x 15 female sockets, 2.54 mm pitch, 15.24 mm between rows. D12 upper left, D13 lower left, TX upper right, VIN lower right. VIN stays open. |
| J1 | AMASS XT30UPB-M vertical, 5 mm pitch. Upper pin 2 servo +5 V, lower square pin 1 GND. Verify the moulded polarity before soldering. |
| J2 | JST XH B2B-XH-A vertical, 2.50 mm pitch. Left pin 1 logic +5 V, right pin 2 GND. Check the XHP-2 mating harness with a meter. |
| F1 | Keystone 3568 holder and MINI blade fuse. Size to protect the wiring and converter under actual fault conditions. Maximum fuse marking 10 A. Never bridge it. |
| J3 to J14 | Twelve individual 1 x 3 vertical 2.54 mm male headers with gaps between columns. From the board edge inward, brown GND, red +5 V, orange signal. Verify wire colours. |
| J15 | Raised female socket as described above. The bottom-right square pad is pin 1. Verify continuity to the radio ground with power off. |

## Pin map and firmware changes

Read this table from the top of the carrier, with SMA to the left. The opposite view mirrors the pins.

| J15 left | J15 right |
|---|---|
| 8 IRQ, open | 7 MISO, Nano D12 |
| 6 MOSI, D11 via divider | 5 SCK, D13 via divider |
| 4 CSN, D10 via divider | 3 CE, A4 via divider |
| 2 RF 3.3 V | 1 GND |

| Leg | Servo channels in hip, thigh, knee order | Nano pins |
|---|---|---|
| Front left | S01, S02, S03 | D2, D3, D4 |
| Front right | S04, S05, S06 | D5, D6, D7 |
| Rear left | S07, S08, S09 | D8, D9, A0 |
| Rear right | S10, S11, S12 | A1, A2, A3 |

S01 is at the right end. S12 is at the left. Change any older sketch that uses D10 through D13 as servo outputs. Keep A4 dedicated to CE. A5 remains spare. The RF24 constructor below selects a conservative 1 MHz SPI clock for the dividers and riser. It is a configuration fragment, not tested robot firmware.

    #include <SPI.h>
    #include <RF24.h>
    const uint8_t servoPins[12] = {2,3,4,5,6,7,8,9,A0,A1,A2,A3};
    RF24 radio(A4, 10, 1000000);

In setup, preload CSN high and CE low, configure them as outputs, then call radio.begin() and check its result. Use polling. Match the transmitter settings. Start at minimum RF power with the 2.4 GHz antenna attached. Inhibit walking until valid packets arrive. On timeout stop the gait and enter a tested safe pose. Validate travel limits one joint at a time with the robot supported.

## Power and bench tests

Check the actual servo variant before applying power. [TowerPro SG90 Analog](https://towerpro.com.tw/product/sg90-analog/) specifies 4.8 V. If your servos specify only 4.8 V, use a regulated 4.8 V servo supply at J1. Use 5.0 V at J1 only for servos rated for it. Keep J2 at regulated 5.0 V. The board marking identifies the nominal J1 rail class. Never apply a higher voltage.

- Use two regulated, current-limited supplies as above with common ground and separate positive feeds. J1 serves the servos only. J2 serves the Nano through D1 and U1 powers the radio from the post-diode rail. A 1 A capable logic source is a starting choice. D1 drops some voltage. Do not raise the input voltage to compensate. Never connect a raw battery to J1 or J2.
- Size the servo converter and wiring for measured simultaneous startup and motion, including the 2000 uF bank. F1 protects only the servo branch. The 10 A marking is a fuse ceiling, not a continuous-current rating. Include upstream fusing, disconnect, reverse-polarity protection and battery-specific protection before the converters. J1 lacks reverse-polarity and overvoltage protection. Never route motor current through the Nano or USB.
- With power off, check polarity and check for shorts between each positive rail and ground after capacitors settle. Confirm the two 5 V inputs are separate. Test J2 alone with current limiting and the modules removed. Verify Nano +5V pad after D1 and measure 3.3 V from J15 pin 2 to pin 1. Stop if polarity or voltage is wrong. Fit F1 with power off. Test J1 alone and check every servo centre pin against its outer ground.
- Disconnect all power before inserting modules or servo plugs. For USB programming disconnect both external supplies and the servos. USB can energise U1 via the Nano. Remove the radio for initial programming if USB capacity is uncertain. Unplug USB for external power tests.
- With the antenna secured, verify radio communication under logic power. Then test one unloaded servo, one leg and finally all legs with support. Monitor the Nano supply, J15 voltage, servo voltage at the farthest header, current peaks, resets, lost packets and temperature at the fuse, connectors, planes and regulator. Check loss of link and emergency shutdown. Stop on overheating, droop, jitter or resets. Do not deliberately stall all twelve servos.

## Technical references

- [Classic Nano pinout](https://docs.arduino.cc/resources/pinouts/A000005-full-pinout.pdf)
- [Microchip MCP1825S product and datasheet](https://www.microchip.com/en-us/product/mcp1825s)
- [RF24 troubleshooting and PA/LNA supply notes](https://rf24.readthedocs.io/en/latest/md_COMMON__ISSUES.html)
- [Example PA/LNA module drawing](https://www.handsontec.com/dataspecs/module/NRF24L01%2BPA.pdf). The user's module photos determine J15 polarity. The dimensions in the stack illustration are assumptions for a physical check.

