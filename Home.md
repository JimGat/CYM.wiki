# Cheap Yellow Monster — Research & Pen Test Wiki

## What's New — v2.12.0

| Area | Change |
|------|--------|
| **Chameleon Ultra** | Full 6-phase BLE integration live: Connect/Pair, Read LF (EM410X/HID), Read HF (ISO 14443-A), Dump Card (full MIFARE sector + NTAG page dump), Slot Manager, Clone to Slot, Load from SD |
| **Wardrive — BLE-only fixed** | Root-caused and fixed: was collecting 0 devices for months (`esp_wifi_stop()` leaves WiFi DMA pool allocated; NimBLE starved with `0x207`). Now calls `esp_wifi_deinit()` first. Verified 33–48 devices collected, CSV valid, uploaded to WiGLE + WDG. |
| **Wardrive — SD deadlock fixed** | CSV rotation triggered a nested `sd_spi_mutex` take (non-recursive) that silently froze the device mid-session with no crash log. Fixed. |
| **Wardrive — DMA headroom** | Five large arrays moved to PSRAM BSS (`g_drones`, `wana_aps`, BT Lookout entries, BlueDuck tables). Internal BSS 129 KB → 113 KB; wardrive DMA floor +52% (20,807 → 31,615 bytes). |
| **Adaptive wardrive** | Speed-based profiles (Stationary / Walking / Driving) auto-adjust dwell time and DFS weighting from live GPS speed. D-UCB bandit keeps all non-DFS 5 GHz at full weight. |
| **GPS 5 Hz opt-in** | Optional 115200 baud / 5 Hz in Options — measured 5.2 fix/s under full wardrive load; 18 m → 3.6 m between fixes at 65 km/h. Verify-and-revert safety prevents module lock-out. |
| **GPS boot auto-detect** | Module holds baud in battery-backed RAM; firmware now probes the real baud at boot instead of assuming 9600. Multi-vendor commands: CASIC, MTK, u-blox UBX. |
| **GPS status icon** | Top-bar icon on every screen: green satellite = fix, grey with red slash = no fix. |
| **BLE active scan + names** | Wardrive BLE scan switched to active mode to solicit `SCAN_RSP`; name backfill on dedup path. BLE-only dashboard: `B \| MAC \| Name \| RSSI` with "BLE / SCAN" header. |
| **CSV durability** | `fsync` after header and each periodic flush. Power-cut verified at 10/20/30 s — no data loss. |
| **CSV rotation** | Auto-rotates into journey-grouped parts: `WD_Wifi_<stamp>-NNN.csv` / `WD_BLE_<stamp>-NNN.csv`. |
| **PN532 Key Test** | Now loads `/sdcard/lab/rfid/keys/mf_keys.dic` (up to 512 extra keys) after the 16 built-in keys — same dictionary file as Chameleon Dump Card. |
| **SD Provision** | All paths used by firmware are now created on first provision: `rfid/lf`, `rfid/hf`, `rfid/keys`, `rfid/import`, `rfid/export`, `rfid/logs`, `tpms/`, `espnow/`, `bluetooth/spooflist.csv`, `rfid/keys/mf_keys.dic`. |

> **MIFARE dictionary note:** The `mf_keys.dic` extended dictionary feature is untested on real hardware at release. Built-in keys (16 for PN532, 8 for Chameleon) are verified. SD-loaded additional keys compile and load correctly but have not been validated against a physical card requiring a non-default key.

---

![CYM Logo](images/CYM_Dexter_Logo.png)

CYM-NM28C5 is a pocket-sized WiFi 6 + BLE security toolkit and RF research platform built on the NerdMiner ESP32-C5 CYD board. With the optional NM-RF-HAT expansion board it covers sub-GHz, 2.4 GHz ISM, NFC/RFID, and infrared alongside its native dual-band WiFi 6 and Bluetooth 5.

![Main Menu](images/Main_Menu.bmp)

> **Legal notice:** All techniques documented here are intended for use on networks, devices, and RF environments you own or have explicit written authorization to test. Unauthorized interception, injection, or jamming is illegal in most jurisdictions.

---

## Pages

