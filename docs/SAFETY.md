# Safety

MazoWheel Direct Drive is beta software controlling a motor capable of producing substantial torque. Incorrect wiring, configuration or mechanical installation can cause injury, fire or equipment damage.

Read and follow the controller, motor, power-supply and brake-resistor manufacturers' safety instructions. If you are not confident working with motor power electronics, ask a qualified person to inspect the setup.

## Electrical safety

- Disconnect the DC supply before changing wiring.
- Never connect or disconnect motor phase wires while the controller is powered.
- Verify supply polarity and voltage before applying power.
- Never connect more than 28 V to a 24 V version board. Use 48 V only on a 56 V version board and only with the brake resistor connected.
- Use wiring, connectors and fuses rated for the expected current.
- Prevent exposed conductors and loose wire strands.
- Do not touch power electronics or resistor terminals while energized.
- Allow capacitors to discharge according to the controller manufacturer's instructions before handling the board.
- Use the brake resistor specified for the controller. Confirm its resistance, power rating, mounting and thermal requirements from the manufacturer.
- A brake resistor is strongly recommended for the described beta setup where regenerative energy may raise the DC bus voltage. Follow the controller manufacturer's requirements.

## Mechanical safety

- Secure the motor and wheel base firmly before testing.
- Keep fingers, hair, clothing, cables and tools away from rotating parts.
- Check that the wheel can move through its intended range without trapping cables or hitting people or objects.
- Do not test a loose motor or an unsecured steering assembly.
- Keep bystanders away during initial tests.

## First tests

- Begin with conservative settings and low output.
- Keep an accessible means of removing motor power.
- Do not hold the wheel tightly during an unknown or unexpected torque test.
- Stop immediately if the motor moves unexpectedly, oscillates violently, overheats, smells unusual or produces abnormal noise.
- Do not continue testing while a controller fault is active.
- Recheck calibration and steering direction before enabling stronger FFB.

## Thermal safety

Motor, controller, wiring and brake resistor temperatures can rise during operation. Provide suitable ventilation and clearance. Do not touch a hot brake resistor. Stop testing if any component exceeds its manufacturer's specified temperature limits.

## Beta software warning

MazoWheel Direct Drive is beta software. It may contain bugs, incomplete features or hardware-specific limitations. Use it at your own risk and do not leave an active test system unattended.

The developer does not claim that every board revision, motor, encoder, power supply or game is supported. Verify your exact hardware before use.
