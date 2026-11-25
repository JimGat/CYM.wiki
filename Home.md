# Cheap Yellow Monster — Research & Pen Test Wiki

## Development v3.0.48 — Chat menu polish

[Release verification](Development-v3.0.48) · [Chat operator guide](CYM-Messenger). Classic and Modern now use the shorter Chat label and a speech bubble. Messaging behavior unchanged. Nine profiles built; Stable unchanged.

## Development v3.0.47 — Messenger

[Release verification](Development-v3.0.47) · [Messenger setup and operator guide](CYM-Messenger). Direct encrypted ESP-NOW, single peer, 160 UTF-8 bytes and application acknowledgements. Classic/Modern UI; future protocols explicitly planned. Nine profiles/36 artifacts verified; physical acceptance pending. Stable unchanged.

## Development v3.0.46 — power persistence and live restoration

[Package D, attribution, verification and operator guide](Development-v3.0.46). Normal/Max persistence and asynchronous live restoration with checked lifecycle status. Contribution from co-developer @birolt29 and JimGat integration corrections. Nine builds/36 packages verified; physical acceptance pending. Stable unchanged.

## Development v3.0.45 — AP suspend/resume

[Package B, attribution, verification and operator guide](Development-v3.0.45). Portal/Rogue controls with checked asynchronous ownership; contribution from co-developer @birolt29 and JimGat integration corrections. Nine builds/36 packages verified. Stable unchanged; final-artifact hardware acceptance pending.

## Development v3.0.44 — GPS prompt navigation fix

[Fix, attribution, software verification and hardware checklist](Development-v3.0.44). Cached-GPS prompts and wait timers are retired on Home/Back. Contribution by co-developer @birolt29 with JimGat lifecycle corrections. Stable unchanged; corrected-artifact bench acceptance pending.

## Development v3.0.43 — checked HAT TX and PN532 ownership

[Changes, verification and operator guides](Development-v3.0.43). Contribution/design from co-developer @birolt29 with JimGat integration corrections. All nine builds and 36 packages verified; physical acceptance pending. Stable unchanged.

## Reproducible regression tests and future qualification

[Tests, reviewer commands and promotion policy](Regression-and-Future-Qualification). Existing board labels remain unchanged; new boards remain Development pending scoped hardware evidence and owner approval.

## Development v3.0.42 — qualified contributor split

[Changes, verification and deferred scope](Development-v3.0.42). Co-developer @birolt29 BLE address/type and payload-length fixes, plus compact landscape Clock controls. Nine builds/36 artifacts verified; 756 tests passed and one private-capture skip. New TX/power and HAT/PN532 changes are deferred. Physical acceptance pending; Stable unchanged.

## Historical Development v3.0.41 — display/layout fixes

[Changes, evidence, costs and hardware checklist](Development-v3.0.41). Co-developer @birolt29 contribution with JimGat reachability corrections and the floating ATK label. Nine builds/36 artifacts verified; 756 tests passed, one explicit skip. Physical responsiveness remains pending; Stable is unchanged.

## Historical Development v3.0.40 — FSD input and BT Observer

[Changes, software evidence and hardware checklist](FSD-v3.0.40). Co-developer @birolt29 Patch #20 with JimGat lifecycle corrections. Host-controlled consent; no added UI waits or keyboard delays. Nine builds/36 artifacts verified; 754 tests passed, one explicit skip. Physical responsiveness remains pending. Stable remains unchanged.

## Historical Development v3.0.39 — RF-HAT receive integration

[Changes, evidence and hardware checklist](RF-HAT-v3.0.39). EV1527 decoding in RF433/CC1101 Alarm, persistent OOK ISR and checked IR timeout/resource recovery. Contribution by co-developer @birolt29 with integration safeguards by JimGat. Nine builds/36 artifacts verified; 749 tests passed, one explicit skip. Hardware acceptance remains pending; PN532 is unchanged. Stable below is not replaced.

## Stable v3.0.37

