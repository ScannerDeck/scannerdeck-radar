# ScannerDeck Radar

Documentation, board profiles, pre-built firmware, and a signed Android companion APK for **ScannerDeck Radar**: ESP32 LoRa-linked mmWave radar sensor nodes with a local Wi-Fi Hub web UI, BLE, GPS, touchscreen dashboards, and an optional Wi-Fi camera companion for live preview.

- Web Flasher (flash from your browser): <https://scannerdeck.com/radar/flasher>
- Wiki: <https://scannerdeck.com/wiki>
- Community: <https://scannerdeck.com/community>
- Request a board or sensor: <https://scannerdeck.com/radar/request-device>

## What's in this repository

| Path | Contents |
| --- | --- |
| [`board_profiles.json`](board_profiles.json) | Supported boards, PlatformIO environment names, pin maps, display/GPS details, camera companion profiles |
| [`docs/FLASHING.md`](docs/FLASHING.md) | How to flash pre-built firmware with the Web Flasher or `esptool` |
| [`docs/CAMERA-COMPANION-WIRING.md`](docs/CAMERA-COMPANION-WIRING.md) | Camera companion wiring, power gate, and endpoints |
| [`docs/ANDROID.md`](docs/ANDROID.md) | How to sideload the signed Android companion APK |
| `firmware/` | Pre-built `.bin` files and `SHA256SUMS.txt` |
| `android/` | Signed companion APK and `SHA256SUMS.txt` |

The firmware source code is not included in this repository.

## What it does

- **One unified firmware** for every supported radar board. Each node runs as **RX hub (N0)**, **TX sensor (N1–N16)**, or **TX + Mesh Relay**, switchable at runtime.
- **mmWave radar sensing** over UART with boot-time sensor auto-detect and primary + secondary sensor fusion.
- **LoRa mesh** (SX1262) with multi-hop relay, keyed packet authentication, and optional AES-128 payload encryption.
- **Local Wi-Fi Hub UI** served by the node: radar scope, map, 3D view, setup wizard, node list, event log, outputs and dry-contact inputs. Works on your LAN with no cloud account.
- **BLE** provisioning and passive BLE scanning.
- **GPS** (built-in on some boards, or an external NMEA GPS).
- **Touchscreen dashboard** on boards with a TFT.
- **Camera companion**: a separate ESP32 camera board streams MJPEG live preview on port 81.

## Supported radar boards

| Board | Firmware environment | Chip | LoRa | Display |
| --- | --- | --- | --- | --- |
| Heltec WiFi LoRa 32 V4-R2 | `radar_unified` | ESP32-S3R2 | SX1262 + FEM | 0.96" OLED 128x64 |
| Heltec WiFi LoRa 32 V3 | `heltec_v3` | ESP32-S3 | SX1262 | 0.96" OLED 128x64 |
| LilyGO T-Beam Supreme | `lilygo_tbeam_supreme` | ESP32-S3 | SX1262 | SH1106 OLED 128x64, built-in GPS |
| LilyGO T3-S3 | `lilygo_t3s3` | ESP32-S3 | SX1262 | OLED 128x64 |
| Seeed XIAO ESP32-S3 + Wio-SX1262 | `xiao_esp32s3_lora` | ESP32-S3 | Wio-SX1262 | none |
| Generic ESP32-S3 DevKit | `generic_esp32s3` | ESP32-S3 | optional external SX1262 | none |
| LilyGO T-Deck / T-Deck Plus | `lilygo_tdeck` | ESP32-S3 | SX1262 | 320x240 touch TFT |
| ESP32-2432S028 "Cheap Yellow Display" (CYD) | `cyd_2432s028` | ESP32 | optional external SX1262 | 320x240 touch TFT |
| Waveshare ESP32-S3 Touch LCD 4.3" | `waveshare_s3_touch43` | ESP32-S3 | optional external SX1262 | 800x480 RGB touch LCD |

## Supported camera companion boards

| Board | Firmware environment |
| --- | --- |
| Seeed Studio XIAO ESP32-S3 Sense (primary) | `xiao_esp32s3_cam` |
| AI-Thinker ESP32-CAM | `esp32_cam_aithinker` |
| Freenove ESP32-S3-CAM (WROOM) | `esp32s3_cam_wroom` |

## Pre-built firmware files

| Board | File |
| --- | --- |
| Heltec WiFi LoRa 32 V4-R2 (unified firmware, default profile) | `firmware/scannerdeck-radar-unified.bin` |
| LilyGO T-Deck / T-Deck Plus | `firmware/scannerdeck-radar-lilygo-tdeck.bin` |
| Seeed XIAO ESP32-S3 Sense camera companion | `firmware/scannerdeck-cam-xiao-esp32s3.bin` |
| AI-Thinker ESP32-CAM camera companion | `firmware/scannerdeck-cam-aithinker.bin` |
| Freenove ESP32-S3-CAM camera companion | `firmware/scannerdeck-cam-freenove-esp32s3.bin` |

Other radar board profiles are listed in [`board_profiles.json`](board_profiles.json) and can be flashed from the [Web Flasher](https://scannerdeck.com/radar/flasher).

## Supported sensors

- **HLK-LD2450** (24 GHz, multi-target X/Y tracking) — primary sensor
- **HLK-LD2412** and **HLK-LD2410 / LD2410C** (24 GHz presence)
- **HLK-LD2415H**, **OPS243-C**, and **DFRobot C4001** (recognized by boot-time auto-detect)
- PIR, beam-break, and dry-contact inputs (AUX1–AUX4)

## Flashing

Easiest: open the **Web Flasher** in Chrome or Edge: <https://scannerdeck.com/radar/flasher>.

Or flash a pre-built `.bin` from `firmware/` with `esptool`. See [`docs/FLASHING.md`](docs/FLASHING.md).

### Hardware safety

- Attach the LoRa antenna **before** powering a LoRa board.
- On the Heltec V4-R2, Vext (GPIO36) is **active LOW**.

## Android Companion App (APK)

A signed companion app for Android 8.0+ phones and tablets, including Samsung Galaxy devices. Install [`android/scannerdeck-radar.apk`](android/scannerdeck-radar.apk) and follow [`docs/ANDROID.md`](docs/ANDROID.md). The same APK is linked from the [Web Flasher](https://scannerdeck.com/radar/flasher) page.

The app opens the off-grid Hub at `http://192.168.4.1/` or a LAN IP, Cloud Radar at <https://scannerdeck.com/radar/>, and can scan/connect over native BLE 5.0. Location sharing is **OFF by default**.

## Free locally, optional cloud membership

The **local node UI and LAN camera preview are free**. The optional **ScannerDeck Cloud Radar membership** adds remote cloud sync and web camera preview when you are away from your network. Local features do not require a membership.

Offline unlock codes (Setup → Node License, format `SD2-…`) raise the node limit from 2 to 5 / 15 / 50 and enable Satellite, Street, and floorplan map layers.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for bug reports, board/device requests, and documentation improvements.

## License

Documentation and board profiles are MIT licensed. Pre-built firmware binaries and the Android APK are © ScannerDeck. See [LICENSE](LICENSE).
