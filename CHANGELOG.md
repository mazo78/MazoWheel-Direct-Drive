# Changelog

## Documentation update - 25 December 2026

No change to the firmware or the GUI.

- Added wiring diagrams and connection tables for ODESC V4.2, MKS XDrive Mini and MKS ODrive-S.
- Corrected the board status: MKS XDrive Mini and MKS ODrive-S are not tested yet.
- Added the motor calibration steps, the encoder CPR definition used by the GUI and the license activation steps.
- Added a bug report template.

## Firmware 1.8.2 / Control GUI 1.8.3 - Direct Drive Beta

### Firmware 1.8.2

- Current beta firmware release for the MazoWheel Direct Drive testing program.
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
