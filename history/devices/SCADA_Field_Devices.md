# Model Rail SCADA --- Device Overview

## Purpose

This document provides a brief inventory of the electronic devices
developed for the Model Rail SCADA system. It is intended as an entry
point rather than a detailed hardware or firmware specification.

Detailed documentation for individual devices should be maintained
separately under the `devices/` directory.

## Networked Field Devices

### MTR_4SV --- Turnout Servo Controller

**Device type:** 1001\
**Status:** Operational / established design

Four-channel turnout servo controller providing turnout operation and
state reporting over the Modbus network.

The design originated as a substantially enhanced replacement for the
now-discontinued Tam Valley turnout servo controller. In addition to
basic servo operation, the Model Rail SCADA implementation provides
configuration, calibration and remote supervisory control functions.

### IR_BD --- Infrared Block Detector

**Device type:** 2002\
**Status:** V1 operational; V2 in development

Infrared block occupancy detector providing local train detection and
reporting occupancy state to SCADA.

IR_BD_V2 expands the design to eight RPR-0720 optical sensors using I2C
multiplexing. Detection is processed locally so that sensor acquisition
can operate independently of the slower SCADA polling cycle.

### LED Driver

**Device type:** 3003\
**Status:** Parked / available for future development

Multi-channel output controller intended primarily for layout lighting
and other scenic or decorative functions.

Typical applications include building lighting, street lights, platform
lighting and similar layout effects under supervisory control.

### Signal Controller / Smart Signal

**Device type:** 4004\
**Status:** Concept / development

Distributed signalling system intended to provide network-controlled
railway signal heads.

The design is based around small local signal nodes connected to the
railway control network, allowing signal aspects to be commanded by the
SCADA/signalling logic.

### General I/O Board

**Device type:** 5005\
**Status:** Reserved / future

Device type reserved for a general-purpose network I/O controller. Its
detailed role and hardware implementation remain to be defined.

## Ancillary Devices

### Quatro Girini --- Frog Switching Relay Board

**Status:** Hardware design

Four-channel controlled relay board used for turnout frog polarity
switching.

Quatro Girini is an ancillary board rather than an independent Modbus
field device. It provides the relay switching hardware required by the
turnout/control system.

## Documentation Notes

This document should remain a concise system inventory. Detailed
information such as register maps, schematics, firmware behaviour,
connector pinouts and commissioning procedures belongs in the
documentation for each individual device.

New field or ancillary devices should be added here when they become
part of the Model Rail SCADA system.
