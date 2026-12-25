# Hardware and wiring

This document describes the hardware categories used by the MazoWheel Direct Drive beta. It is not a substitute for the wiring diagram and pinout for the exact controller revision.

## Supported controller families

- ODESC V4.2 (ODrive v3.6-based).
- MKS ODrive Mini.
- MKS XDrive Mini and MKS ODrive-S: not tested yet.

Wiring diagrams: see [Wiring diagrams](../README.md#wiring-diagrams).

MKS product names and PCB revisions can be confusing. Check the actual board markings and PCB revision before using a wiring diagram.

## Main hardware

A typical test setup contains:

- Supported ODESC or MKS controller.
- Compatible three-phase Direct Drive motor. Hoverboard motors may be used in a supported setup.
- Compatible incremental ABZ encoder.
- Suitable DC power supply. The current tester setup described for this beta uses 24 V; confirm the voltage range for the exact controller and motor.
- Suitable brake resistor where required by the controller's regenerative-energy handling. A brake resistor is strongly recommended for the described test setup.
- Windows PC and USB data cable.
- Secure mechanical mounting and an emergency means of removing motor power.

## Motor connections

A three-phase motor connects to the controller's three motor outputs. The physical phase order and connector labels can vary between controller designs and revisions.

- Use the motor output labels and wiring diagram for your exact board.
- Never assume that phase order on one controller is identical to another.
- Do not connect or disconnect motor phase wires while the controller is powered.
- If the motor direction is wrong, use the supported configuration method or the developer's board-specific instructions. Do not randomly swap wires while powered.

## Encoder connections

The encoder used by this Direct Drive beta is an incremental ABZ type where supported by the selected configuration.

Common signal names are:

| Signal | Purpose |
|---|---|
| A | Incremental channel A |
| B | Incremental channel B |
| Z / Index | Index pulse, if used by the selected configuration |
| VCC | Encoder supply input |
| GND | Signal and power ground |

**Important:** This table identifies signal functions only. It does not define connector pin order or safe encoder supply voltage. Check the encoder datasheet and exact controller pinout before connecting anything. Never assume the encoder accepts 5 V.

Keep encoder signal wiring away from motor phase and high-current power wiring. Use secure connectors, sound grounding and suitable cable routing to reduce electrical noise.

## Pulley or belt-driven encoder

Some builds mount the encoder on a pulley or belt rather than directly on the steering shaft. In that case, the encoder count measured at the motor/encoder shaft must be related to the steering-shaft rotation using the actual mechanical ratio.

See [Configuration](CONFIGURATION.md) for the count calculation and a worked example. Confirm what the GUI's CPR field represents before entering a value.

## DC supply and brake resistor

The 24 V value is the supply used in the current tester description, not a universal rating for every board or motor.

- Confirm the controller's allowed DC input range.
- Confirm the motor and supply ratings.
- Use appropriate fusing and correctly rated wiring.
- Install the brake resistor according to the controller manufacturer's documentation.
- Confirm resistor resistance, power rating, mounting and thermal clearance from the controller manufacturer's requirements.
- Do not select a resistor based only on another user's build.

A brake resistor may be needed to dissipate regenerated energy and help prevent DC-bus overvoltage during deceleration or force feedback operation. The correct resistor specification is controller-dependent.

## USB connection

Use a USB data cable and the designated USB connector. The current GUI's supported PC connection is USB HID; a virtual COM port driver is not required for this connection.

## Before applying power

1. Verify every connection against the correct board and component documentation.
2. Check for loose strands, shorts and reversed supply polarity.
3. Confirm the motor is mechanically secured.
4. Confirm that the encoder supply voltage is correct.
5. Confirm that the brake-resistor arrangement follows the controller manufacturer's instructions.
6. Keep the emergency power-disconnect method accessible.

If a pin number, connector order or electrical rating is not documented for your exact revision, do not guess. Ask the developer or board manufacturer.
