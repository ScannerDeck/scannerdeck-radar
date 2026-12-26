# Flashing ScannerDeck Radar Firmware

Pre-built firmware images are in [`firmware/`](../firmware/). Check them against [`firmware/SHA256SUMS.txt`](../firmware/SHA256SUMS.txt) before flashing.

## Option 1: Web Flasher (recommended)

1. Use Chrome or Edge on a computer (Web Serial is required).
2. Connect the board with a USB data cable.
3. Open <https://scannerdeck.com/radar/flasher>, pick your board, and click **Install**.
4. Choose the board's serial port when the browser asks.

## Option 2: esptool (command line)

Install esptool:

```bash
pip install esptool
```

| Board | File | `--chip` |
| --- | --- | --- |
| Heltec WiFi LoRa 32 V4-R2 (unified firmware) | `scannerdeck-radar-unified.bin` | `esp32s3` |
| LilyGO T-Deck / T-Deck Plus | `scannerdeck-radar-lilygo-tdeck.bin` | `esp32s3` |
| Seeed XIAO ESP32-S3 Sense camera companion | `scannerdeck-cam-xiao-esp32s3.bin` | `esp32s3` |
| AI-Thinker ESP32-CAM camera companion | `scannerdeck-cam-aithinker.bin` | `esp32` |
| Freenove ESP32-S3-CAM camera companion | `scannerdeck-cam-freenove-esp32s3.bin` | `esp32s3` |

The `.bin` files in `firmware/` are **application images**. Flash them at offset `0x10000`. They do not include the bootloader, partition table, or `boot_app0`.

Fresh or erased boards should be flashed once with the [Web Flasher](https://scannerdeck.com/radar/flasher), which writes the bootloader, partition table, and `boot_app0` automatically. After that, use esptool to write app-only `.bin` updates at `0x10000`.

Find the serial port (`/dev/ttyACM0` or `/dev/ttyUSB0` on Linux, `COM5` on Windows), then write the image for your board. Replace `<firmware>.bin` with the file for your board and `<chip>` with `esp32s3` (ESP32-S3 boards) or `esp32` (AI-Thinker ESP32-CAM, CYD):

```bash
esptool --chip <chip> --port <port> --baud 921600 write-flash 0x10000 firmware/<firmware>.bin
```

Verify checksums:

```bash
cd firmware && sha256sum -c SHA256SUMS.txt
```

## After flashing

- Radar node: join the `RADAR-SETUP` Wi-Fi network and open `http://192.168.4.1` to run setup, or use BLE provisioning.
- Camera companion: join `RADAR-CAM-SETUP` and open `http://192.168.4.1:81/wifi` to set Wi-Fi. See [CAMERA-COMPANION-WIRING.md](CAMERA-COMPANION-WIRING.md).

## Safety

- Attach the LoRa antenna **before** powering a LoRa board.
- If flashing does not start, hold the **BOOT** button while plugging in USB, then release it.
