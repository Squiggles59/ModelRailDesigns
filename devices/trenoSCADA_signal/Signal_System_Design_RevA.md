# Model Railway Signal System
## Design and Manufacturing Development Record — Rev A

**Date:** 27 December 2026  
**Status:** Concept and prototype development; not a released manufacturing specification  
**Projects:** `MB_Signal_Base`, `Signal_H3`

## 1. Purpose and design philosophy

Develop a standard intelligent Modbus signal base supporting interchangeable passive model railway signal heads. Keep the visible assembly small, realistic, inexpensive and straightforward to manufacture in batches. Record the initial design decisions and manufacturing ideas before prototype work changes them.

The first head is a conventional three-aspect signal (red, yellow and green). More complex heads are anticipated. The electronics should remain accessible beneath the layout while the signal assembly can be removed from above.

## 2. Evolution of the concept

The August 2026 concept placed an STM32C011-class MCU, RS485 transceiver and LED drive electronics on the signal head. A four-contact edge connector carried +5 V, GND, RS485 A and RS485 B. The brass mast was originally proposed as the ground conductor, with three insulated Kynar wires inside it.

The revised architecture moves the intelligence into the base below the layout. The head is passive, containing LEDs and their current-limiting resistors. This simplifies the head PCB, reduces visible electronics and allows a standard base to support several head types.

Earlier documentation and design material:

- `Model_Rail_Intelligent_Signal_Interface_Concept.docx`, Rev A, 31 August 2026.
- Kyocera AVX drawing `00-9159-0XX-65X-906S`, Rev D.
- Existing local design directory: `/home/neil/model_rail_designs/devices/Smart_Signal` (contents to be reviewed before base design).

The earlier concept remains a historical reference, not the current electrical interface specification.

## 3. KiCad project migration

Original project: `~/kicad_projects/MB_Signal`.

The original project was renamed to `MB_Signal_Base` and the three core design files copied into a new `Signal_H3` project. Internal PCB `sheetfile`, schematic `project` and project-file `filename` references were updated to match each new name. Existing UUIDs and schematic-to-PCB associations were retained. The old backup directory was retained with the base; cache and local preferences were discarded. The head did not inherit old backups or fabrication outputs.

```
~/kicad_projects/
    MB_Signal_Base/
        MB_Signal_Base.kicad_pro
        MB_Signal_Base.kicad_sch
        MB_Signal_Base.kicad_pcb
    Signal_H3/
        Signal_H3.kicad_pro
        Signal_H3.kicad_sch
        Signal_H3.kicad_pcb
```

Both projects appeared satisfactory following migration. The head is being simplified from the original PCB; the base will require a new PCB layout. Check ERC, DRC, library references and F8 schematic/PCB synchronisation before manufacturing. The previously encountered remnant library has not been independently verified as resolved.

## 4. Intelligent base and universal interface

### 4.1 Network and electronics

Retain the Modbus RTU/half-duplex RS485 architecture, with a nominal 5 V supply. The previous design used an STM32C011F4U6, TPT481L1 RS485 transceiver and TLV70033 regulator; these are starting points for review, not a frozen base BOM. The earlier design contemplated USART2 at 19200 baud. Addressing, register map, output behaviour, protection, termination and firmware must be finalised for the revised architecture.

The earlier T-board concept used a Phoenix Contact `1985250` eight-position 3.5 mm push-in terminal, with separate incoming and outgoing connections for +5 V, GND, A and B. Corresponding terminals were linked by copper. A PTC protected the spur; the earlier approximately 50 mA target must be reassessed for the intelligent base. Confirm the network connector against the more recent Smart_Signal design and railway wiring standards.

### 4.2 Plug-in connector

Kyocera AVX 9159-650 series top-entry, double-sided offset card-edge socket. The original four-contact candidate was `009159004651906`. The current preferred starting point is the eight-contact version `009159008651906` (00-9159-008-651-906), subject to checking the previous design files.

| Contacts | Candidate MPN | Mating paddle width (drawing dimension D) |
|---:|---|---:|
| 4 | 009159004651906 | 4.8 mm |
| 6 | 009159006651906 | 6.8 mm |
| 8 | 009159008651906 | 8.8 mm |
| 10 | 009159010651906 | 10.8 mm |
| 12 | 009159012651906 | 12.8 mm |

The eight-contact version has a nominal 11 mm housing width. Contacts have 2 mm pitch per face and 1 mm offset between faces. The mating paddle is 1.6 mm finished thickness including copper/plating; the drawing recommends gold-over-nickel contacts and a 0.4 mm × 60° mating-edge chamfer. Verify fabrication tolerances and finish with the PCB supplier.

