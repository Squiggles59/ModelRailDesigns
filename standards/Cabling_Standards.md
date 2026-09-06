# Model Rail Systems --- Cabling Standards

## Purpose

This document defines the preferred cable, connector, conductor-colour
and voltage conventions for Model Rail Systems wiring.

Established equipment-specific conventions take precedence over the
general conventions in this document.

## Standard Four-Core Cable

Preferred general-purpose cable:

-   Type: 7/0.20 stranded security cable, 4 core
-   Conductor area: 0.22 mm² per core
-   Measured insulated conductor diameter: approximately 1.1 mm
-   Cable marking: `SEC7204`
-   Manufacturer marking: 32 V AC or 100 V DC
-   Construction marking: `7/0.20 (0.22 mm²) x 4C`
-   Compliance marking: `TO ACA TECH STD 008`
-   RoHS marked

The stranded construction is preferred where flexibility is desirable,
including layout wiring and removable sensor connections.

## Cable Voltage Limitation

The standard 7/0.20 four-core security cable is marked:

-   32 V AC maximum
-   100 V DC maximum

For Model Rail Systems applications, a conservative design limit of **30
V DC maximum** shall apply to this cable.

This project limit takes precedence over the higher marked DC cable
rating. The cable shall not be used for mains voltage or other
higher-voltage applications.

## Preferred Connector System

The preferred wire-to-board connector family is Molex KK254, 2.54 mm
pitch.

### Four-Position Connection

-   Crimp terminal/socket: Molex `0008500030`
-   Four-position receptacle housing: Molex `0022012047`
-   Four-position PCB header: Molex `0022232041`

The standard 0.22 mm² cable conductor and its approximately 1.1 mm
insulation diameter are suitable for the selected terminal.

Crimp quality shall be confirmed by inspection and a mechanical pull
test when establishing or changing the crimp-tool setup.

## General Colour Convention

For 7/0.20 four-core cable:

### Cable Carrying Power

Where the cable carries both power and communications:

-   Red = positive supply (`+V`)
-   Black = `GND` / `0 V`
-   White / Blue = communications pair

The actual supply voltage is defined by the particular equipment and
shall not be inferred from conductor colour.

### Data-Only Cable

Where all four conductors carry data:

-   Red / Black = data pair 1
-   Blue / White = data pair 2

Polarity and signal names are defined by the particular interface.

## IR_BD Sensor Cable

The IR block detector sensor cable uses the following convention:

  Pin   Colour   Function
  ----- -------- ----------
  1     White    SDA
  2     Blue     SCL
  3     Black    GND
  4     Red      +3.3 V

This follows the general powered-cable convention: Red/Black provide
power and White/Blue provide communications.

## Full-Duplex RS485 Network

The established IR_BD_V1 full-duplex RS485 convention is:

  Colour   Function
  -------- ----------
  Black    A
  Red      /B
  White    Y
  Blue     /Z

Cable pairing:

-   Black / Red --- one differential pair
-   White / Blue --- second differential pair

This is an established equipment-specific convention and shall be
preserved for compatible full-duplex network equipment.

## Half-Duplex RS485 with Power

For the two-wire RS485 network where power and communications share the
same four-core cable:

  Colour   Function
  -------- ----------
  Red      +V
  Black    GND
  White    RS485 A
  Blue     RS485 B

Cable pairing:

-   Red / Black --- power
-   White / Blue --- RS485 differential pair

The supply voltage is equipment-specific and remains subject to the 30 V
DC project cable limit.

## Application of the Standard

The objectives of this standard are to:

-   minimise the number of cable types held in stock;
-   minimise the number of connector terminals and housings required;
-   maintain predictable conductor-colour conventions;
-   simplify fabrication, installation and maintenance;
-   reduce wiring errors when equipment is serviced in the future.

Where an existing design predates this standard, compatibility with
installed equipment takes precedence over changing wiring solely to
conform to the current convention.
