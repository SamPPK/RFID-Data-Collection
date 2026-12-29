# RFID demonstration and verification

These are proposed checks. Record the actual result and evidence when running them.

| Check | Procedure | Expected observation |
| --- | --- | --- |
| Startup | Start the controller with a test configuration | LCD progresses through connection prompts and reaches the scan prompt when connected |
| Reader | Present an authorized test tag from the configured test list | The sketch reports a recognized card |
| Unlisted tag | Present a test tag absent from the test list | The LCD reports an invalid card |
| Keypad | Enter the configured test input | Key presses produce feedback and the local check determines whether the mode prompt appears |
| Arrival | Select the mode that produces the arrival A0 range | The arrival branch calls the upload routine |
| Departure | Select the mode that produces the departure A0 range | The departure branch calls the upload routine |
| Spreadsheet | Inspect a dedicated test sheet after each upload | The intended test record appears in the intended destination |
| Network failure | Disconnect the test network and observe startup or upload behavior | Record the displayed status and whether the controller can recover |

## Evidence to collect

Capture the board and peripherals, the LCD at the scan prompt, and a test sheet row with identifiers obscured. Record the board variant, library versions and any deviations from the expected behavior. Keep credentials and real card data out of screenshots and commits.

## Before sharing

Review both sketches, configuration files and the original project notes for secrets. Replace live values with placeholders in the public copy. Keep the working private configuration outside the repository.
