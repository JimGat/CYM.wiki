# Classic CYD (ESP32-2432S028R) Support

CYM firmware runs on the **ESP32-2432S028R** — commonly called the "Classic CYD" or "Cheap Yellow Display (2USB variant)". This is the original dual-USB ESP32 board that started the CYD ecosystem. CYM ships a board-specific build for it (`CYM-CYD2USB`), but the Classic CYD has significant hardware differences from the primary target board (NM-CYD-C5) that result in **reduced functionality**. This page documents exactly what changes and why.

> **Boot indicator:** When CYM boots on a Classic CYD, the splash screen shows `Classic CYD - reduced functionality` in amber below the version number as a permanent reminder that you are not on the full-featured build.

---

## Hardware Overview

| Spec | NM-CYD-C5 (primary) | Classic CYD / CYD2USB |
|------|---------------------|-----------------------|
| SoC | ESP32-C5 (RISC-V, single-core, 240 MHz) | ESP32-WROOM-32 (Xtensa LX6, **dual-core**, 240 MHz) |
| WiFi | WiFi 6 — **2.4 + 5 GHz dual-band** | WiFi 4 — **2.4 GHz only** |
| BLE | Bluetooth 5 | Bluetooth 4.2 |
| Flash | 16 MB | **4 MB** |
| PSRAM | 8 MB | **none** |
| 802.15.4 | Yes (Zigbee / Thread scanner) | **No** |
| Display | 2.8" ST7789 240x320 | 2.8" ILI9341 240x320 |
| Touch | XPT2046 resistive | XPT2046 resistive |
| LED | WS2812 NeoPixel (GPIO 27) | Common-anode RGB (GPIO 4/16/17) |
| RF expansion | NM-RF-HAT via FPC2 connector | **No FPC connector** |
| Vibrator | Yes (SC8002B amp + ERM motor) | **No** |
| GPS | LP-UART (GPIO 4/5) | **Pin conflict — not usable** |
| SD card | Shared SPI bus | Separate HSPI bus |

---

## What Is Not Available on Classic CYD

These features are **absent** on Classic CYD due to missing hardware — no firmware workaround exists.

| Feature | Reason |
|---------|--------|
| **5 GHz WiFi scanning / wardriving** | ESP32-WROOM-32 is 2.4 GHz only |
| **Sub-GHz RF (CC1101)** — capture, replay, Z-Wave, band scope, jammer | No NM-RF-HAT expansion connector |
| **2.4 GHz ISM nRF24** — channel scan, sniffer, Futaba, jammer | No NM-RF-HAT expansion connector |
| **NFC / RFID (PN532)** — read, clone, emulate, key test | No NM-RF-HAT expansion connector |
| **Infrared (IR)** — capture, replay | No NM-RF-HAT expansion connector |
| **433 MHz OOK** — scan, capture, replay | No NM-RF-HAT expansion connector |
| **Zigbee / Thread scout** | No 802.15.4 radio on ESP32 |
| **Haptic feedback** | No vibrator motor or amp |
| **GPS** | GPIO conflict with SPI bus pins |

---

## What Is Available (Full Feature)

These features work the same as on NM-CYD-C5:

- WiFi attacks — Deauth, Evil Twin, KARMA, SAE Overflow, BlackOut
- Handshake capture (HCCAPX) and PCAP frame capture
- Wardriving (2.4 GHz WiFi + BLE — no 5 GHz)
- BLE scanning, GATT Walker, BT Lookout (Dee Dee Detector)
- Drone Detector (passive Remote ID scanner) and Drone Spoof
- Tracker Scanner (AirTag / SmartTag / Tile passive detection)
- Passive Observation System (OBS) — classifiers for AirTag, SmartTag, Tile, ESP-NOW, Drone Remote ID, Matter, HID, FastPair
- ESP-NOW listener / debugger
- BLE Blaster, BLE Spoof, BLE Duck (BlueDuck HID)
- Touch calibration (XPT2046, same 4-point flow as NM-CYD-C5)
- SD card capture for all wireless features
- OTA update via web flasher
- Go Dark mode
- WiGLE / WDG Wars wardrive upload (2.4 GHz data only)

---

## Reduced Buffer Sizes (No PSRAM)

The Classic CYD has no PSRAM. The NM-CYD-C5 uses 8 MB PSRAM for large data structures — on Classic CYD these are reduced to fit in the ESP32's ~99 KB of internal DRAM BSS. All reductions are guarded by `#if CONFIG_BOARD_HAS_PSRAM` so the NM-CYD-C5 retains full sizes.