[Release/downloads](https://github.com/JimGat/CYM/releases/tag/v3.0.37) · [Release guide and package matrix](Release-v3.0.37) · [CYD-2432S028-L Stable support](CYD-2432S028-L)

Jim reported all tested and approved release, promoting CYD-2432S028-L out of Development-only. This is owner-reported acceptance, not new telemetry or an enumerated checklist. Three Classic profiles ship v3.0.37; four non-Classic release profiles retain tested v3.0.33. Compact USB Debug actions, saved acknowledged transport/GPS exclusion and false scan-abort repair are included. Thanks to @gabecamp for PR #25, JimGat for integration corrections and reliability fixes, and co-developer @birolt29 for retained orientation/navigation and project work. No blanket RF, peripheral or clone qualification is implied.

Historical Development/release entries follow; their pending status is superseded by the owner-approved release above, not by invented per-check results.

Development Classic-only v3.0.34: [USB debug routing and visible counters](Classic-Diagnostics-v3.0.34). Classic CYD and HackerBox CYD without PSRAM; select each board’s own image. HackerBox now completes v3.0.34. Non-Classic firmware and settings unchanged. Hardware acceptance pending; Stable remains v3.0.27.

Development v3.0.33: [Classic persistent diagnostics and C5 scan guide](Classic-Diagnostics-v3.0.33). Classic no-PSRAM debug opt-in survives reboot; C5 WiFi Scan and Attack uses two normal passes with an optional third. Software gates passed; physical acceptance pending. Stable remains v3.0.27.

Development v3.0.32: [radio repair candidate and hardware test guide](Radio-Repair-v3.0.32). Includes internal-memory recovery, dual-band scan acquisition and Scope sampling corrections. Software gates passed; physical BLE/5 GHz acceptance pending. Stable remains v3.0.27.

## Historical Stable v3.0.27

[Release/downloads](https://github.com/JimGat/CYM/releases/tag/v3.0.27) · [Stable flasher](https://jimgat.github.io/CYM/) · [Release guide](Release-v3.0.27)

New since v3.0.7: WS-C5-35 [Audio RTA](Audio-RTA) and [QR Decoder](QR-Decoder), [FSD USB UI](FSD-Remote-USB-UI), Wi-Fi scan exit/rebuild and focused Clock/memory/console improvements. Thanks to co-developer **@birolt29** for integrated patches and [official cases](Official-Cases).

Jim confirmed Gain pause and much faster RTA response with **debug OFF**. Use `debug off`, then `debug status`; missing NVS defaults OFF but saved ON persists. This is owner-observed response, not FPS/calibrated acoustics. RTA/QR are WS-C5-35-only. The v3.0.0 release/v3.0.7 refresh remains historical.

![CYM Logo](images/CYM_Dexter_Logo.png)

CYM is a pocket-sized WiFi/BLE security toolkit and RF research platform. One shared tree ships **seven release profiles**: NM-CYD-C5, WS-C5-28, WS-C5-35, Classic CYD, CYD-2432S028-L, HackerBox CYD and Hosyond ES3C35P 3.5-inch. Pancake-C5 and WS-S3-5B remain opt-in Development-only experimental targets. Hosyond 2.8-inch/4.0-inch ports remain planned. See [Supported Hardware](#supported-hardware).

> CYM is not an official LAB5 project, but it is unofficially supported by the LAB5 community and has a dedicated thread on the **[LAB5 Discord](https://discord.gg/Vuq2SmCbk5)** for setup help, field tips, and development discussion.

---

## Supported Hardware

| Board | Status | What you get |
|---|---|---|
| **[NM-CYD-C5](https://github.com/RockBase-iot/NM-CYD-C5)** — optionally with the **NM-RF-HAT** | ⭐ **Primary / preferred hardware for all features** | Full feature set: WiFi 6 (2.4 + 5 GHz), BLE 5, 802.15.4, ESP-NOW, GPS wardriving — plus, with the NM-RF-HAT, CC1101 Sub-GHz, nRF24, PN532 NFC/RFID, and IR. New features land here first. |
| **Classic CYD** (ESP32-2432S028R) | ✅ Supported | WiFi 2.4 GHz only (original single-core ESP32, no WiFi 6/5 GHz), BLE, ESP-NOW, wardriving with external RX-only GPS (GPS TX→GPIO1 on P3; leave GPS RX disconnected). No 802.15.4. [Screen Orientation](Screen-Orientation)/landscape is included in Stable v3.0.27. NM-RF-HAT reachable via an SD Card Shim — see [Classic CYD Support](Classic-CYD-Support). |
| **[Waveshare ESP32-C5-Touch-LCD-2.8](https://github.com/waveshareteam/ESP32-C5-Touch-LCD-2.8)** (WS-C5-28) | ✅ Supported | On par with NM-CYD-C5's core feature set (WiFi 6, BLE 5, 802.15.4, ESP-NOW, GPS wardriving), plus onboard IMU, temp/humidity, RTC, and audio codec — see [Waveshare WS-C5-28 Support](Waveshare-WS-C5-28-Support). |
| **[C5Lab Pancake DIY](https://github.com/C5Lab/pancake)** (`pancake-c5`) | 🧪 **Development channel only; not stable; remote hardware qualification pending** | Dedicated shared-firmware profile for the 3.5-inch 480×320 capacitive-touch DIY build. Available only from the development channel (`?beta=1`). Dedicated to D3h420, Janek, and OyczE — see [Pancake-C5 DIY — Development Channel](Pancake-C5). |
| **[Waveshare ESP32-C5-Touch-LCD-3.5](https://www.waveshare.com/esp32-c5-touch-lcd-3.5.htm?sku=35419)** (`ws-c5-35`) | ✅ Stable retained v3.0.33; display/touch/RTC and GPIO28 GPS LOCK owner-tested; peripheral qualification limited | SKU 35419 has continuity-confirmed missing native J3 routes for GPIO0/1/11/12/9/4. GPIO11/12 UART-labelled routes are unavailable; owner-confirmed GPS LOCK uses the WS-C5-35-only UART1 RX=GPIO28 / TX-disabled exception at 9600 baud. See [WS-C5-35 Support and J3 Routing](Waveshare-C5-35-Coming-Soon). |
| **[Hosyond ESP32-S3 2.8-inch](https://www.lcdwiki.com/2.8inch_ESP32-S3_Display)** | 🧪 Port planned; not released | ESP32-S3 N16R8, ILI9341V 240×320 SPI, FT6336G touch, SDIO, audio, battery and RGB. 2.4-GHz Wi-Fi/BLE; no 5 GHz/802.15.4. |
| **[Hosyond ESP32-S3 3.5-inch](https://www.lcdwiki.com/3.5inch_ESP32-S3_Display)** (`hosyond-s3-35`) | ✅ Released in v2.15.34; web-flasher supported | Full shared CYM application on ESP32-S3 N16R8 with ST77922 320×480 QSPI/TDDI, 8 MB OPI PSRAM, capacitive touch, 2.4-GHz Wi-Fi and BLE. Display/touch, both menu layouts, and Deauth Harvest were physically exercised; SD, RGB, battery ADC, UART GPS, broader radio coverage, and bounded soak remain pending qualification. |
| **[Hosyond ESP32-S3 4.0-inch](https://www.lcdwiki.com/4.0inch_ESP32-S3_Display)** | 🧪 Port planned; not released | ESP32-S3 N16R8, ST7796S 320×480 SPI, FT6336U touch, SDIO, audio, battery and RGB. 2.4-GHz Wi-Fi/BLE; no 5 GHz/802.15.4. |
| **CYD-2432S028-L** (`cyd-2432s028-l`) | ✅ Owner-tested; approved Stable v3.0.37 | [Exact alternate mapping profile](CYD-2432S028-L), isolated calibration; [normal flasher](https://jimgat.github.io/CYM/?board=cyd-2432s028-l). Not a generic/HackerBox replacement. |
| **HackerBox Amberjack 0131 CYD** (`hackerbox-cyd`) | ✅ Stable v3.0.37; dedicated display/touch profile | Select the exact HackerBox build, not the generic Classic CYD image. Display and touch calibration owner-tested; peripheral qualification remains board-specific. |
| **Waveshare ESP32-S3-Touch-LCD-5B** (`ws-s3-5b`) | 🧪 Development channel only; not stable | Experimental 1024×600 RGB/capacitive-touch target with PCF85063 RTC support. No verified GPS UART; hardware qualification pending. Opt in with `?beta=1`. |

See [Hosyond ESP32-S3 Family](Hosyond-ESP32-S3-Family) for the full comparison and support boundary. All seven released profiles are selectable in the normal [web flasher](https://jimgat.github.io/CYM/) with three Classic v3.0.37 and four retained non-Classic v3.0.33 packages: NM-CYD-C5, WS-C5-28, Classic CYD, CYD-2432S028-L, Hosyond ES3C35P 3.5, WS-C5-35 and HackerBox CYD. Pancake-C5 and WS-S3-5B remain Development-only experimental targets under `?beta=1`; build success is not physical qualification.

---

## What's New — v2.15.34

### v2.15.34 — Hosyond ES3C35P release, @birolt29 Modern Menu showcase, Deauth Harvest evidence

- **Hosyond ES3C35P 3.5-inch:** promoted to the fourth release board and added to the web flasher with the shared CYM application.
- **Modern Menu by co-developer [@birolt29](https://github.com/birolt29):** choose **Modern** in the automatic first-boot **Home Layout** prompt to use the four-category home. To switch later—or change back—open **Settings → Screen**, select **Modern** or **Classic** in the **Home:** row, and tap **Save**.
- **Deauth Harvest:** adds cautious deauthentication/disassociation and association-sweep observations, with subtype, reason, direction, destination evidence, receive channel, aging, and protected-frame handling.

### v2.15.00 — Screen Orientation (landscape mode), redesigned WiFi list, dual-band Handshaker

Headline: **NM-CYD-C5 now runs in landscape** — a new [Screen Orientation](Screen-Orientation) feature (portrait/landscape/flipped, NVS-persisted) built by co-developer [@birolt29](https://github.com/birolt29) over 75+ build/test cycles, with dozens of screens individually redesigned for the wider layout. Full changelog in the [GitHub release notes](https://github.com/JimGat/CYM/releases). Highlights:

| Area | Change |
|------|--------|
| **[Screen Orientation](Screen-Orientation)** | New Settings → Screen → Orientation selector (0°/90°/180°/270°, NM-CYD-C5 only). Landscape layouts for Universal Remote, LED Remote, Bluetooth Lookout, Evil Portal, Timing Settings, Chameleon Ultra, GPS Info, the Main Menu, and more. |
| **WiFi Scan & Attack list** | Redesigned wardrive-style rows — band badge, SSID, Ch/RSSI/Auth, auth color-coded by deauth feasibility, multi-select. Portrait and landscape. |
| **Dual-band Handshaker** | Now covers 2.4 + 5 GHz with GPS-free regulatory domain detection (ETSI/FCC), plus a PMKID (hashcat 22000) capture path. |
| **Crash fixes** | MITM active-capture crash (missing screen teardown), PN532 Clone/Write/Emulate crashes (stack exhaustion), and two Chameleon Ultra BLE reconnect bugs (bond incorrectly deleted on benign disconnect; bond-reuse reconnect could hang forever). |
| **Navigation fixes** | Several screens where top-Back fell through to the Main Menu instead of the parent menu; display timeout now physically cuts the backlight instead of just blanking the panel. |

### v2.14.00 — Multi-board support graduates to stable; OT Air Survey hardening

Headline: **the Classic CYD and Waveshare WS-C5-28 join NM-CYD-C5 as fully supported boards.** Nearly 100 commits since the last stable release — full changelog in the [GitHub release notes](https://github.com/JimGat/CYM/releases). Highlights:

| Area | Change |
|------|--------|
| **Multi-board support** | Classic CYD and Waveshare WS-C5-28 promoted from beta to fully supported. WS-C5-28 first-hardware-boot bring-up: fixed touch controller init, touch/LCD reset sequencing, and a Kconfig authoring bug that silently disabled color inversion on both WS-C5-28 and (previously unnoticed) Classic CYD. |
| **OT Air Survey hardening** | Fixed two separate all-zero-MAC counting bugs (802.15.4 and WiFi feeds), an obs.jsonl export path that could silently stop writing mid-survey, a WiFi/BLE radio-switch race that corrupted scan results, and wired up passive ESP-NOW detection (previously never actually enabled during a survey). |
| **ESP-NOW detection fix** | Frame detector was missing the Action-No-Ack (broadcast) 802.11 subtype — broadcast ESP-NOW traffic was invisible to both ESP-NOW Scout and OT Air Survey; unicast was unaffected. |
| **New multi-board build discipline** | Any change to shared firmware source must now build clean on every board that compiles it in the same session — codified after a shared-code change silently broke Classic CYD's build for several versions before anyone rebuilt that board. |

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
| [NFC & RFID Hub](NFC-RFID) | Chameleon Ultra BLE: LF/HF read, physical EM410X/HID Prox Clone T5577 with read-back verification, Slot Manager/Clone to Slot, dumps, and SD workflows; PN532 tools |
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
| [Official CYM Cases](Official-Cases) | @birolt29’s six case packages, including NM-CYD-C5 and Classic CYD NM-RF-HAT designs; photos, STL/3MF and EN/DE/TR manuals |
| [Support & Community](Support-and-Community) | [LAB5 Discord](https://discord.gg/Vuq2SmCbk5), GitHub, contributing, credits |

### Quick Reference
| Page | What it covers |
|------|---------------|
| [Use Cases](Use-Cases) | Master list of all real-world field scenarios — one page, every feature |
| [Universal Clock](Universal-Clock) | Display-only, Client/AP NTP, GPS/RTC source trust, offline FT4/FT8 time service, and conservative accuracy grid |
| [Modern Menu](Modern-Menu) | Complete Modern category map, conditional tiles, navigation behavior, and Deauth Harvest placement |
| [Screen Orientation](Screen-Orientation) | Landscape/portrait rotation, including Classic CYD/HackerBox in Stable v3.0.27; how to enable it, redesigned-screen gallery |

### Hardware Variants
| Page | What it covers |
|------|---------------|
| [Classic CYD Support](Classic-CYD-Support) | ESP32-2432S028R (CYD2USB) — what works, what's absent, buffer reductions, dual-core advantage, flash instructions |
| [Waveshare WS-C5-28 Support](Waveshare-WS-C5-28-Support) | ESP32-C5-Touch-LCD-2.8 — hardware differences, battery-backed RTC, RF-HAT wiring, and flash instructions |
| [Pancake-C5 DIY — Development Channel](Pancake-C5) | C5Lab 3.5-inch capacitive DIY target, pin map, beta flashing, dedication, and remote qualification checklist |
| [Waveshare WS-C5-35 Support and J3 Routing](Waveshare-C5-35-Coming-Soon) | Dedicated profile, owner-confirmed GPIO28 GPS LOCK exception, six continuity-tested unavailable J3 routes, Stable selector links and BOOT caveat |
| [Hosyond ESP32-S3 Family](Hosyond-ESP32-S3-Family) | 2.8/3.5/4.0-inch controller, bus, pin-map and development-status comparison |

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

## v3.0.0: off-grid amateur-radio Clock

[Universal Clock](Universal-Clock) provides GPS-disciplined UTC, NTP server/client modes and a six-character Maidenhead grid-square readout for off-grid FT4/FT8 use. Qualified GPS-backed NTP advertises stratum 1; UART NMEA timing is not PPS-disciplined or a calibrated accuracy guarantee. See the guide for source/holdover limits.

- [Classic USB Debug — Development v3.0.28; GPS unplug required](Classic-USB-Debug)

- [Bluetooth reliability v3.0.31 Development candidate and hardware checks](Bluetooth-Reliability) — includes Chameleon Ultra; hardware acceptance pending.


[Classic USB debug v3.0.35](Classic-Diagnostics-v3.0.35): compact counters and buttons without scrolling, for CYD-2432S028 and HackerBox CYD. Development only; Stable and other board packages unchanged.

[Classic BLE v3.0.36](Classic-Bluetooth-v3.0.36): fixes false early scan cancellation caused by successful allocation fallback. Both Classic profiles; hardware acceptance pending.

- [CYD-2432S028-L: owner-tested Stable alternate panel mapping](CYD-2432S028-L) — PR25 isolated without changing existing CYD/HackerBox mappings; Jim approved Stable v3.0.37.
