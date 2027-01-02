# trenoSCADA_girini_avanzata

## Preliminary design specification

**Status:** Preliminary — 2027-01-02  
**Design directory:** `~/model_rail_designs/devices/trenoSCADA_girini/`

## 1. Purpose

A separate, replaceable four-channel frog polarity controller for the trenoSCADA system. Intended to operate as a local peripheral of trenoSCADA_4SV, while allowing the turnout controller to be used with other frog switching arrangements.

## 2. Functional requirements

Each of the four channels shall provide:

- One changeover contact set for switching frog polarity between the two DCC rails.
- Two independent voltage-free microswitch inputs for normal and reverse turnout position detection.
- Physical relay position feedback using the second relay contact set.
- Independent commanded and detected states for diagnostic purposes.

The relay feedback indicates mechanical relay position, not electrical continuity through the frog switching contacts.

## 3. Preliminary component selection

| Function | Component | Status |
|---|---|---|
| MCU | STM32G030K8T6 | Nominated; common with Signal_Base |
| Frog relay (4 off) | EE2-5TNU | Preferred candidate; validate datasheet and DCC suitability |
| Relay driver | TBD62083AFG | Candidate; low-side DMOS sink driver |
| Alternative relay driver | TBD62783AFG,EL | Candidate; high-side DMOS source driver |
| 5 V supply | Standard trenoSCADA switching regulator block | Proposed |
| 3.3 V supply | Linear regulator from 5 V | Agreed architecture; part selection open |
| Linear regulator candidate | NCP1117LPST33T3G | Existing stock: 3; DigiKey NCP1117LPST33T3GOSCT-ND |

Final relay driver selection is deferred. Both driver types are normally stocked by DigiKey; they are not electrically interchangeable. Confirm availability, coil polarity, logic thresholds, supply requirements, clamp connections and footprint before selection.

## 4. Relay requirements

- 5 V DC coil supply (revised from initial 12 V proposal).
- DPDT, break-before-make contacts.
- Target contact rating: at least 2 A DC, subject to actual switching voltage and load characteristics.
- Dual-coil latching preferred: no continuous coil current and retention of position during power loss.
- SMD preferred.
- One pole switches the frog; the other provides feedback.

Validate the EE2-5TNU coil specifications, pulse duration, contact rating, DCC fault-current withstand until booster protection operates, and reflow compatibility against the current manufacturer documentation. A nominal DC contact rating alone does not establish suitability for DCC fault conditions.

## 5. Position detection

Logical inputs below are expressed as asserted = 1, irrespective of electrical polarity.

| Normal | Reverse | Interpretation |
|---:|---:|---|
| 0 | 0 | Intermediate or undetected position |
| 1 | 0 | Normal proved |
| 0 | 1 | Reverse proved |
| 1 | 1 | Invalid/conflicting detection |

Provide input protection, defined bias and software debounce. Determine connector arrangement and common wiring during schematic design.

Relay feedback may use one GPIO per relay, or two for independent proof of both positions and detection of an open feedback circuit. Final choice depends on GPIO availability.

## 6. Preliminary GPIO allocation

| Function | GPIO count |
|---|---:|
| Relay SET | 4 |
| Relay RESET | 4 |
| Normal microswitch | 4 |
| Reverse microswitch | 4 |
| Relay feedback (single input per relay) | 4 |
| UART TX/RX | 2 |
| Heartbeat LED | 1 |
| SWDIO/SWCLK | 2 |
| Total | 25 |

Dual-input relay feedback increases the total to 29. These are signal counts, not a verified package pin allocation. Confirm usable pins, alternate functions, reset/boot requirements and oscillator configuration in CubeIDE before schematic capture. Reuse the Signal_Base MCU block where practical.

Provide defined inactive driver inputs during reset and programming; external pull-downs are a candidate. Firmware must prevent simultaneous SET and RESET energisation for a given relay and limit coil pulse duration.

## 7. Power architecture

```text
12 V DC (proposed board input)
  |
  +-- Input protection / rectifier (standard block, if required)
       |
       +-- 5 V switching regulator
            |
            +-- Relay driver and four relay coils
            |
            +-- 3.3 V linear regulator
                 |
                 +-- MCU, position detection, feedback and serial interface
```

A linear regulator is appropriate for the expected modest logic current. At 50 mA, nominal dissipation is (5 - 3.3) x 0.05 = 85 mW. The existing NCP1117LPST33T3G stock is a candidate, not a mandatory selection. Confirm dropout margin at minimum 5 V rail voltage, capacitor value/ESR requirements, thermal performance and pinout for the selected part. Do not assume the capacitor requirements of another LDO apply.

Provide adequate 5 V decoupling for relay pulses. Simultaneous versus sequential operation remains a firmware/design decision pending supply sizing.

## 8. Communications

Proposed point-to-point serial link with trenoSCADA_4SV. Develop a dedicated local protocol; no separate Modbus address is presently envisaged for the girini board.

Protocol requirements:

- Device identification and firmware version.
- Relay commands for all four channels.
- Actual relay positions and both microswitch states per channel.
- Fault and discrepancy indications.
- Message integrity checking and communications timeout handling.

Electrical interface, cable length, connector, baud rate, framing, message definitions and failure behaviour remain open. The 4SV is intended to expose relevant state to the wider SCADA system.

## 9. Operational philosophy — open decisions

- Determine when frog polarity changes relative to turnout movement: on command, loss of previous position proof, or proof of new position.
- Assess DCC short-circuit risk during movement for intended turnout constructions.
- Define power-up reconciliation of retained relay position, mechanical detection and commanded state.
- Define behaviour on conflicting or missing detection, relay mismatch, communications loss and reset.
- Establish relay pulse duration, debounce intervals and fault timeouts.
- Decide whether local operation requires mechanical position proof or merely reports it.

## 10. Next design steps

1. Validate relay and driver datasheets; defer final driver selection until schematic design/procurement.
2. Complete preliminary STM32 GPIO allocation in CubeIDE.
3. Select 3.3 V regulator and verify its external components.
4. Establish connector and power interface with trenoSCADA_4SV.
5. Capture schematic using reusable trenoSCADA blocks.
6. Develop the serial protocol and operational state machine.
7. Prototype and test polarity switching, position detection, reset behaviour and DCC protection coordination.

## Revision history

| Date | Revision | Description |
|---|---|---|
| 2027-01-02 | Preliminary | Initial design discussion consolidated; 5 V latching relay, STM32G030 and linear logic supply; driver and regulator selection remain open. |
