# Board support and test status

This page records the current MazoWheel Direct Drive beta hardware scope and the results reported by beta testers.

## ODESC V4.2

- **Target:** ODESC V4.2, described as ODrive v3.6-based.
- **Status:** Successfully beta-tested.
- **Test result:** One external tester tested MazoWheel on an ODESC V4.2 setup and reported that it worked successfully.

This confirms a successful test on that tester's setup. It does not guarantee identical results on every ODESC revision, motor, encoder or power configuration.

## MKS ODrive Mini

- **Target:** MKS ODrive Mini.
- **Status:** Successfully beta-tested.
- **Test result:** One external tester tested MazoWheel on an MKS ODrive Mini setup and reported that it worked successfully.

This confirms a successful test on that tester's setup. It does not guarantee identical results on every MKS product revision, motor, encoder or power configuration.

## MKS XDrive Mini and MKS ODrive-S

- **Status:** Not tested yet.
- **Test result:** No beta tester has reported a result on these boards. Testers are welcome.
- **Wiring diagrams:** available for reference in [Hardware and wiring](HARDWARE.md#wiring-diagrams).

## ODrive v3.6 / XDrive with two motor outputs

- **Status:** Not tested yet. Supported since firmware 1.9.0.
- **Use:** motor and encoder on **M0**. Leave M1 empty: the firmware keeps it off.

## Supply voltage

The successful tests so far used 24 V. A 48 V supply (56 V boards only) has not been confirmed by a tester yet.

## Test coverage

Current reported external beta testing:

| Controller | External testers | Reported result |
|---|---:|---|
| ODESC V4.2 | 1 | Successful |
| MKS ODrive Mini | 1 | Successful |
| MKS XDrive Mini | 0 | Not tested yet |
| MKS ODrive-S | 0 | Not tested yet |
| ODrive v3.6 / XDrive (two motor outputs) | 0 | Not tested yet |

These are early beta results from individual hardware setups, not a certification of every board revision or possible hardware combination.

## Firmware compatibility

- Use only the firmware asset explicitly designated for the target board.
- Do not assume that ODESC and MKS firmware images are interchangeable.
- Do not infer connector pinout, motor phase order, encoder pins or flash address from a different board.
- Check release notes for any board-specific restrictions.

## Reporting a new board revision

When testing a new revision, provide:

1. Clear photos of both sides of the PCB.
2. Exact product name and revision printed on the board.
3. MCU marking, if readable.
4. Connector labels and the manufacturer's pinout, if available.
5. Firmware filename and version.
6. Results for USB detection, license activation, drive communication, motor operation and in-game FFB as separate checks.

A board should only be marked tested for a particular revision and configuration after the relevant tests have been completed and recorded.
