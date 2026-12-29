# Configuration and calibration

This guide describes the configuration workflow and encoder-count concepts relevant to MazoWheel Direct Drive beta firmware 1.9.1 and GUI 1.9.4.

The exact labels and available options may vary by controller and release. Use the values appropriate to your actual hardware. Do not copy another tester's settings without checking the hardware.

## 1. Confirm the detected board

Connect the controller using USB HID and allow automatic board detection to finish.

Before changing settings, confirm that the detected board matches the physical controller. If the wrong board is shown, stop and contact the developer.

## 2. Motor settings and motor calibration

These settings are on the **ODESC** page of the GUI. Do this once, and again after changing the motor, the encoder, the CPR or the pole pairs.

1. Enter the **Pole pairs** of the motor (number of magnets divided by 2; a typical hoverboard motor has 15).
2. Enter the **Encoder CPR** (see section 4).
3. Enter **your own supply voltage** and the brake-resistor value.
4. Press **Save to the board**. The program first checks the values and asks if the supply voltage, the brake resistor or the encoder CPR look wrong. Do not press Yes before you have checked your hardware.
5. Make sure the rim can move freely and keep your hands off the wheel.
6. Switch the motor on, then press **Calibrate motor**. It takes about 12 seconds and the wheel turns a little.
7. Start with a small **Current at 100 % force** (10 A) and raise it step by step while watching the temperature.

The calibration finds the motor direction. At the first motor start after every power-up the wheel aligns itself: it moves a few degrees for about 1.5 seconds. This is normal.

## 3. Steering calibration

Calibration maps the encoder's measured movement to the steering range used by the software.

General workflow:

1. Make sure the wheel can rotate freely through the intended safe range.
2. Keep motor output disabled or at the safest available state while setting up.
3. Open the steering calibration controls in the GUI.
4. Follow the on-screen calibration prompts.
5. Check that the displayed steering position changes smoothly and in the correct direction.
6. Confirm that the centre and end positions are sensible before enabling normal FFB operation.

Do not force the wheel against a mechanical stop. Do not assume that a displayed angle is correct until the encoder resolution and mechanical ratio have been checked.

## 4. Encoder CPR, PPR and quadrature

**In the MazoWheel GUI, Encoder CPR means counts per motor turn = 4 × lines.**

| Encoder, mounted 1:1 on the motor shaft | Encoder CPR |
|---|---:|
| 600 PPR optical | 2400 |
| 1000 PPR optical | 4000 |
| 2000 PPR optical | 8000 |
| MT6701 in ABZ mode | 4096 |

Encoder terminology is not always used consistently by manufacturers and software.

- **Line cycles / PPR:** The number of electrical cycles or pulses specified by the encoder manufacturer for one encoder-shaft revolution. Check the datasheet to determine exactly what its PPR figure means.
- **Quadrature multiplier:** A decoding factor. Full quadrature decoding commonly counts four edges per line cycle.
- **Mechanical ratio:** The number of encoder-shaft revolutions for one steering-shaft revolution, when the encoder is driven through pulleys or gears.

For a system where the encoder turns four times for one steering-shaft revolution, and the encoder specification is 600 line cycles per encoder revolution:

`600 line cycles × 4 quadrature counts × 4:1 ratio = 9,600 counts per steering-shaft revolution`

This example assumes:
- The encoder's 600 figure is line cycles per encoder-shaft revolution.
- The firmware counts all four quadrature edges.
- The encoder makes four revolutions for one steering-shaft revolution.
- There is no additional scaling or division in the firmware.

If the encoder manufacturer already specifies counts per revolution after quadrature decoding, do not multiply by four again. Double-check the encoder datasheet and the GUI's CPR definition to avoid applying the quadrature multiplier twice.

## 5. Pulley / belt encoder check

For a pulley-mounted encoder:

1. Identify the pulley tooth counts or measured diameters.
2. Calculate the actual encoder-to-steering-shaft ratio.
3. Calculate the expected counts using the formula above.
4. The GUI field expects counts per **motor** turn. In a direct drive wheel, one motor turn is one steering-shaft turn.
5. With motor output disabled, mark the steering shaft and rotate it by hand exactly one full revolution, if the mechanical setup allows this safely.
6. Compare the measured count change with the expected value.
7. If the count is not close to the expected value, recheck the ratio, encoder PPR definition, quadrature mode, wiring and GUI CPR interpretation.

Do not use a hand-rotation test if the mechanism is not safe to move manually or if the controller instructions prohibit it.

## 6. Z / index channel

The Z channel is an index pulse. Some configurations do not use it for the steering-count method described above.

The [wiring diagrams](HARDWARE.md#wiring-diagrams) leave the Z wire unconnected. In that case turn off **Use the encoder Z wire (index pulse)** on the ODESC page of the GUI and save to the board. Leave the option on only if the Z wire is connected.

## 7. Invert steering

The GUI includes an **Invert Steering** option.

Use it only when the displayed steering direction is opposite to the physical wheel movement.

1. Move the wheel slightly by hand with motor output safely disabled.
2. Observe the steering indicator.
3. If the direction is reversed, enable Invert Steering.
4. Repeat the movement and confirm that the displayed direction now matches the physical movement.
5. Recheck calibration after changing direction settings.

Invert Steering changes the interpreted steering direction. It does not correct incorrect encoder wiring, electrical noise or an incorrect pulley ratio.

## 8. Game presets

MazoWheel includes game presets. Select the appropriate preset for the game being tested, then begin with conservative FFB settings.

Game behaviour can differ by title and version. A game may have its own steering range, wheel rotation, FFB strength and device-selection options. Check both the game and MazoWheel configuration when troubleshooting.

## 9. Record your working configuration

For useful beta reports, record:

- Controller model and PCB revision.
- Firmware and GUI versions.
- Motor model.
- Encoder model and datasheet PPR/CPR definition.
- Encoder mounting location.
- Pulley or gear ratio.
- Whether Z-index is enabled.
- Calibration result.
- Invert Steering state.
- Game and preset used.

Do not publish license information or other private activation data.
