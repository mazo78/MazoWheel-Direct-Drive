# Installation

This guide covers the general installation workflow for MazoWheel Direct Drive beta releases.

**Current versions:** Firmware 1.9.1 / Windows Control GUI 1.9.4. Download both from the [v1.9.1 release](https://github.com/mazo78/MazoWheel-Direct-Drive/releases/tag/V1.9.1).

> Important: Flashing details can vary by controller revision. Confirm the exact board and use the flashing address, interface and procedure supplied for that specific release. Do not guess these values.

## 1. Before you begin

You will need:

- A supported ODESC V4.2 or MKS ODrive Mini controller. MKS XDrive Mini, MKS ODrive-S and boards with two motor outputs are not tested yet: contact the developer first.
- The MazoWheel firmware file: `MazoWheel_ODESC_v1.9.1_F405.hex`.
- [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html), the free flashing program from ST.
- The MazoWheel Control GUI: `MazowheelODESC.exe`.
- A Windows PC.
- A known-good USB data cable.
- Your motor, encoder and power hardware installed safely.

Read [Safety](SAFETY.md), [Boards](BOARDS.md) and [Hardware](HARDWARE.md) before connecting power.

## 2. Identify the correct firmware

1. Check the controller's exact model and PCB revision.
2. Use the firmware specifically designated for that controller and release.
3. Check the release notes and any board-specific instructions.
4. Do not flash a file intended for another board or firmware edition.

The firmware is a `.hex` file. It already contains the flash address, so no address has to be entered. Do not rename a `.hex` file to `.bin` or the other way round.

## 3. Enter the controller's bootloader / DFU mode

The BOOT procedure is board-specific. A common STM32 development-board sequence is to hold the BOOT/BOOT0 control while resetting or reconnecting the board, then release it as directed by the board's documentation. This is **not a universal pin-level instruction** for every ODESC or MKS revision.

For the v1.9.1 release:

1. Switch the motor power off.
2. Connect the USB data cable to the designated USB port.
3. Hold the **BOOT** button and switch the motor power on. Then release the button.
4. Confirm that Windows detects the bootloader (**STM32 BOOTLOADER** or **DFU in FS Mode**).
5. If a shift register button board is connected to IO6 and the bootloader does not start, unplug its IO6 wire while flashing.
6. If your board has no BOOT button or the device is not detected, stop and verify the board revision, USB port, cable and boot procedure. Do not bridge unknown pins.

## 4. Flash the firmware

1. Open STM32CubeProgrammer, choose **USB** and press **Connect**.
2. Open the supplied MazoWheel `.hex` file.
3. Do not erase the whole chip and do not change any option bytes.
4. Start flashing and wait for the utility to report completion.
5. Switch the motor power off and on again to leave the bootloader.
6. Do not interrupt a firmware write.

If anything looks different from these steps, stop and ask the developer before proceeding.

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
2. Press **Copy** next to **Chip ID** and send the Chip ID privately to the developer. The contact details are on the [release page](https://github.com/mazo78/MazoWheel-Direct-Drive/releases/tag/V1.9.1).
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
3. Make a backup of your settings in the GUI.
4. Follow the release-specific flashing instructions.
5. Use the GUI version recommended for that firmware.
6. Check that the GUI shows the new firmware version at the top left.
7. Check the encoder CPR, run the motor calibration again and start with low force.

Do not assume that settings or firmware files from different editions are interchangeable.
