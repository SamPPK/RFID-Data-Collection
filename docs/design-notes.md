# RFID system design notes

## Component roles

| Component | Role in the supplied sketch | Interface |
| --- | --- | --- |
| ESP8266 | Runs the main loop and communicates with the network | Wi-Fi, SPI, I²C and local GPIO |
| MFRC522 | Detects a tag and supplies its identifier | SPI |
| 4 × 4 keypad with PCF8574 | Accepts local keypad input | I²C, address 0x20 |
| 16 × 2 LCD | Displays prompts and status messages | I²C, address 0x27 |
| Buzzer | Provides audible keypad feedback | GPIO15 in the sketch |
| Mode-selection input | Selects the arrival or departure branch | Analog input A0 |

The sketch reads A0 and checks ranges to select a mode. The physical circuit that produces those analog values is not established by the source reviewed here. Confirm it against the original build before wiring it.

## Connections and power

![Interface overview](hardware-design.svg)

The reader is initialized using SPI. The sketch explicitly assigns GPIO0 to reader reset and GPIO2 to chip select. These are GPIO numbers. Board labels such as D3 and D4 depend on the ESP8266 board model. The SPI and I²C initialization calls use the board package defaults, so confirm the selected board variant before translating them into physical header positions.

The project book's Table 4.1 (printed page 32) gives the following reader connections for the NodeMCU board. The reset and select entries agree with the main sketch's GPIO constants.

| MFRC522 label | NodeMCU label | Role |
| --- | --- | --- |
| SDA | D4 | SPI chip select |
| SCK | D5 | SPI clock |
| MISO | D6 | Reader to controller |
| MOSI | D7 | Controller to reader |
| GND | GND | Common ground |
| RST | D3 | Reader reset |
| 3.3V | 3.3V | Reader supply |

The reader's SDA label is used for chip select in this SPI connection. The book's table describes the reader connection only. Check the LCD and keypad bus voltage and board pin assignments separately.

Check each module's supply and logic-level requirements against its own documentation. In particular, the ESP8266 uses 3.3 V logic and some LCD backpacks have pull-ups to their supply voltage. Check the bus voltage and use appropriate level shifting where required. Connect a common ground. The illustration does not specify power wiring.

## Runtime sequence

![Record flow](data-flow.svg)

1. Initialize the buses, local display, keypad and network connection.
2. Wait for the reader to detect a tag and read its identifier.
3. Compare the identifier with the list held in the sketch. The display reports whether it matched.
4. For a recognized tag, process the local keypad interaction and mode selection.
5. Call `uploadData()` for the selected mode and show the result on the LCD.

The sketch contains a local keypad check and a hard-coded list. These are prototype mechanisms. Do not publish real identifiers, keypad values, Wi-Fi credentials or live service endpoints. Use synthetic records for demonstrations.

## Source organization

`Read_Check_Data.ino` contains initialization, the reader loop, keypad handling and upload logic. `WriteData.ino` is a separate sketch and is not executed by the main program. The supplied library folder contains third-party code. Record the versions used in a clean repository and check their licenses before redistribution.

## Design boundaries

The source establishes the software interfaces and control flow. It does not establish the full physical wiring, power arrangement or a tested cloud deployment. The drawings are conceptual. The live spreadsheet and physical hardware were not tested during this documentation review.
