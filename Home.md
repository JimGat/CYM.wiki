# Cheap Yellow Monster — Research & Pen Test Wiki

![CYM Logo](images/CYM_Dexter_Logo.png)

CYM-NM28C5 is a pocket-sized WiFi 6 + BLE security toolkit and RF research platform built on the NerdMiner ESP32-C5 CYD board. With the optional NM-RF-HAT expansion board it covers sub-GHz, 2.4 GHz ISM, NFC/RFID, and infrared alongside its native dual-band WiFi 6 and Bluetooth 5.

> CYM is not an official LAB5 project, but it is unofficially supported by the LAB5 community and has a dedicated thread on the **[LAB5 Discord](https://discord.gg/Vuq2SmCbk5)** for setup help, field tips, and development discussion.

---

## What's New — v2.13.43

### v2.13.43 — Tracker Scanner + Passive OBS + Go Dark + Wardrive fixes

| Area | Change |
|------|--------|
| **Tracker Scanner (AirTag / SmartTag / Tile)** | Passive anti-stalking scanner detects all three tracker types. Four-category summary screen (AirTag, SmartTag, Tile, Unknown). Found Tags list shows type badge, Track, Ring (AirTag only), and GATT Walk per device. AirTag ring confirmed working non-owner trigger via Apple FMN service. SmartTag and Tile require owner auth — ring buttons removed, auth requirement documented. |
| **Passive Observation System (OBS)** | 8 passive classifiers running continuously: AirTag, SmartTag, Tile, ESP-NOW, Drone Remote ID, Matter, HID (keyboards/mice), and FastPair. Passive Log UI with recurrence detection. Device Detail, Locate, and Ring (AirTag) accessible from log. JSONL export to `/sdcard/lab/obs/`. |
| **Go Dark — full-screen touch-to-wake** | Touch-to-wake zone expanded from top-right corner to the full screen. Hold any part of the screen for 5 seconds to wake. 5 s threshold prevents false wakes from LVGL DMA SPI bus bursts. |
| **WiFi Frame Capture + BLE Targeted PCAP** | Promiscuous WiFi capture to PCAP at `/sdcard/lab/pcap/`. BLE Targeted PCAP produces Kismet-compatible PCAPNG with BLE 5.0 extended advertising. |
| **Wardrive — 7 field-validated patches (@birolt29)** | GPS regulatory domain feeds D-UCB arm list (41 → 33 arms); BLE cap 2000 → 10000; highway adaptive tier (>90 km/h); Walk/Stationary churn fix (8 → 0 spurious flips); upload filter for sidecar CSV; SATS box on both dashboards; radio mode NVS persistence. |
| **GPS serial debug toggle** | Settings → GPS Info now has a live serial debug toggle — watch raw NMEA output without reflashing. |
| **nRF24 Jammer** | CONT_WAVE mode with CE-toggle-per-hop confirmed on AT2401C (+20 dBm). 10 jammer modes, real-time JAM/STOP color feedback. Effectiveness varies by target BT implementation — consistent against weaker stacks, less so against aggressive AFH. |
| **BLE Blaster** | 4-instance BLE flood with optional nRF24 CONT_WAVE RF layer for dual-layer 2.4 GHz coverage. |
| **GATT Walker** | Fingerprint-first filename for repeat device IDs (closes #16). |

---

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
| [OT/IoT Air Survey](OT-Air-Survey) | Passive multi-radio survey (WiFi/BLE/ESP-NOW/802.15.4), GPS-stamped device log, WirelessHART/Zigbee/Thread classification |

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

**SD Asset Repository:** Pre-built SD card assets (OUI vendor table, MIFARE key dictionary, and more) are available for download at **[github.com/JimGat/CYM-SD-Assets](https://github.com/JimGat/CYM-SD-Assets)**. Drop the files into `/sdcard/lab/` after your first SD provision to enable OUI vendor lookup in BLE scan and extended MIFARE key coverage in card dumps.

---

### Getting Started
| Page | What it covers |
|------|---------------|
| [Getting Started](Getting-Started) | **First-time setup** — touch calibration, resistive touch + red dot, SD card layout, RF-HAT enablement, GPS wiring |
| [Where To Get It](Where-To-Get-It) | Board, RF-HAT, GPS, cases, web flasher, manual flash |
| [Support & Community](Support-and-Community) | [LAB5 Discord](https://discord.gg/Vuq2SmCbk5), GitHub, contributing, credits |

### Quick Reference
| Page | What it covers |
|------|---------------|
| [Use Cases](Use-Cases) | Master list of all real-world field scenarios — one page, every feature |

### Hardware Variants
| Page | What it covers |
|------|---------------|
| [Classic CYD Support](Classic-CYD-Support) | ESP32-2432S028R (CYD2USB) — what works, what's absent, buffer reductions, dual-core advantage, flash instructions |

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
