# Where to Get It

![CYM Logo](images/CYM_Dexter_Logo.png)

Everything you need to build and flash a Cheap Yellow Monster.

---

## Flash the Firmware (Easiest Start)

No toolchain needed. Plug in your NM-CYD-C5 via USB-C and flash directly from your browser.

### [⚡ CYM Web Flasher — jimgat.github.io/CYM-NM28C5](https://jimgat.github.io/CYM-NM28C5/)

![CYM Web Flasher](images/deedee_flasher.png)

- Works in Chrome and Edge (Web Serial API required)
- **Stable** tab: latest released firmware from `main`
- **Dev** tab: latest test build from `Jimgat_Dev` branch — new features first
- No drivers needed on Linux or Mac; Windows may require the [CP210x driver](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)

### Manual Flash (esptool)

All three required binaries are attached to every [GitHub Release](https://github.com/JimGat/CYM-NM28C5/releases):

| File | Address |
|------|---------|
| `bootloader.bin` | `0x0000` |
| `partition-table.bin` | `0x8000` |
| `CYM-NM28C5.bin` | `0x10000` |

```bash
esptool.py --chip esp32c5 --baud 460800 write_flash \
  0x0000  bootloader.bin \
  0x8000  partition-table.bin \
  0x10000 CYM-NM28C5.bin
```

---

## Hardware

### NM-CYD-C5 — The Base Board

[![CYM Hardware](images/CheepYellowMonster.jpg)](https://www.nmminer.com/product/nm-cyd-c5/)

The heart of CYM. ESP32-C5, 2.8″ ST7789 touch display, MicroSD, WS2812 RGB LED, all in a compact CYD form factor.

| Where | Link |
|-------|------|
| **Official store (nmminer.com)** | [nmminer.com/product/nm-cyd-c5](https://www.nmminer.com/product/nm-cyd-c5/) |
| Board documentation & schematics | [github.com/RockBase-iot/NM-CYD-C5](https://github.com/RockBase-iot/NM-CYD-C5) |

---

### NM-RF-HAT — RF Expansion Board

Adds CC1101 Sub-GHz, nRF24L01+ 2.4 GHz, PN532 NFC/RFID, IR TX/RX, and RF433 OOK. DIP switches select which module is active. All ICs are soldered on-board — no plug-in modules to lose.

| Where | Link |
|-------|------|
| **Official store (nmminer.com)** | [nmminer.com](https://www.nmminer.com) — search "NM-RF-HAT" |
| Board documentation | [github.com/RockBase-iot/NM-CYD-C5](https://github.com/RockBase-iot/NM-CYD-C5) |

> **DIP switch quick reference:**
> DIP 1 = CC1101 Sub-GHz · DIP 2 = nRF24L01+ · DIP 3 = PN532 NFC/RFID · DIP 4 = IR · DIP 5 = RF433

---

### GPS Module (Optional — for Wardriving)

Any ATGM336H-based 3.3 V UART module works. The Teyleten Robot 2-pack is the confirmed tested option.

| Where | Search term |
|-------|------------|
| [Amazon (ASIN B09LQDG1HY)](https://www.amazon.com/dp/B09LQDG1HY) | Teyleten Robot ATGM336H |
| AliExpress | "ATGM336H GPS BDS module UART" |

**Wiring (LP-UART header on NM-CYD-C5):**

| GPS pin | NM-CYD-C5 pin | Notes |
|---------|---------------|-------|
| TX | GPIO 4 | GPS output → ESP32 receive |
| RX | GPIO 5 | ESP32 transmit → GPS input |
| VCC | 3.3 V or 5 V | Most ATGM336H breakout boards have an onboard LDO; both voltages work |
| GND | GND | |

Default baud: **9600 / 1 Hz**. Opt-in 115200 / 5 Hz available in Options → GPS Baud (ATGM336H confirmed). CYM auto-detects baud on boot. See [Getting Started → GPS Wiring](Getting-Started#5-gps-wiring) for full troubleshooting guide.

---

### Haptic Vibrator (Optional — for haptic alerts)

Any small 3 V ERM coin or cylinder vibrator motor. Requires a small diode circuit on the SPEAK_IN header — see [Haptic Feedback](Haptic-Feedback) for the full build guide and wiring photos.

| What | Where |
|------|-------|
| ERM vibrator motor (3 V, 8–16 Ω) | AliExpress — search "ERM vibrator motor 3V" or "coin vibration motor 10mm" |
| 1N5819 Schottky diode | Any electronics supplier |
| 1N4148 signal diode | Any electronics supplier |

---

## 3D Printed Cases

![Dexters Lab Splash](images/DextersLab_Splash.png)

Three community-designed enclosures fit the full NM-CYD-C5 + NM-RF-HAT stack.

| Case | Link | Notes |
|------|------|-------|
| **MakerWorld** — GPS + 18650 battery | [makerworld.com/en/models/2670158](https://makerworld.com/en/models/2670158-case-for-nm-rf-hat-cyd2usb-atgm336h-18650) | Full field kit with onboard battery; DIP switches internal |
| **Printables** — Magnetic lid | [printables.com/model/1638712](https://www.printables.com/model/1638712-cyd-nm-rf-hat-enclosure-case-magnetic-6x2mm-magnet) | 6×2 mm magnets; clean look; DIP switches internal |
| **Thingiverse** — Community favorite | [thingiverse.com/thing:7305463](https://www.thingiverse.com/thing:7305463) | DIP switches accessible from exterior — best for frequent module switching |

> **Tip:** If you switch RF modules often (DIP 1–5), the Thingiverse case is the only one with external DIP switch access. For the other two cases, consider soldering short extension wires to the switch pads and mounting a panel-mount DIP switch externally before printing.

---

## Source Code & Releases

| Resource | Link |
|----------|------|
| GitHub repository | [github.com/JimGat/CYM-NM28C5](https://github.com/JimGat/CYM-NM28C5) |
| Latest release + binaries | [github.com/JimGat/CYM-NM28C5/releases](https://github.com/JimGat/CYM-NM28C5/releases) |
| Web flasher | [jimgat.github.io/CYM-NM28C5](https://jimgat.github.io/CYM-NM28C5/) |

---

![DeeDee](images/DeeDee.png)