Proposed universal electrical interface: one common positive supply and seven individually switched cathode channels. This supports the H3 and potentially more complex heads. Use low-side switching in the base and retain current-limiting resistors on each head. Physical contact numbering, output circuit, insertion orientation/keying, unused channels, head configuration and safe startup/loss-of-communications behaviour remain to be defined. Do not reuse the original four-contact network pin assignment.

### 4.3 Layout installation

Mount the socket on the upper side of the base PCB; keep network wiring clear of the insertion path. The wider paddle requires a slot rather than the original 5 mm round hole. Conceal the slot beneath the simulated concrete signal foundation. Define a standard collar-to-contact datum, base mounting method and insertion clearance to accommodate different layout thicknesses. Keep the 1.6 mm mating paddle distinct from the thinner visible head PCB.

## 5. Signal_H3 electrical and PCB design

Common-anode three-aspect head, nominal +5 V common and three switched cathode returns. No ground connection to the brass mast is required; the mast can remain electrically floating. Four insulated conductors are required for H3, with routing through the 3 mm brass tube to be demonstrated.

The supplied initial KiCad PCB snapshot contains:

| Reference | Component / footprint |
|---|---|
| D1 | Green LED, 0603 |
| D2 | Yellow LED, 0603 |
| D3 | Red LED, 0603 |
| R1 | 820 Ω, compact 0603 |
| R2, R3 | 1.5 kΩ, compact 0603 |
| S1–S3 | Brass hood footprints, `armadillo:SigHood` |
| W1, W8, W10, W11 | `armadillo:Wire_SolderPad_26AWG_Micro` |

Nets include `/5V`, `/L_GRN`, `/L_YEL`, `/L_RED`. Confirm LED current and apparent brightness with the selected LEDs and actual base output voltage; adjust resistor values if necessary. The initial uploaded PCB has a 10 mm wide × 21 mm tall rounded outline and 1.6 mm thickness setting. Subsequent screenshots show a mounting tongue and mast attachment pads; those changes are not present in that earlier file snapshot.

The PCB itself forms the visible faceplate. LEDs and brass hoods are on the front; resistors and mast attachment are behind it. Black solder mask and minimal visible markings are desirable. A 1.0 mm FR4 faceplate is preferred for appearance, subject to mechanical testing and fabrication availability. Update the KiCad stackup and fabrication order accordingly.

## 6. Mechanical head design

### 6.1 Lamp hoods

Use brass tube, machined to reproduce the characteristic projecting scalloped lamp hood. Final tube diameter, wall thickness, projection and scallop geometry will be established with the machinist using a physical sample. The custom hood footprint provides curved solder lands around each LED. Brass hoods are intended to be attached during reflow rather than glued or individually hand soldered.

Proposed manufacturing method: two separate machining jigs, each holding multiple pieces of brass tube. Exact machining operations, workholding and sequence are to be developed with the machinist. Support thin tube adequately to prevent distortion; deburr and clean the finished hoods. Start with a small sample batch and assess dimensional consistency, solderability and appearance.

### 6.2 Mast attachment

Use a nominal 3 mm brass tube mast behind the faceplate. Extend the lower PCB outline into a narrow mounting tongue, as shown in the later design screenshots. Remove a small section of the tube wall to expose the wire exit and provide two longitudinal soldering edges against a pair of elongated rear PCB pads. A half-round saddle with approximately 4–5 mm engagement was suggested, not specified. Determine actual geometry and pad spacing from the machined sample.

The attachment pads are mechanical and should be isolated from the LED circuitry. Consider reinforcing copper and plated vias to resist pad lifting, with adequate clearance from other nets and the board edge. Omit paste apertures on mast pads if hand soldered after reflow. Consider a separate multi-position mast machining jig and a soldering alignment jig.

Radius the internal corners where the mounting tongue meets the faceplate if practicable; approximately 0.5 mm was suggested. KiCad's straight-line fillet tool may not suit the line-to-arc transition. Confirm the PCB manufacturer's routing radius and copper clearance rather than assuming a sharp internal corner can be fabricated.

### 6.3 Appearance

The mast should appear to sit behind the faceplate, not alongside it. Paint/finish the brass hoods and mast as appropriate, with a matt-black hood interior considered for contrast. A commercial sample includes a ladder and rear safety hoop; these details are optional and deferred until the basic prototype can be compared with it. The concrete foundation conceals the installation slot.

## 7. Stencil printing and assembly tooling

### 7.1 Existing tooling plate

Existing universal aluminium tooling plate: 320 × 220 × 10 mm, drilled with 2.5 mm holes on a 10 × 10 mm matrix, except the last row on one side is offset by 15 mm. Reuse the existing two-pin registration arrangement. Exact hole coordinates and pin fit should be taken from the physical plate or its drawing.

