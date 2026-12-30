# ScannerDeck Radar

Documentation, board profiles, pre-built firmware, and a signed Android companion APK for **ScannerDeck Radar**: ESP32 LoRa-linked mmWave radar sensor nodes with a local Wi-Fi Hub web UI, BLE, GPS, touchscreen dashboards, and an optional Wi-Fi camera companion for live preview.

- Latest firmware release: <https://github.com/ScannerDeck/scannerdeck-radar/releases/latest>
- Web Flasher (flash from your browser): <https://flasher.scannerdeck.com/>
- Wiki: <https://scannerdeck.com/wiki>
- Community: <https://scannerdeck.com/community>
- Request a board or sensor: <https://scannerdeck.com/radar/request-device>

Current firmware: **v4.4.0-20261229.5**. Download the factory and app images for this version from the [latest release](https://github.com/ScannerDeck/scannerdeck-radar/releases/latest).

## What's in this repository

| Path | Contents |
| --- | --- |
| [`board_profiles.json`](board_profiles.json) | Supported boards, PlatformIO environment names, pin maps, display/GPS details, camera companion profiles |
| [`docs/RELEASE-v4.4.0-20261229.5.md`](docs/RELEASE-v4.4.0-20261229.5.md) | Changes and known issues in this release |
| [`docs/FLASHING.md`](docs/FLASHING.md) | How to flash pre-built firmware with the Web Flasher or `esptool` |
| [`docs/CAMERA-COMPANION-WIRING.md`](docs/CAMERA-COMPANION-WIRING.md) | Camera companion wiring, power gate, and endpoints |
| [`docs/ANDROID.md`](docs/ANDROID.md) | How to sideload the signed Android companion APK |
| `firmware/` | Pre-built `.bin` files and `SHA256SUMS.txt` |
| `android/` | Signed companion APK and `SHA256SUMS.txt` |

The firmware source code is not included in this repository.

## What it does

- **One unified firmware** for every supported radar board. Each node runs as an **RX hub**, a **TX sensor**, or **TX + Mesh Relay**, switchable at runtime.
- **mmWave radar sensing** over UART with boot-time sensor auto-detect and primary + secondary sensor fusion.
- **LoRa mesh** (SX1262) with multi-hop relay, keyed packet authentication, and optional AES-128 payload encryption.
- **Local Wi-Fi Hub UI** served by the node: radar scope, map, 3D view, setup wizard, node list, event log, outputs and dry-contact inputs. Works on your LAN with no cloud account.
- **BLE** provisioning and passive BLE scanning.
- **GPS** (built-in on some boards, or an external NMEA GPS).
- **Touchscreen dashboard** on boards with a TFT.
- **Camera companion**: a separate ESP32 camera board streams MJPEG live preview on port 81.

## Supported radar boards

| Board | Firmware environment | Chip | LoRa | Display | Status |
| --- | --- | --- | --- | --- | --- |
| ESP32-S3 LoRa OLED (SX1262, 915 MHz, 16 MB flash, 2 MB PSRAM) | `radar_unified` | ESP32-S3R2 | SX1262 + FEM | 0.96" OLED 128x64 | **Tested** |
| ESP32 DevKit Headless (ESP32-D0WD-V3, 4 MB flash) | `esp32_devkit` | ESP32-D0WD-V3 (v3.1) | none | none | **Tested** |
| ESP32-S3 LoRa OLED (V3 pinout, SX1262) | `heltec_v3` | ESP32-S3 | SX1262 | 0.96" OLED 128x64 | |
| ESP32-S3 LoRa GPS OLED | `lilygo_tbeam_supreme` | ESP32-S3 | SX1262 | SH1106 OLED 128x64, built-in GPS | |
| ESP32-S3 LoRa OLED (SX1262, 4 MB flash) | `lilygo_t3s3` | ESP32-S3 | SX1262 | OLED 128x64 | |
| ESP32-S3 Compact LoRa Headless (SX1262) | `xiao_esp32s3_lora` | ESP32-S3 | SX1262 | none | |
| ESP32-S3 DevKit Headless | `generic_esp32s3` | ESP32-S3 | optional external SX1262 | none | |
| ESP32-S3 Handheld Keyboard (SX1262, 16 MB flash, 8 MB PSRAM) | `lilygo_tdeck` | ESP32-S3 | SX1262 | 320x240 touch TFT | |
| ESP32 Touch LCD 2.8" (4 MB flash) | `cyd_2432s028` | ESP32 | optional external SX1262 | 320x240 touch TFT | |
| ESP32-S3 Touch LCD 4.3" (16 MB flash, 8 MB PSRAM) | `waveshare_s3_touch43` | ESP32-S3 | optional external SX1262 | 800x480 RGB touch LCD | |

Only **ESP32-S3 LoRa OLED (SX1262, 915 MHz, 16 MB flash, 2 MB PSRAM)** and **ESP32 DevKit Headless (ESP32-D0WD-V3, 4 MB flash)** are marked Tested. Other boards are supported by the firmware but have not been physically tested.

## Supported camera companion boards

| Board | Firmware environment |
| --- | --- |
| ESP32-S3 Compact Camera companion (primary) | `xiao_esp32s3_cam` |
| ESP32-CAM camera companion | `esp32_cam_aithinker` |
| ESP32-S3-CAM WROOM (camera companion) | `esp32s3_cam_wroom` |

## Pre-built firmware files

| Board | File |
| --- | --- |
| ESP32-S3 LoRa OLED (SX1262, 915 MHz, 16 MB flash, 2 MB PSRAM) — unified firmware, default profile | `firmware/scannerdeck-radar-unified.bin` |
| ESP32 DevKit Headless (ESP32-D0WD-V3, 4 MB flash) | `firmware/scannerdeck-radar-devkit.bin` |
| ESP32-S3 Handheld Keyboard (SX1262, 16 MB flash, 8 MB PSRAM) | `firmware/scannerdeck-radar-lilygo-tdeck.bin` |
| ESP32-S3 Compact Camera companion | `firmware/scannerdeck-cam-xiao-esp32s3.bin` |
| ESP32-CAM camera companion | `firmware/scannerdeck-cam-aithinker.bin` |
| ESP32-S3-CAM WROOM (camera companion) | `firmware/scannerdeck-cam-freenove-esp32s3.bin` |

The files in `firmware/` are app images (flash at `0x10000`). Only the ESP32-S3 LoRa OLED and ESP32 DevKit Headless files are on v4.4.0-20261229.5; the others are earlier builds. Factory images for fresh or erased boards (flash at `0x0`, which clears saved settings) are on the [latest release](https://github.com/ScannerDeck/scannerdeck-radar/releases/latest). The ESP32 DevKit partition layout changed after **v4.3.1-20261228.10**. Boards still on that version or earlier need a one-time full install over USB; erase the board first and set it up again. DevKit boards already running a later build with two app slots support Wi-Fi updates through the board's local web page.

Other radar board profiles are listed in [`board_profiles.json`](board_profiles.json) and can be flashed from the [Web Flasher](https://flasher.scannerdeck.com/).

## Supported sensors

- **HLK-LD2450** (24 GHz, multi-target X/Y tracking) — primary sensor
- **HLK-LD2412** and **HLK-LD2410 / LD2410C** (24 GHz presence)
- **HLK-LD2415H**, **OPS243-C**, and **C4001** (recognized by boot-time auto-detect)
- PIR, beam-break, and dry-contact inputs (AUX1–AUX4)

## Flashing

Easiest: open the **Web Flasher** in Chrome or Edge: <https://flasher.scannerdeck.com/>.

Or download firmware from the [latest release](https://github.com/ScannerDeck/scannerdeck-radar/releases/latest), or use a pre-built `.bin` from `firmware/`, and flash it with `esptool`. See [`docs/FLASHING.md`](docs/FLASHING.md).

### Hardware safety

- Attach the LoRa antenna **before** powering a LoRa board.
- On the ESP32-S3 LoRa OLED board, Vext (GPIO36) is **active LOW**.

## Android Companion App (APK)

A signed companion app for Android 8.0+ phones and tablets. Install [`android/scannerdeck-radar.apk`](android/scannerdeck-radar.apk) and follow [`docs/ANDROID.md`](docs/ANDROID.md). The same APK is linked from the [Web Flasher](https://flasher.scannerdeck.com/) page.

The app opens the off-grid Hub at the node's local address, Cloud Radar at <https://scannerdeck.com/radar/>, and can scan/connect over native BLE 5.0. Location sharing is **OFF by default**.

## Free locally, optional cloud membership

The **local node UI and LAN camera preview are free**. The optional **ScannerDeck Cloud Radar membership** adds remote cloud sync and web camera preview when you are away from your network. Local features do not require a membership.

Offline unlock codes (Setup → Node License, format `SD2-…`) raise the node limit from 2 to 5 / 15 / 50 and enable Satellite, Street, and floorplan map layers.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for bug reports, board/device requests, and documentation improvements.

## License

Documentation and board profiles are MIT licensed. Pre-built firmware binaries and the Android APK are © ScannerDeck. See [LICENSE](LICENSE).
