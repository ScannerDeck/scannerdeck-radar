# Flashing ScannerDeck Radar Firmware

Current firmware: **v4.4.0-20261229.5**.

- Latest release (factory and app images): <https://github.com/ScannerDeck/scannerdeck-radar/releases/latest>
- Web Flasher: <https://flasher.scannerdeck.com/>

Pre-built app images are also in [`firmware/`](../firmware/). Check them against [`firmware/SHA256SUMS.txt`](../firmware/SHA256SUMS.txt) before flashing.

## Option 1: Web Flasher (recommended)

1. Use Chrome or Edge on a computer (Web Serial is required).
2. Connect the board with a USB data cable.
3. Open <https://flasher.scannerdeck.com/>, pick your board, and click **Install**.
4. Choose the board's serial port when the browser asks.

## Option 2: esptool (command line)

Install esptool:

```bash
pip install esptool
```

| Board | File | `--chip` | Status |
| --- | --- | --- | --- |
| ESP32-S3 LoRa OLED (SX1262, 915 MHz, 16 MB flash, 2 MB PSRAM) — unified firmware | `scannerdeck-radar-unified.bin` | `esp32s3` | **Tested** |
| ESP32 DevKit Headless (ESP32-D0WD-V3, 4 MB flash) | `scannerdeck-radar-devkit.bin` | `esp32` | **Tested** |
| ESP32-S3 Handheld Keyboard (SX1262, 16 MB flash, 8 MB PSRAM) | `scannerdeck-radar-lilygo-tdeck.bin` | `esp32s3` | |
| ESP32-S3 Compact Camera companion | `scannerdeck-cam-xiao-esp32s3.bin` | `esp32s3` | |
| ESP32-CAM camera companion | `scannerdeck-cam-aithinker.bin` | `esp32` | |
| ESP32-S3-CAM camera companion | `scannerdeck-cam-freenove-esp32s3.bin` | `esp32s3` | |

Only **ESP32-S3 LoRa OLED (SX1262, 915 MHz, 16 MB flash, 2 MB PSRAM)** and **ESP32 DevKit Headless (ESP32-D0WD-V3, 4 MB flash)** are marked Tested.

### Flash offsets

- **Factory images** (fresh or erased boards) include the bootloader, partition table, and `boot_app0`. Flash them at offset `0x0`. This clears the board's saved settings and pairing.
- **App images** (updates) contain only the application. Flash them at offset `0x10000`. The `.bin` files in `firmware/` are app images. Only `scannerdeck-radar-unified.bin` and `scannerdeck-radar-devkit.bin` are on v4.4.0-20261229.5; the other files are earlier builds.

Factory images for v4.4.0-20261229.5 are on the [latest release](https://github.com/ScannerDeck/scannerdeck-radar/releases/latest).

The ESP32 DevKit partition layout changed after **v4.3.1-20261228.10**. Boards still on that version or earlier need a one-time full install over USB; erase the board first and set it up again. DevKit boards already running a later build with two app slots support Wi-Fi updates through the board's local web page.

Find the serial port (`/dev/ttyACM0` or `/dev/ttyUSB0` on Linux, `COM5` on Windows), then write the image for your board. Replace `<firmware>.bin` with the file for your board and `<chip>` with `esp32s3` (ESP32-S3 boards) or `esp32` (ESP32 DevKit Headless, ESP32-CAM, ESP32 Touch LCD 2.8"):

App image (update):

```bash
esptool --chip <chip> --port <port> --baud 921600 write-flash 0x10000 firmware/<firmware>.bin
```

Factory image (fresh or erased board):

```bash
esptool --chip <chip> --port <port> --baud 921600 write-flash 0x0 <factory>.bin
```

Verify checksums:

```bash
cd firmware && sha256sum -c SHA256SUMS.txt
```

## After flashing

- Radar node: join the node's setup Wi-Fi network (`SD-NODE-XXXX`) and open the node's setup address (`http://10.X.Y.1`, where X and Y are the last two bytes of the node's MAC address in decimal) to run setup, or use BLE provisioning.
- Camera companion: join `RADAR-CAM-SETUP` and open `http://192.168.4.1:81/wifi` to set Wi-Fi. See [CAMERA-COMPANION-WIRING.md](CAMERA-COMPANION-WIRING.md).

## Safety

- Attach the LoRa antenna **before** powering a LoRa board.
- If flashing does not start, hold the **BOOT** button while plugging in USB, then release it.
