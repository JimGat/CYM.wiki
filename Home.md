# Cheap Yellow Monster — Research & Pen Test Wiki

![CYM Logo](images/CYM_Dexter_Logo.png)

CYM-NM28C5 is a pocket-sized WiFi 6 + BLE security toolkit and RF research platform built on the NerdMiner ESP32-C5 CYD board. With the optional NM-RF-HAT expansion board it covers sub-GHz, 2.4 GHz ISM, NFC/RFID, and infrared alongside its native dual-band WiFi 6 and Bluetooth 5.

> CYM is not an official LAB5 project, but it is unofficially supported by the LAB5 community and has a dedicated thread on the **[LAB5 Discord](https://discord.gg/Vuq2SmCbk5)** for setup help, field tips, and development discussion.

---

## What's New — v2.12.2

### v2.12.2 — First-run UX improvements

| Area | Change |
|------|--------|
| **Touch calibration hint** | Persistent amber label on the calibration screen: "Resistive touch - press firmly / Red dot shows detected point". Visible for the entire 4-point sequence. |
| **Wardrive out of WiFi Attacks** | Wardrive tile removed from Global WiFi Attacks — it is passive collection, not an attack. Accessible from the main home screen and its own dedicated menu. |
| **Channel Analyzer label** | WiFi menu tile renamed from "Chan-alizer" to "Channel Analyzer" for clarity. |
| **RF-HAT status popup** | "Under development" warning replaced with an accurate module summary: CC1101, nRF24, PN532, IR, RF433 — all 5 active. DIP switch one-at-a-time reminder included. |
| **Getting Started wiki** | New [Getting Started](Getting-Started) page covering resistive touch, SD card layout, RF-HAT enablement, GPS wiring, and WiFi tool naming. |

### v2.12.1 — Wardrive follow-up (@birolt29, field-validated 2026-08-07)

| Area | Change |
|------|--------|
| **GPS regulatory domain → D-UCB arms** | Region detection now feeds both `esp_wifi_set_country()` and the D-UCB channel arm list. ETSI box caps at channel 140 (was 177) — dead arms no longer steal dwell time from the productive 100–144 DFS block. Measured: 41 → 33 arms, zero rejected-channel warnings. |
| **BLE device cap 2000 → 10000** | A 54-minute city drive was hitting the 2000 cap and silently dropping devices. Cap raised to 10,000 (PSRAM). Dashboard shows `<n> FULL` on saturation. |
| **SATS box on both dashboards** | Satellite count in its own amber box: WiFi mode: D-UCB \| WiFi \| SATS; BLE mode: BLE counter shifts left, SATS takes right slot. |
| **Mode transition sidecar CSV** | Each adaptive-mode switch appends to `WD_<mode>_<stamp>_mode.csv` (UTC, From, To, Speed, Lat, Lon). |
| **Upload filter** | `wd_is_uploadable_csv()` applied at all 3 enumeration sites. Fixes pre-existing bug: `upload_log.csv` and sidecar files were being POSTed to WiGLE/WDG on every Upload All. |
| **Highway tier (> 90 km/h)** | New adaptive profile above Car. Dwell {110, 100, 100, 90} ms; DFS rate-limited to 1-in-30; GPS 5 Hz fires automatically. Manual dropdown gains "Highway (110 ms, DFS 1/30)". |
| **Walk ↔ Stationary churn fix** | GPS phantom wander (3–6 km/h at standstill) caused spurious mode flips every ~5 s. 15 s minimum dwell applied to that transition only. Field result: 8 → 0 spurious flips per run. |
| **Radio Mode NVS persistence** | Wardrive radio mode (WiFi / BLE-only) now survives reboots. |

### v2.12.0 — Major release

| Area | Change |
|------|--------|
| **Chameleon Ultra** | Full 6-phase BLE integration: Connect/Pair, Read LF (EM410X/HID), Read HF (ISO 14443-A), Dump Card (full MIFARE sector + NTAG page dump), Slot Manager, Clone to Slot, Load from SD |
| **Wardrive — BLE-only fixed** | `esp_wifi_stop()` leaves WiFi DMA pool allocated; NimBLE starved with `0x207`. Now calls `esp_wifi_deinit()` first. Verified 33–48 devices collected per run. |
| **Wardrive — SD deadlock fixed** | CSV rotation was triggering a nested `sd_spi_mutex` take (non-recursive), silently freezing the device mid-session with no crash log. Fixed. |
| **Wardrive — DMA headroom** | Five large arrays moved to PSRAM BSS. Internal BSS 129 KB → 113 KB; wardrive DMA floor +52% (20,807 → 31,615 bytes). |
| **Adaptive wardrive** | Speed-based profiles (Stationary / Walking / Driving) with D-UCB bandit channel scheduler. |
| **GPS 5 Hz opt-in** | 115200 baud / 5 Hz option — 18 m → 3.6 m between fixes at 65 km/h. Verify-and-revert safety. |
| **GPS boot auto-detect** | Probes actual baud at boot. Multi-vendor: CASIC, MTK, u-blox UBX. |
| **GPS status icon** | Top-bar satellite icon on every screen: green = fix, grey/slash = no fix. |
| **PN532 Key Test** | Loads `/sdcard/lab/rfid/keys/mf_keys.dic` (up to 512 extra keys) after the 16 built-in keys. |
| **SD Provision** | All firmware-used paths created on first provision; existing files never overwritten. |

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
