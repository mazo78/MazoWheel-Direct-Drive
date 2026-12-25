# Installation

This guide covers the general installation workflow for MazoWheel Direct Drive beta releases.

**Current versions:** Firmware 1.8.2 / Windows Control GUI 1.8.3.

> Important: Flashing details can vary by controller revision. Confirm the exact board and use the flashing address, interface and procedure supplied for that specific release. Do not guess these values.

## 1. Before you begin

You will need:

- A supported ODESC V4.2 or MKS ODrive Mini controller. MKS XDrive Mini and MKS ODrive-S are not tested yet: contact the developer first.
- The matching MazoWheel firmware `.bin` file.
- The MazoWheel Control GUI Windows `.exe` file.
- A Windows PC.
- A known-good USB data cable.
- Your motor, encoder and power hardware installed safely.

Read [Safety](SAFETY.md), [Boards](BOARDS.md) and [Hardware](HARDWARE.md) before connecting power.

## 2. Identify the correct firmware

1. Check the controller's exact model and PCB revision.
2. Use the firmware specifically designated for that controller and release. Beta testers receive it from the developer.
3. Check the release notes and any board-specific instructions.
4. Do not flash a file intended for another board or firmware edition.

The `.bin` file is the distributed firmware asset. A `.hex` file may be preferable for certain programmer workflows because it can carry address information, but only use a HEX file if the developer has supplied or explicitly approved it for your board. Do not rename a `.bin` file to `.hex`.

## 3. Enter the controller's bootloader / DFU mode

The BOOT procedure is board-specific. A common STM32 development-board sequence is to hold the BOOT/BOOT0 control while resetting or reconnecting the board, then release it as directed by the board's documentation. This is **not a universal pin-level instruction** for every ODESC or MKS revision.

For your exact board:

1. Disconnect motor power before preparing the controller for flashing.
2. Follow the board-specific BOOT/DFU instructions.
3. Connect the USB data cable to the designated USB port.
4. Confirm that Windows detects the expected bootloader/DFU device.
5. If the device is not detected, stop and verify the board revision, USB port, cable and boot procedure. Do not bridge unknown pins.

## 4. Flash the firmware

1. Open the recommended flashing utility for the exact board and release.
2. Select the supplied MazoWheel `.bin` file.
3. Use only the flash address and options provided in the matching release instructions.
4. Start flashing and wait for the utility to report completion.
5. Exit bootloader mode using the board's documented reset or power-cycle procedure.
6. Do not interrupt a firmware write.

If the release does not specify the required flash address or flashing utility, ask the developer before proceeding.

## 5. Install the Windows GUI

1. Get the MazoWheel Control GUI `.exe` from the same beta release.
2. Save it to a folder where you can easily find it.
3. Run the application. If Windows displays a security warning, verify that the file came directly from the developer or from this repository before deciding whether to continue.
4. Do not download replacement executables from unofficial mirrors.

The current GUI uses USB HID for its supported connection workflow. A virtual COM port driver is not required for that HID connection.

## 6. Connect and detect the controller

1. Connect the controller to the PC using the designated USB data connection.
2. Launch MazoWheel Control GUI.
3. Allow automatic board detection to complete.
4. Confirm that the detected board matches the physical controller.
5. If detection fails, check the USB cable, USB port, board power state and Windows device detection. See [Troubleshooting](TROUBLESHOOTING.md).

## 7. Activate the beta tester license

MazoWheel FFB operation requires a valid license.

1. Connect the board and open the **License** box on the **Buttons** page of the GUI.
2. Press **Copy** next to **Chip ID** and send the Chip ID privately to the developer.
3. The developer sends back a free beta tester license for that board.
4. Press **Activate** and paste the license, or load the license file.
5. Confirm that the GUI reports successful activation.
6. Do not publish or share license files, activation codes or personal license data.

If activation fails, provide the GUI version, firmware version and the exact error message to the developer.

## 8. First startup

Before enabling motor output:

- Confirm the controller, motor and encoder configuration.
- Confirm that the motor is mechanically secured.
- Check the emergency stop or other means of removing motor power.
- Start with conservative configuration values.
- Keep hands, cables and loose objects away from moving parts.
- Test steering direction and calibration at low risk and low output first.

Follow [Configuration](CONFIGURATION.md) for calibration and [Safety](SAFETY.md) for operating precautions.

## 9. Updating

For every update:

1. Read the release notes.
2. Confirm that the firmware is intended for your board.
3. Back up or record your current configuration where the GUI supports it.
4. Follow the release-specific flashing instructions.
5. Use the GUI version recommended for that firmware.
6. Recheck calibration and safety settings after updating.

Do not assume that settings or firmware files from different editions are interchangeable.