### 7.2 Six-head acrylic carrier

Preferred approach: machine a dedicated carrier from 6 mm acrylic, with six recessed pockets matching the finished signal PCB outline and two locating pins compatible with the tooling plate. The PCB surface must sit flush with the acrylic so the stencil is supported and paste cannot bleed beneath it. Set pocket depth from actual finished PCB thickness. Approximately 0.1 mm perimeter clearance was suggested as a starting point; establish fit experimentally and allow cutter-radius relief where needed.

Arrange the pockets so the mast tabs meet the outer carrier edge. A simple finger notch in the acrylic edge gives access to lift each board by its tab without disturbing paste or components. No elaborate extraction mechanism is needed. Two opposing rows of three are a possible compact arrangement, not a fixed layout. Keep sufficient material between pockets and provide a continuous stencil support surface.

### 7.3 Stencils and coordinate data

Produce matching six-position paste artwork using the same pocket origins and orientations as the carrier. The individual PCBs can be fabricated separately, avoiding tab-break witness marks on the visible outline. Both faces contain SMD components, so plan separate front and rear paste stencils and verify registration when the boards are flipped. The front stencil includes the LED and hood paste apertures; the rear includes resistor apertures but not the hand-soldered mast lands.

Potential future tooling utility: derive pocket DXF, arrayed paste Gerbers and placement coordinates from the KiCad PCB data using one common coordinate definition. This is a proposed extension to the existing fabrication workflow, not an implemented tool. Placement coordinates could later be used by the camera-assisted placement machine. Verify any mirrored or rotated positions, stencil registration features and physical stencil dimensions before ordering.

## 8. Proposed manufacturing sequence

1. Complete a mechanical sample with the machinist; settle hood geometry and mast attachment.
2. Finalise head outline, copper reinforcement, board thickness, paste apertures and wire termination access. Run ERC/DRC and check F8 synchronisation.
3. Manufacture individual PCBs, brass hoods and prepared masts. Inspect dimensions and fit.
4. Machine the acrylic carrier and produce matching stencil artwork after the PCB outline is stable.
5. Print paste and place components. Establish the two-sided assembly/reflow order experimentally; consider placing/reflowing the heavier brass hoods last so they are not suspended underneath during a subsequent reflow cycle. Provide suitable support and clearance for already fitted components when flipping the boards.
6. Transfer boards from the acrylic carrier to a suitable heat-resistant reflow support. Do not put the acrylic carrier in the oven.
7. Reflow the hood/LED assembly. Confirm brass wetting, solder volume, hood alignment and temperature at the joints. Do not assume surface tension will reliably centre the hoods; use an alignment aid if necessary.
8. Hand solder the prepared mast using an alignment jig. Route and terminate the four insulated conductors; connect the paddle according to the final interface pinout. Protect previously reflowed joints from excessive heat.
9. Clean, inspect and finish the assembly. Verify electrical operation before and after finishing; keep paint out of contact areas and LED optical surfaces.
10. Test insertion, removal, mechanical robustness and appearance on a representative layout sample.

## 9. Prototype validation and outstanding decisions

- Confirm the eight-contact connector and recover the latest Smart_Signal base design decisions.
- Freeze the universal pinout, paddle geometry, slot/foundation dimensions and base mounting datum.
- Obtain sample machined hoods and mast; verify appearance against the commercial signal.
- Confirm 1 mm PCB stiffness, mast joint strength and corner geometry. Check wire routing and insulation inside the mast.
- Establish brass cleaning/flux, solder paste aperture sizes, reflow profile and two-sided assembly sequence. Use the existing oven logging capability if useful to assess thermal lag.
- Verify carrier pocket fit, board flushness, stencil alignment and ease of removal. Confirm underside clearance for populated boards.
- Measure LED currents, brightness balance, contrast and unwanted light leakage; confirm operation from the base's low-side outputs.
- Develop base electronics, firmware, Modbus map, configuration for different heads and defined behaviour on power-up or communication failure.
- Establish production BOMs and inventory associations, including manufactured brass parts and the paddle. Decide which installation items belong in a complete signal kit versus a replacement head.
- Document tooling drawings, final manufacturing procedure and inspection criteria after prototype trials.

## 10. Revision history

| Revision | Date | Description |
|---|---|---|
| A | 2026-12-27 | Initial record of revised architecture, H3 head design and proposed batch manufacturing methods. |

This record reflects the design discussion on 27 December 2026 and the initial supplied Signal_H3 PCB snapshot. Later visual design changes and manufacturing proposals are recorded separately from verified file contents. No mechanical sample, stencil carrier or revised intelligent base has been validated by this record.
