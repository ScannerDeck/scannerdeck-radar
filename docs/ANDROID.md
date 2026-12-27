# ScannerDeck Radar Android Companion App

The signed Android companion app is a free pre-built install file for phones and tablets. It is not radar-node firmware.

| Item | Value |
| --- | --- |
| Package | `com.scannerdeck.radar` |
| Android | 8.0+ (`minSdk` 26 / `targetSdk` 34) |
| Size | ~42 KB (43,032 bytes) |
| File | [`android/scannerdeck-radar.apk`](../android/scannerdeck-radar.apk) |
| SHA-256 | `6ff2e836e32199bbc7bf70d0397766d3e1e15667d994888f4543082425b4160d` |

Downloads:

- This repository: [`android/scannerdeck-radar.apk`](../android/scannerdeck-radar.apk)
- Web Flasher page: <https://scannerdeck.com/radar/flasher>

Check the file against [`android/SHA256SUMS.txt`](../android/SHA256SUMS.txt) before installing.

## Features

- **Off-grid Hub Wi-Fi**: open the local Hub at `http://192.168.4.1/` or a LAN IP.
- **Cloud Radar**: <https://scannerdeck.com/radar/>
- **Native BLE 5.0** scan and connect to the ScannerDeck GATT service (`5c4e0001-...`), with Nordic UART fallback.
- **Local alert notifications**.
- **Location sharing is OFF by default**. The app never reads the phone GPS and denies WebView geolocation.

## Sideload on Android and Samsung Galaxy

1. On the Android device, download [`android/scannerdeck-radar.apk`](../android/scannerdeck-radar.apk) (or the APK from the [Web Flasher](https://scannerdeck.com/radar/flasher) page).
2. Optional: copy the file to a computer and confirm the SHA-256 matches the checksum above.
3. Open the downloaded APK from Files, My Files, or the browser download list.
4. If Android asks, allow installs from that app:
   - Stock Android: **Settings → Apps → Special app access → Install unknown apps**, then enable the browser or Files app you used.
   - Samsung Galaxy: **Settings → Security and privacy → More security settings → Install unknown apps**, or **Settings → Apps → ⋮ → Special access → Install unknown apps**. Enable the browser, My Files, or Files app you used.
5. Tap **Install**, then open **ScannerDeck Radar**.
6. Grant Bluetooth / nearby-device and notification permissions when prompted so BLE scan and local alerts can work.

Play Protect may ask to scan a sideloaded APK. That prompt is expected for apps installed outside the Play Store.

## Verify the checksum

On Linux or macOS:

```bash
cd android && sha256sum -c SHA256SUMS.txt
```

On Windows PowerShell:

```powershell
Get-FileHash android\scannerdeck-radar.apk -Algorithm SHA256
```

The hash must be `6ff2e836e32199bbc7bf70d0397766d3e1e15667d994888f4543082425b4160d`.
