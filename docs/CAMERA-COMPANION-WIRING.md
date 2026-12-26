# ScannerDeck Radar — Camera Companion Wiring (Live Preview Only)

Scope: optional Wi-Fi camera companion board for ScannerDeck Radar nodes. **Live preview only** — no event capture, no SD/local storage, no USB drive support.

The camera board is a separate companion that runs its own MJPEG server on **port 81**. The radar node (Heltec V4 or any unified/touchscreen profile) only stores the camera's base URL (`cam_url`) and, optionally, switches the camera's 5 V through a P-MOSFET on **OUT1**. The radar node **never proxies video**: the browser loads `<cam_url>/stream` or `<cam_url>/capture` directly from the camera board, so the node's port-80 web server, LoRa RX/TX timing and mmWave UART loop are untouched.

## Supported camera companion boards

| PlatformIO env | Build flag | Board | Chip / memory | Sensor | USB |
| --- | --- | --- | --- | --- | --- |
| `xiao_esp32s3_cam` | `-DCAM_BOARD_XIAO_S3=1` | **Seeed XIAO ESP32-S3 Sense** (primary piggyback) | ESP32-S3, 8 MB flash, 8 MB OPI PSRAM | OV2640 / OV3660 / OV5640 (auto-detected) | USB-C |
| `esp32_cam_aithinker` | `-DCAM_BOARD_AI_THINKER=1` | AI-Thinker ESP32-CAM | ESP32, 4 MB flash, 4 MB PSRAM | OV2640 | none (FTDI / MB adapter) |
| `esp32s3_cam_wroom` | `-DCAM_BOARD_ESP32S3_CAM=1` | Freenove / ESP32-S3-CAM WROOM | ESP32-S3, 8 MB flash, 8 MB OPI PSRAM | OV2640 / OV3660 (auto-detected) | USB-C |

Pre-built firmware for each camera board is in [`firmware/`](../firmware/):

| Board | Firmware file |
| --- | --- |
| Seeed XIAO ESP32-S3 Sense | `firmware/scannerdeck-cam-xiao-esp32s3.bin` |
| AI-Thinker ESP32-CAM | `firmware/scannerdeck-cam-aithinker.bin` |
| Freenove / ESP32-S3-CAM WROOM | `firmware/scannerdeck-cam-freenove-esp32s3.bin` |

