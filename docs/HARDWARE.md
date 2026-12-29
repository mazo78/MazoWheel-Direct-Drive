# Hardware and wiring

This document describes the hardware categories used by the MazoWheel Direct Drive beta. Use the wiring diagram for your exact board, and compare it with the labels printed on the board.

## Supported controller families

- ODESC V4.2 (ODrive v3.6-based).
- MKS ODrive Mini.
- MKS XDrive Mini and MKS ODrive-S: not tested yet.
- ODrive v3.6 / XDrive with two motor outputs: not tested yet. Connect the motor and the encoder to **M0** and leave M1 empty. The firmware keeps M1 off.

MKS product names and PCB revisions can be confusing. Check the actual board markings and PCB revision before using a wiring diagram.

## Wiring diagrams

Each diagram shows one controller with a hub motor, an ABZ encoder, a brake resistor, the power supply and the USB connection. Use only the diagram that matches the name printed on your board.

### ODESC V4.2

![MazoWheel wiring diagram for ODESC V4.2](images/MazoWheel_wiring_ODESC_V4.2.png)

| Connect | To the board |
|---|---|
| Hub motor, 3 phase wires | Motor terminals, left to right: **A, C, B** |
| Power supply + | DC **+** |
| Power supply − | DC **−** |
| Brake resistor, 2 wires | **AUX +** and **AUX −** (either way round) |
| Encoder GND, A, B, 5V | Encoder connector, left to right: **GND, A, B, Z, 5V** (leave Z empty) |
| PC | USB Type-C |

### MKS XDrive Mini

> **Not tested yet:** no beta tester has confirmed MazoWheel on this board. The diagram is for reference only.

![MazoWheel wiring diagram for MKS XDrive Mini](images/MazoWheel_wiring_MKS_XDRIVE_MINI.png)

| Connect | To the board |
|---|---|
| Hub motor, 3 phase wires | Motor terminals, left to right: **A, B, C** |
| Power supply + | DC **+** |
| Power supply − | DC **−** |
| Brake resistor, 2 wires | **AUX +** and **AUX −** (either way round) |
| Encoder GND, A, B, 5V | Encoder connector, left to right: **GND, A, B, Z, 5V** (leave Z empty) |
| PC | USB Type-C |

### MKS ODrive-S

> **Not tested yet:** no beta tester has confirmed MazoWheel on this board. The diagram is for reference only.

![MazoWheel wiring diagram for MKS ODrive-S](images/MazoWheel_wiring_MKS_ODRIVE-S.png)

| Connect | To the board |
|---|---|
| Hub motor, 3 phase wires | Motor terminals, left to right: **C, B, A** |
| Power supply + | DC **+** |
| Power supply − | DC **−** |
| Brake resistor, 2 wires | **AUX +** and **AUX −** (either way round) |
| Encoder GND, A, B, 5V | Encoder connector, left to right: **GND, Z, B, A, 5V** (leave Z empty) |
| PC | USB |

### Wiring notes

- **Power:** the diagrams show a 24 V supply. Check the voltage range of your exact board, and check + and − before switching on.
- **48 V supplies:** only for the 56 V version of the board, never for a 24 V board. Keep the supply at 48 V or below. The brake resistor must be connected to AUX and switched on in the program.
- **Motor:** connect the three phase wires to A, B and C. The calibration finds the direction. The motor's Hall sensor plug is not used.
- **Encoder:** connect A, B, 5V and GND. Confirm in the datasheet that your encoder accepts 5 V.
- **Encoder Z:** the Z wire is not connected in these diagrams. Turn off **Use the encoder Z wire (index pulse)** on the ODESC page of the program.
- **NPN (open collector) encoders:** the firmware switches on the pull-ups of the A and B inputs. The A and B signals must not be above 3.3 V. If the signal is weak or counts get lost, add 1 kΩ to 3.3 V on A and B.
- **Brake resistor:** connect it to the AUX terminals. The diagrams show 2 Ω 50 W as an example. Follow the board manufacturer's rating.
- Never connect or disconnect motor wires while the board is powered.

Read [Safety](SAFETY.md) and the sections below before applying power.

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

- Use the motor output labels and the wiring diagram above for your exact board.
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

**Important:** This table identifies signal functions only. It does not define the connector pin order (see the wiring diagram of your board above) or the safe encoder supply voltage. Check the encoder datasheet and exact controller pinout before connecting anything. Never assume the encoder accepts 5 V.

Keep encoder signal wiring away from motor phase and high-current power wiring. Use secure connectors, sound grounding and suitable cable routing to reduce electrical noise.

## Pulley or belt-driven encoder

Some builds mount the encoder on a pulley or belt rather than directly on the steering shaft. In that case, the encoder count measured at the motor/encoder shaft must be related to the steering-shaft rotation using the actual mechanical ratio.

See [Configuration](CONFIGURATION.md) for the count calculation and a worked example. Confirm what the GUI's CPR field represents before entering a value.

## DC supply and brake resistor

The 24 V value is the supply used in the current tester description, not a universal rating for every board or motor.

- Confirm the controller's allowed DC input range.
- With a 48 V supply on a 56 V board there is little room for regenerated energy. Firmware 1.9.1 starts the brake resistor at 51 V, runs it at full power from 53 V and switches the motor off at 58 V. Without the resistor the board can be damaged.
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
