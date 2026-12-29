# RFID Data Collection System

## Overview

This project uses an ESP8266-based Arduino sketch to collect RFID card data and send records to Google Sheets. The main sketch also includes a keypad and an I²C LCD for local interaction. A separate sketch is provided for preparing cards in the original project.

![Illustrated RFID system showing the reader, controller, keypad, LCD and network connection](docs/system-illustration.png)

The illustration shows the roles and communication interfaces of the components. It is an original conceptual drawing, not a photograph or a pin-by-pin wiring guide. The LCD message is an example of text used by the sketch.

## What the system does

The controller waits for a tag, checks the scanned identifier against the list in the sketch and provides feedback on the LCD. For a recognized tag, the local interaction continues through the keypad and mode selection. The sketch uses the selected arrival or departure mode when it calls the spreadsheet upload function. A buzzer provides audible feedback during keypad interaction.

## Further reading

- [Design and interface notes](docs/design-notes.md)
- [Demonstration and verification checklist](docs/verification.md)

## Repository layout

| Path | Purpose |
| --- | --- |
| src/Read_Check_Data/ | Main Arduino sketch |
| src/WriteData/ | Separate card preparation sketch |
| integrations/Code.gs | Google Apps Script example |
| docs/ | Circuit illustrations, design notes and verification steps |

## Local configuration

Set the Wi-Fi values and Apps Script deployment ID in your local copy of the main sketch. Set the spreadsheet ID in Code.gs before deploying your own script. The included card identifiers and keypad value are synthetic examples. Install the libraries listed below through your Arduino environment. The original bundled libraries are not redistributed here.

The source uses `setInsecure()` for TLS. This prototype should not be deployed on a production network without certificate validation and a review of the service's access controls. Use test data and an isolated test sheet.

## Hardware design

![RFID reader circuit layout from the project book](docs/images/fig-4-4-reader-circuit.png)

*Reader circuit layout from the supplied Project Book, Figure 4.4 (printed page 36). This is the book's Fritzing-style design illustration.*

![System block diagram from the project book](docs/images/fig-3-1-system-blocks.png)

*System blocks from the supplied Project Book, Figure 3.1 (printed page 12).*

![Logical hardware connections](docs/hardware-design.svg)

The MFRC522 reader uses SPI. The LCD and keypad interface use I²C in the main sketch. The ESP8266 connects to Wi-Fi for the spreadsheet integration. The drawing shows interfaces, and the exact board pin mapping should be checked against the original sketch and wiring before assembling hardware.

See the [project book figures](docs/project-book-figures.md) for the card-writing circuit, reading flow and component pictures. The figures are cropped from the supplied book. Their original figure numbers and credits are retained in the captions.

## Data flow

![Data flow](docs/data-flow.svg)

The main sketch initializes the peripherals, handles local input and card data, and uploads records through the spreadsheet integration. The original sketch contains functions named uploadData, clearData and getkeys.

## Development environment

- Arduino IDE with the ESP8266 board package
- MFRC522, SPI, Wire, Keypad, Keypad_I2C and LiquidCrystal_I2C libraries
- ESP8266WiFi and HTTPSRedirect for the connected portion

Use your own configuration for network and spreadsheet access. Avoid committing passwords, personal records or live service URLs.

## Demonstration checklist

- Confirm the local display and keypad respond.
- Use an authorized test card and test records.
- Check that the expected test record appears in the intended sheet.
- Record a short demonstration with personal identifiers hidden.

## Limitations

The documentation is based on the supplied source and project notes. The hardware and live spreadsheet connection were not run during this review. Verify the board model, pin assignments and service configuration against your working setup.