Flash it with the browser Web Flasher (<https://scannerdeck.com/radar/flasher>) or with `esptool`. See [FLASHING.md](FLASHING.md).

## Camera endpoints (port 81, esp_http_server pinned to Core 1)

| Endpoint | Result |
| --- | --- |
| `GET /stream` | MJPEG live stream, `multipart/x-mixed-replace; boundary=frame`, CORS `*`. Default VGA 640x480, JPEG quality 12 |
| `GET /capture` | Single JPEG snapshot, `image/jpeg`, CORS `*` |
| `GET /status` | `{"ok":true,"board":"...","sensor":"...","ip":"...","stream_url":"http://<ip>:81/stream","capture_url":"http://<ip>:81/capture",...}` |
| `GET /` | Tiny preview page |
| `GET/POST /wifi` | First-time Wi-Fi setup |

Wi-Fi: joins the saved network (STA, stored in NVS namespace `cam_wifi`). If none is saved or it cannot connect, it opens the setup AP **RADAR-CAM-SETUP**; join it and open `http://192.168.4.1:81/wifi`. On the LAN it also answers as **radar-cam.local** (mDNS). If you run more than one camera, use each camera's IP address instead of the mDNS name.

## Internal camera pin maps (DVP, handled entirely on the camera board)

### Seeed XIAO ESP32-S3 Sense (matches Seeed wiki "Camera Usage for Sense Version")

| Signal | GPIO | Signal | GPIO |
| --- | --- | --- | --- |
| XCLK | 10 | Y4 | 18 |
| SIOD (SDA) | 40 | Y3 | 17 |
| SIOC (SCL) | 39 | Y2 | 15 |
| Y9 | 48 | VSYNC | 38 |
| Y8 | 11 | HREF | 47 |
| Y7 | 12 | PCLK | 13 |
| Y6 | 14 | PWDN | -1 (not connected) |
| Y5 | 16 | RESET | -1 (not connected) |

These pins are on the Sense expansion board connector; nothing is wired by hand.

### AI-Thinker ESP32-CAM (OV2640)

| Signal | GPIO | Signal | GPIO |
| --- | --- | --- | --- |
| PWDN | 32 | Y5 | 21 |
| RESET | -1 | Y4 | 19 |
| XCLK | 0 | Y3 | 18 |
| SIOD | 26 | Y2 | 5 |
| SIOC | 27 | VSYNC | 25 |
| Y9 | 35 | HREF | 23 |
| Y8 | 34 | PCLK | 22 |
| Y7 | 39 | | |
| Y6 | 36 | | |

Note: GPIO 4 is the bright flash LED and the microSD pins are not used (no SD support in this firmware). GPIO 0 must be pulled to GND only while flashing through an FTDI adapter.

### Freenove / ESP32-S3-CAM WROOM

| Signal | GPIO | Signal | GPIO |
| --- | --- | --- | --- |
| PWDN | -1 | Y5 | 10 |
| RESET | -1 | Y4 | 8 |
| XCLK | 15 | Y3 | 9 |
| SIOD | 4 | Y2 | 11 |
| SIOC | 5 | VSYNC | 6 |
| Y9 | 16 | HREF | 7 |
| Y8 | 17 | PCLK | 13 |
| Y7 | 18 | | |
| Y6 | 12 | | |

## Piggyback wiring to the radar node (Heltec V4 or other unified board)

Only 2 wires are required; 3–4 if you want switched camera power.

| Camera board pin | Connect to | Notes |
| --- | --- | --- |
| **5V** | Regulated **5 V rail with >= 1 A headroom** (shared USB-C 5 V / buck converter output) | Never power the camera from the Heltec 3.3 V regulator. For the switched option, feed 5 V through the P-MOSFET instead (below). |
| **GND** | Radar node GND | Common ground is required. |
| *(optional)* P-MOSFET gate | Radar node **OUT1 = GPIO 38** (Heltec V4) | Only used when `cam_en` is enabled and `cam_url` is set. |
| *(optional)* TRIG | not used | Live preview only; no event capture. |

### Optional zero-idle power switching (battery / solar nodes)

High-side switch with a logic-level **P-channel MOSFET** (e.g. AO3401 or similar):

- MOSFET **Source** -> regulated 5 V rail
- MOSFET **Drain** -> camera board 5V pin
- MOSFET **Gate** -> Heltec OUT1 / GPIO 38
- **100 kOhm pull-up resistor from Gate to Source (5 V)** so the camera stays OFF while the GPIO floats or boots
- Common GND between rail, radar node and camera

Polarity: a P-MOSFET turns ON when its gate is pulled LOW, so the default `cam_active_low = true` drives GPIO 38 LOW to power the camera and HIGH to turn it off.

Firmware rules (so GPIO 38 is never toggled unexpectedly):

- Defaults: `cam_url = ""`, `cam_en = false`. With these, OUT1 / GPIO 38 behaves exactly as before (normal relay output).
- The gate is driven **only when `cam_en` is true AND `cam_url` is non-empty**. While reserved, OUT1 relay rules / manual toggles on OUT1 are ignored.
- When the camera is removed or `cam_en` is turned off, the gate is driven to the OFF level and OUT1 stays at that OFF level until the next OUT1 command (so an active-low P-MOSFET is not switched back on by OUT1 idle LOW).
- OUT1 on other boards: heltec_v3 GPIO 38, lilygo_tbeam_supreme GPIO 38, lilygo_t3s3 GPIO 38, xiao_esp32s3_lora GPIO 3, generic_esp32s3 GPIO 38. Boards whose OUT1 is -1 (lilygo_tdeck, cyd_2432s028, waveshare_s3_touch43) cannot power-gate; leave `cam_en` off and power the camera directly.
- Without the MOSFET, wire camera 5V straight to the 5 V rail and leave **Camera Power** unchecked.

## Antenna clearance

- Keep the camera board's 2.4 GHz Wi-Fi antenna **at least 25–30 mm** away from the 915 MHz LoRa antenna, and orient it **90 degrees (orthogonal)** to the LoRa antenna so 28 dBm LoRa TX does not de-sense Wi-Fi.
- XIAO ESP32-S3 Sense: use the included **U.FL** external antenna and route its pigtail to the opposite side of the enclosure from the LoRa antenna.
- AI-Thinker ESP32-CAM: PCB antenna by default (IPEX selectable by moving the 0-ohm resistor). Keep the PCB antenna end pointing away from the LoRa antenna.
- Freenove ESP32-S3-CAM: PCB antenna; same spacing rule.
- Always attach the LoRa antenna before powering the radar node.

## Mounting

- **XIAO ESP32-S3 Sense (21 x 17.8 mm):** piggyback on the node carrier using its **castellated edge pads** soldered to a small carrier, or a 2.54 mm header strip, held with **M2 nylon standoffs**. Only 5V, GND (and optionally the gate wire) leave the camera board.
- **AI-Thinker ESP32-CAM (40 x 27 mm) / ESP32-S3-CAM (~55 x 28 mm):** mount beside the radar node PCB on **2.54 mm female header + nylon standoffs**, camera lens facing the same direction as the radar sensor.
- Keep the camera ribbon cable away from the LoRa antenna feed.
- Use a weatherproof enclosure window (clear polycarbonate) in front of the lens for outdoor nodes; avoid pointing IR/flash LEDs into the window (reflections). The AI-Thinker flash LED is not driven by this firmware.

## Radar node settings (Device Web UI -> SETUP -> SYSTEM -> CAMERA LIVE PREVIEW)

- **Camera URL**: `http://<camera-ip>:81` or `http://radar-cam.local:81` (max 96 chars). Saved in NVS.
- **Live Stream** shows `<cam_url>/stream`; **Snapshot** shows `<cam_url>/capture?t=<time>`; **Stop** clears the view.
- **Camera Power gate on OUT1**: sets `cam_en`. **Active-low gate** sets `cam_active_low` (default on).
- The card stays collapsed on nodes with no Camera URL.
- API: `GET/POST /api/config` fields `cam_url`, `cam_en`, `cam_active_low`; `GET /api/status` includes `cam_url`, `cam_en`, `cam_power_on`.
- Settings are stored as separate NVS keys (`cam_url`, `cam_en`, `cam_al`), so the saved config blob from older firmware still loads unchanged. Reset Config and Factory Default clear them.