| Buffer | NM-CYD-C5 | Classic CYD | Practical impact |
|--------|-----------|-------------|-----------------|
| WiFi scan / attack target list | 128 APs | **16 APs** | Busy venues with >16 visible APs show only the strongest 16 from a scan |
| BLE scan dedup window | 128 MACs | **16 MACs** | Dense venues: devices that scrolled out of the 16-entry window may re-appear in the BLE log |
| BT Lookout watchlist | 64 entries | **16 entries** | Max 16 devices/OUI entries in the Dee Dee Detector CSV watchlist |
| BT Lookout cooldown slots | 16 | **8** | Up to 8 recently-alerted MACs suppressed from repeat triggers |
| Wardrive AP dedup window | 100 APs | **20 APs** | Dense AP environments can re-log the same AP after 20 different APs are seen |
| Wardrive UI update FIFO | 20 frames | **8 frames** | Cosmetic: rapid AP bursts may drop display updates (SD CSV log is unaffected) |
| ESP-NOW device table | 32 sessions | **8 sessions** | Tracks 8 concurrent ESP-NOW device MACs before oldest is evicted |
| BLE Spoof profile list | 64 profiles | **8 profiles** | Max 8 spoof profiles loaded simultaneously |
| RFID card display list | 20 cards | **4 cards** | SD-browsed card list shows 4 entries at a time |
| BLE Chameleon payload | 4096 B | **512 B** | Chameleon BLE frame payload capped at 512 bytes |
| BlueDuck script list | 32 scripts | **8 scripts** | SD-listed BLE Duck scripts capped at 8 |
| WANA AP monitor table | 48 APs | **8 APs** | WiFi Analyzer tracks up to 8 APs |
| Deauth monitor table | 50 attacks | **12 attacks** | Passive deauth detector tracks 12 concurrent attack events |
| RF433 OOK capture buffer | 2048 samples | **256 samples** | RF-HAT not available on Classic CYD — hardware limitation makes this moot |
| IR signal timings | 1024 | **128** | RF-HAT not available — moot |

---

## WiFi Throughput Reduction

To free the 27+ KB of IRAM required to link the firmware on the Classic CYD's 128 KB IRAM budget, two ESP-IDF WiFi IRAM speed optimisations are disabled:

- `CONFIG_ESP_WIFI_IRAM_OPT=n` — removes hot-path WiFi transmit functions from IRAM  
- `CONFIG_ESP_WIFI_RX_IRAM_OPT=n` — removes hot-path WiFi receive functions from IRAM

Espressif states these each reduce WiFi throughput. The impact on CYM use cases is minimal: all toolkit operations (deauth, KARMA, evil twin, wardrive, passive capture) work on 802.11 management frame exchange and short control packets, not raw throughput. The only measurable effect is on WiGLE / WDG Wars wardrive upload, which may upload slightly more slowly over a connected AP. In practice this is unnoticeable.

---

## The Dual-Core Advantage

The Classic CYD's ESP32-WROOM-32 is **dual-core** (two Xtensa LX6 cores), while the NM-CYD-C5 is single-core RISC-V. CYM pins the main LVGL / WiFi / BLE task to Core 0 and background scan tasks to Core 1. This gives the Classic CYD a structural timing advantage for any task that needs sustained CPU without competing with the UI — particularly if you add an external nRF24 module via SPI header.

The NM-CYD-C5 jammer effectiveness is limited by single-core CPU contention; a dual-core ESP32 can dedicate one full core to sweeping, achieving more consistent disruption of weak BT implementations. See [2.4 GHz ISM Research](2.4GHz-ISM-Research) for the full jammer effectiveness analysis.

---

## Flashing Classic CYD

Use the **CYM Web Flasher** at [jimgat.github.io/CYM](https://jimgat.github.io/CYM) and select **Classic CYD (CYD2USB)** from the board dropdown.

For manual flash:
```
esptool.py --chip esp32 --port /dev/ttyUSB0 write_flash 0x0 CYM-CYD2USB-full.bin
```
The `CYM-CYD2USB-full.bin` is a merged flat image (bootloader + partition table + firmware). Flash at address `0x0000`.

Binary assets for each release are in the [GitHub Releases](https://github.com/JimGat/CYM/releases) — look for `CYM-CYD2USB-*` files.

---

## SD Card Layout

Same as NM-CYD-C5 — all captures go to `/sdcard/lab/<feature>/`. Features that are absent (RF-HAT modules) simply never write to those paths.

---

## Known Issues

- **GPS is not available.** The Classic CYD wiring conflicts with SPI SCK on the pin CYM uses for GPS UART. Wardrive still works with estimated position (no GPS fix).
- **Battery level indicator** shows nothing — the CYD2USB has no battery ADC in a usable pin configuration (same limitation as NM-CYD-C5 pin conflict).
- The RGB LED on Classic CYD is a **common-anode** discrete LED (GPIO 4/16/17 active-LOW), not a WS2812. Color behavior is the same from the user perspective but the hardware driver is different.
