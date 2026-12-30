# ScannerDeck Radar v4.4.0-20261229.5

Unified firmware release for ScannerDeck nodes.

## Highlights

- **LoRa links**: boards find each other more reliably across supported radio settings and report remaining airtime.
- **Routing**: a live direct local network or ESP-NOW route replaces a slower relayed route right away.
- **Multi-protocol radio**: improved receiving and forwarding across mesh and packet radio networks, with an additional fast long-range preset.
- **Repeater sharing**: linked boards can view what a repeater recently heard. Sending through a repeater is possible only when the user asks and that repeater allows it.
- **Visibility**: announcing a board on other radio networks is off by default.

## Compatibility and known issues

- The long-range packet networking mode now uses a standard radio header and does not communicate with earlier ScannerDeck builds that used the previous header.
- Amateur packet radio and the software-defined radio are receive-only by default. Amateur packet radio transmission requires a license.
- On the ESP32 DevKit Headless, turning on the Bluetooth companion uses most of the available memory and prevents cloud connections. Restart the board after enabling Bluetooth. This board has no LoRa radio.
- **ESP32 DevKit upgrade**: the partition layout changed after **v4.3.1-20261228.10**. Boards still on that version or earlier need a one-time full install over USB; erase the board first and set it up again. DevKit boards already running a later build with two app slots support Wi-Fi updates through the board's local web page.

## Tested boards

- ESP32-S3 LoRa OLED (SX1262, 915 MHz, 16 MB flash, 2 MB PSRAM)
- ESP32 DevKit Headless (ESP32-D0WD-V3, 4 MB flash)

Only these boards are marked **Tested**.

## Downloads

| File | Use |
| --- | --- |
| sd-v4.4.0-20261229.5-s3-factory.bin | ESP32-S3 LoRa OLED (SX1262, 915 MHz, 16 MB flash, 2 MB PSRAM), full image for fresh or erased boards. Flash at 0x0. |
| sd-v4.4.0-20261229.5-s3-app.bin | ESP32-S3 LoRa OLED (SX1262, 915 MHz, 16 MB flash, 2 MB PSRAM), app-only update. Flash at 0x10000. |
| sd-v4.4.0-20261229.5-devkit-factory.bin | ESP32 DevKit Headless (ESP32-D0WD-V3, 4 MB flash), full image for fresh or erased boards. Flash at 0x0. |
| sd-v4.4.0-20261229.5-devkit-app.bin | ESP32 DevKit Headless (ESP32-D0WD-V3, 4 MB flash), app-only update. Flash at 0x10000. |
| Separate bootloader, partition and boot_app0 files | Parts of the full images, at the offsets listed in board_profiles.json. Most users only need a factory or app image. |
| SHA256SUMS.txt | SHA-256 checksums for the files above. |

Easiest option: the Web Flasher at <https://flasher.scannerdeck.com/>, in a browser that supports USB serial connections.

Verify downloads: sha256sum -c SHA256SUMS.txt
