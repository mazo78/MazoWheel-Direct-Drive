# MazoWheel Direct Drive

**Direct Drive Force Feedback (FFB) firmware and Windows control software** for supported ODrive-based controllers.

MazoWheel Direct Drive is currently in **beta**. This repository provides product documentation and release information. It does not contain the firmware or GUI source code.

## Supported hardware

| Controller | Current status | Notes |
|---|---|---|
| ODESC V4.2 (ODrive v3.6-based) | Beta-tested successfully | One external tester completed testing on an ODESC setup and reported that MazoWheel worked successfully. |
| MKS ODrive Mini | Beta-tested successfully | One external tester completed testing on an MKS ODrive Mini setup and reported that MazoWheel worked successfully. |
| MKS XDrive Mini | Not tested yet | Beta testers wanted. |
| MKS ODrive-S | Not tested yet | Beta testers wanted. |
| ODrive v3.6 / XDrive with two motor outputs | Not tested yet | New in firmware 1.9.0. Motor and encoder on **M0**, nothing on M1. Beta testers wanted. |

Board revisions and hardware layouts can differ. Confirm the exact board model and revision before wiring or flashing.

## Wiring diagrams

Each diagram shows one controller with a hub motor, an ABZ encoder, a brake resistor, the power supply and the USB connection. Use only the diagram that matches the name printed on your board.

### ODESC V4.2

![MazoWheel wiring diagram for ODESC V4.2](docs/images/MazoWheel_wiring_ODESC_V4.2.png)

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

![MazoWheel wiring diagram for MKS XDrive Mini](docs/images/MazoWheel_wiring_MKS_XDRIVE_MINI.png)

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

![MazoWheel wiring diagram for MKS ODrive-S](docs/images/MazoWheel_wiring_MKS_ODRIVE-S.png)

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

Read [Safety](docs/SAFETY.md) and [Hardware and wiring](docs/HARDWARE.md) before applying power.

## Current release

- **Firmware:** 1.9.1
- **Windows Control GUI:** 1.9.4
- **Release channel:** Beta (pre-release)

