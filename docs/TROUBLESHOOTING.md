# Troubleshooting

This guide covers common checks for the MazoWheel Direct Drive beta. Always make the system safe before inspecting wiring or changing hardware connections.

## GUI does not detect the controller

1. Confirm that the controller is powered in the state required for normal USB operation.
2. Check that the USB cable supports data, not charging only.
3. Try the designated USB port and a direct PC connection.
4. Confirm that the board is not still in bootloader/DFU mode.
5. Close other software that may be interfering with USB device access.
6. Restart the GUI and reconnect the board.

The current supported GUI connection is USB HID. A virtual COM port driver is not required for this HID workflow.

If detection still fails, send the developer the board model/revision, Windows version, GUI version and a screenshot of the relevant Windows device information.

## Board enters DFU but flashing fails

- Confirm the exact board revision.
- Confirm that the correct firmware file was selected.
- Use the flashing utility and address specified for that board and release.
- Check the USB cable and port.
- Do not interrupt a write in progress.
- Do not guess a flash address or use a file for another board.

If the package does not state the required address or procedure, ask the developer before trying again.

## License activation fails

- Confirm that you received a beta tester license from the developer.
- Follow the supplied activation instructions.
- Confirm that the PC has the connectivity required by the activation method, if any.
- Check that the GUI version is the one specified by the release.
- Capture the exact error message and send it privately to the developer.

Do not post license keys, activation files or personal license details in a public issue.

## FFB is unavailable

Check the following in order:

1. Confirm that the controller is supported by the installed firmware.
2. Confirm that the GUI detects the correct board.
3. Confirm that the beta license is activated.
4. Confirm that the motor and encoder configuration is complete.
5. Check controller status and any error messages shown by the GUI or controller.
6. Confirm the power supply and brake-resistor arrangement against the controller requirements.
7. Check the game's selected wheel/device and FFB settings.
8. Test with a known supported game preset.

MKS XDrive Mini and MKS ODrive-S have not been tested yet. Connection or DRV communication alone does not prove complete FFB compatibility.

## Steering moves in the wrong direction

- Check the encoder's A/B wiring against the correct board pinout.
- Check the displayed direction with motor output safely disabled.
- Use the GUI's Invert Steering option if the signal is otherwise stable and only the direction is reversed.
- Recalibrate after changing the direction setting.

Do not use Invert Steering to hide an encoder wiring or signal-integrity fault.

## Steering position is incorrect or jumps

- Verify the encoder model and its PPR/CPR definition.
- Verify the pulley or gear ratio.
- Check the **Encoder CPR** in the GUI: it is counts per motor turn = 4 × lines (MT6701 in ABZ mode: 4096).
- If the Z wire is not connected, turn off **Use the encoder Z wire (index pulse)**.
- Inspect encoder connectors and signal wiring.
- Route encoder wires away from motor phase and high-current wiring.
- Check encoder supply voltage and grounding against the encoder datasheet.

For a pulley-mounted encoder, use the calculation and one-revolution check in [Configuration](CONFIGURATION.md).

## Motor does not turn or reports a drive error

- Stop testing and make the system safe.
- Check controller status and fault messages.
- Verify motor wiring against the [wiring diagram](HARDWARE.md#wiring-diagrams) of your board.
- Run **Calibrate motor** again after changing the motor, encoder, CPR or pole pairs. See [Configuration](CONFIGURATION.md).
- Verify the DC supply voltage and current capability.
- Check motor and controller compatibility.
- Check that the brake resistor, if required, is correctly installed and rated.
- Do not connect or disconnect motor phases while powered.

Do not repeatedly clear faults and retry without understanding the cause.

## Game does not recognize the wheel or FFB

- Confirm that Windows detects the MazoWheel HID device.
- Check the game's controller/device selection.
- Check the selected game preset and in-game FFB settings.
- Restart the game after connecting the controller if required by the game.
- Some games may only recognize selected well-known wheel brands or device profiles. This can be a game compatibility limitation rather than a fault in the motor controller.

## What to include in a bug report

Use the Bug Report issue template and include:

- Controller model and revision.
- Firmware version and GUI version.
- Motor and encoder models.
- Encoder PPR/CPR definition and pulley ratio.
- Supply voltage and brake-resistor details.
- Game title and relevant settings.
- Exact steps to reproduce the issue.
- Error text, screenshots, logs or a short video.

Remove or obscure license information and other private data before sharing.