### RF Attack Surface (requires NM-RF-HAT)
| Page | What it covers |
|------|---------------|
| [Sub-GHz RF Research](Sub-GHz-RF-Research) | CC1101: capture, replay, band scope, Z-Wave Scout, frequency scan |
| [2.4 GHz ISM Research](2.4GHz-ISM-Research) | nRF24: channel scan, protocol sniffer, Futaba S-FHSS RC analysis |
| [NFC & RFID Hub](NFC-RFID) | Chameleon Ultra BLE: LF/HF read, full sector/page dump, Slot Manager, Clone to Slot, Load from SD; MIFARE key dictionary; PN532: card read, clone, emulate, key test |
| [Infrared](Infrared) | RMT capture, replay, LED strip control |

### Wireless Security Research
| Page | What it covers |
|------|---------------|
| [WiFi Security Research](WiFi-Security-Research) | Deauth, handshake capture, evil twin, ESP-NOW Scout, Chanalizer |
| [Wardriving & Geolocation](Wardriving) | Passive WiFi + BLE mapping, WiGLE / WDG Wars export |
| [BLE & Bluetooth Research](BLE-Research) | GATT Walker, BT Lookout, device enumeration, drone detection |
| [Drone Research](Drone) | Drone Detector (passive Remote ID scanner) + Drone Spoof (synthetic F3411 beacon) |

---

## Hardware at a Glance

![CYM Hardware](images/CheepYellowMonster.jpg)

| Component | Spec |
|-----------|------|
| SoC | ESP32-C5 · RISC-V 240 MHz · WiFi 6 (2.4 + 5 GHz) · BT 5 |
| Display | 2.8″ ST7789 240×320 touch |
| Storage | MicroSD (FAT32) for all captures |
| Sub-GHz | CC1101 (300–928 MHz) via NM-RF-HAT DIP 1 |
| 2.4 GHz ISM | nRF24L01+ + AT2401C PA/LNA (+20 dBm) via DIP 2 |
| NFC/RFID | PN532 (ISO14443A/B, ISO18092) via DIP 3 |
| IR | 940 nm TX LED + 38 kHz demod RX via DIP 4 |
| 433 MHz OOK | T2-433M TX + R4A_433 superheterodyne RX via DIP 5 |

All captures save to `/sdcard/lab/<feature>/` on the microSD card.

**SD Asset Repository:** Pre-built SD card assets (OUI vendor table, MIFARE key dictionary, and more) are available for download at **[github.com/JimGat/CYM-NM28C5-SD-Assets](https://github.com/JimGat/CYM-NM28C5-SD-Assets)**. Drop the files into `/sdcard/lab/` after your first SD provision to enable OUI vendor lookup in BLE scan and extended MIFARE key coverage in card dumps.

---

### Getting Started
| Page | What it covers |
|------|---------------|
| [Getting Started](Getting-Started) | **First-time setup** — touch calibration, resistive touch + red dot, SD card layout, RF-HAT enablement, GPS wiring |
| [Where To Get It](Where-To-Get-It) | Board, RF-HAT, GPS, cases, web flasher, manual flash |
| [Support & Community](Support-and-Community) | Discord, GitHub, contributing, credits |

### Quick Reference
| Page | What it covers |
|------|---------------|
| [Use Cases](Use-Cases) | Master list of all real-world field scenarios — one page, every feature |

### Hardware Add-ons
| Page | What it covers |
|------|---------------|
| [Haptic Feedback](Haptic-Feedback) | ERM vibrator motor build, wiring, which features use it and how |

### Community
| Page | What it covers |
|------|---------------|
| [Videos](Videos) | Community reviews, showcases, and tutorials |
| [Contributors](Contributors) | Everyone who helped build and improve CYM |

---

<p align="center">
  <a href="https://youtu.be/00yGLaB4jWk" target="_blank">
    <img src="https://img.youtube.com/vi/00yGLaB4jWk/maxresdefault.jpg" alt="Cheap Yellow Monster Firmware for Esp32-C5 CYD — Valleytech Custom Solutions" width="80%"/>
  </a>
  <br/>
  <em>CYM Firmware Review (v2.12.0) — <strong>Valleytech Custom Solutions</strong> &nbsp;·&nbsp; <a href="https://youtu.be/00yGLaB4jWk">Watch on YouTube ▶</a></em>
</p>

---

![DeeDee](images/DeeDee.png)
