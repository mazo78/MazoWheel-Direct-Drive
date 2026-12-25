# Changelog

## Documentation update - 25 December 2026

No change to the firmware or the GUI.

- Added wiring diagrams and connection tables for ODESC V4.2, MKS XDrive Mini and MKS ODrive-S.
- Corrected the board status: MKS XDrive Mini and MKS ODrive-S are not tested yet.
- Added the motor calibration steps, the encoder CPR definition used by the GUI and the license activation steps.
- Added a bug report template.
- Updated the pages to firmware 1.8.8 and GUI 1.9.2, which are supplied as `.hex` and `.exe`.

## Firmware 1.8.8 / Control GUI 1.9.2 - Direct Drive Beta (current)

Download: [v1.8.8](https://github.com/mazo78/MazoWheel-Direct-Drive/releases/tag/V1.8.8)

### Firmware 1.8.8

- Fixed: the wheel could swing right and left around the center, with noise, when no game was running.
- Fixed: the end stop was too weak against strong game forces.
- Fixed: the motor now switches off when USB is unplugged or the PC goes to sleep.
- Fixed: force direction in some games.
- New: hands-off oscillation guard.
- New: FFB tuning options (speed filter, smooth effects, speed limiter and more).

### Windows Control GUI 1.9.2

- New: "Tuning" box on the FFB page.
- New: safe start if the window opens empty (hold Ctrl or Shift while starting the program).
- Fixed: "Restart now" did not apply the new UI size.

## Firmware 1.8.2 / Control GUI 1.8.3 - Direct Drive Beta

### Firmware 1.8.2

- Beta firmware release for the MazoWheel Direct Drive testing program.
- Target hardware includes ODESC V4.2 and MKS ODrive Mini, subject to the board-specific support status in [Boards](docs/BOARDS.md).

### Windows Control GUI 1.8.3

- USB HID connection workflow; a virtual COM port driver is not required for this connection.
- Automatic board detection.
- Steering calibration controls.
- Invert Steering option.
- Game presets.
- License activation workflow.

### Documentation updates

- Added beta tester information and hardware requirements.
- Added pulley-mounted encoder count calculation and a manual one-revolution verification procedure.
- Clarified encoder PPR, quadrature counts and mechanical ratio terminology.
- Added Invert Steering guidance.
- Clarified the use of the supplied `.bin` firmware and board-specific flashing instructions.
- Updated board test status: one external tester successfully tested ODESC V4.2, and a second external tester successfully tested MKS ODrive Mini.
- Added safety, board-support and troubleshooting guidance.
- Added a game compatibility page listing seven successfully tested games with working Force Feedback.

### Beta status

This is a beta release. Compatibility and features may change as testing continues. See [Boards](docs/BOARDS.md) for current board status.