**[Download MazoWheel Direct Drive v1.9.1](https://github.com/mazo78/MazoWheel-Direct-Drive/releases/tag/V1.9.1)**

- `MazowheelODESC.exe`: Windows Control GUI 1.9.4
- `MazoWheel_ODESC_v1.9.1_F405.hex`: firmware 1.9.1

> **Before you update:** the 48 V changes, the wireless rim link, the shift register boards and the boards with two motor outputs were checked in simulation only. They have not been confirmed on real hardware yet. Start with low force.

Force Feedback needs a license. It is free for approved beta testers: see [License activation](docs/INSTALLATION.md#7-activate-the-beta-tester-license). Do not use firmware intended for a different controller.

## MazoWheel Control GUI screenshots

The following screenshots show the main interface and configuration pages of the MazoWheel Direct Drive Windows GUI. They were taken with version 1.8.3, so some pages look different in version 1.9.4.

### Main dashboard

![MazoWheel main dashboard](docs/images/main-dashboard.png)

### Force Feedback settings

![MazoWheel Force Feedback settings](docs/images/ffb-settings.png)

### Game effects

![MazoWheel game effects](docs/images/game-effects.png)

### Shifter settings

![MazoWheel shifter settings](docs/images/shifter-settings.png)

### Buttons and switches

![MazoWheel buttons and switches](docs/images/buttons-switches.png)

### Device and pedal configuration

![MazoWheel device settings](docs/images/devices.png)

### ODESC board configuration

![MazoWheel ODESC settings](docs/images/odesc-settings.png)

### System and save settings

![MazoWheel system settings](docs/images/system-settings.png)

## Features

The current Direct Drive beta includes:

- USB HID connection to the Windows control program. A virtual COM port driver is not required for the HID connection.
- Automatic board detection.
- Motor and steering calibration.
- Adjustable rotation angle with end stop.
- FFB tuning options and a hands-off oscillation guard.
- Emergency stop button.
- Settings backup and restore.
- Settings check before saving: warns about a wrong supply voltage, a missing brake resistor or a wrong encoder CPR.
- Shift register button boards, up to 32 buttons (not tested on hardware yet).
- Invert steering option.
- Game presets.
- License activation for Force Feedback operation.

Feature availability can depend on the connected controller, firmware build and hardware configuration. Refer to the release notes for changes and known limitations.

## Game compatibility

The following games have been tested, with Force Feedback working properly in the tested setups (with earlier beta versions): American Truck Simulator (ATS), Euro Truck Simulator 2 (ETS2), DiRT Rally 2.0, Assetto Corsa, Forza Horizon 6, Forza Horizon 5 and BeamNG.drive. See [Game compatibility and FFB testing](docs/GAMES.md) for details.

## Editions

MazoWheel is developed in multiple editions:

- **MazoWheel Lite:** For supported DIY wheel hardware and controller configurations.
- **MazoWheel Direct Drive:** For supported ODESC and MKS ODrive-based Direct Drive controllers.
- **MazoWheel Pro:** A separate edition under development. Its features and hardware support may differ from the Lite and Direct Drive editions.

Do not assume that firmware files are interchangeable between editions or controller families.

## Beta testers wanted

We are looking for testers who own:

- ODESC V4.2, or
- MKS ODrive Mini, MKS XDrive Mini, MKS ODrive-S or an ODrive v3.6 type board with two motor outputs.

A typical test setup includes:

- A compatible Direct Drive motor. Hoverboard motors can be used with a supported configuration.
- An ABZ incremental encoder compatible with the firmware and controller.
- A suitable power supply: 24 V for the setups tested so far. Testers with a 56 V board and a 48 V supply are welcome.
- A suitable brake resistor installed according to the controller manufacturer's requirements. A brake resistor is strongly recommended where the controller can regenerate energy into the DC bus.
- A Windows PC.

### What beta testers receive

- MazoWheel firmware.
- MazoWheel Control GUI for Windows (`.exe`).
- A free beta tester license.
- Setup assistance and beta updates.

### What we ask testers to provide

1. Exact controller model and hardware revision.
2. Motor model and relevant motor details.
3. Encoder model, resolution and wiring information.
4. Power-supply details and brake-resistor specifications.
5. Game and test conditions.
6. Clear bug reports, screenshots, logs and test results where possible.

To volunteer, [open an issue](https://github.com/mazo78/MazoWheel-Direct-Drive/issues/new/choose) with the board report template, reply to the relevant community thread, or contact the developer directly.

## Quick start

1. Identify the exact controller model and hardware revision.
2. Read [Safety](docs/SAFETY.md), [Boards](docs/BOARDS.md), [Hardware](docs/HARDWARE.md) and [Installation](docs/INSTALLATION.md).
3. Check that the motor, encoder, power supply and brake-resistor arrangement are suitable for the controller.
4. Download the firmware and the GUI from the same [release](https://github.com/mazo78/MazoWheel-Direct-Drive/releases/tag/V1.9.1).
5. Follow the board-specific flashing procedure. Do not guess a flash address or use instructions for another board.
6. Install and launch the Windows GUI.
7. Connect using USB HID, activate the tester license, then enter the motor and encoder settings and run the motor calibration.
8. Begin with conservative settings and test carefully before normal use.

## Documentation

- [Installation](docs/INSTALLATION.md)
- [Hardware and wiring](docs/HARDWARE.md)
- [Configuration and calibration](docs/CONFIGURATION.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [Safety](docs/SAFETY.md)
- [Board support and status](docs/BOARDS.md)
- [Game compatibility and FFB testing](docs/GAMES.md)
- [Changelog](CHANGELOG.md)

## Important limitations

- This is beta software. Features, compatibility and setup steps may change.
- A controller being detected by the GUI does not by itself prove that motor control or FFB is working correctly.
- ODESC V4.2 and MKS ODrive Mini have each been successfully tested by one external beta tester. MKS XDrive Mini, MKS ODrive-S and boards with two motor outputs have not been tested yet. Results are based on those individual setups; compatibility across every hardware revision and motor/encoder combination is not guaranteed.
- The [wiring diagrams](#wiring-diagrams) apply only to the boards shown. Board revisions can differ: compare the labels printed on your board with the diagram first. Take flash addresses, voltage limits and brake-resistor ratings from the documentation for your exact revision.
- Some games may only recognize selected wheel brands or device profiles. This is a game compatibility limitation and does not necessarily indicate a firmware fault.

## License and distribution

MazoWheel is **proprietary software and is not open source**. This repository publishes documentation and release information only. Firmware and GUI source code are not provided here.

The beta software is provided free of charge to approved testers for personal testing and evaluation under the developer's permission. Do not redistribute, sell, modify, reverse engineer or repackage the software without prior written permission.

See [LICENSE](LICENSE) for the project-specific terms.

## Support and bug reports

Before reporting a problem, include:

- Controller model and revision.
- Firmware and GUI versions.
- Motor and encoder details.
- Power-supply and brake-resistor details.
- The steps that reproduce the issue.
- Screenshots, logs or a short video when available.

Use the templates on the [GitHub Issues](https://github.com/mazo78/MazoWheel-Direct-Drive/issues/new/choose) page, or contact the developer directly. Never post license data in a public issue.
