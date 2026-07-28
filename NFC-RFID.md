# NFC & RFID Hub

CYM has a permanent **NFC / RFID Hub** tile on the main menu — no RF-HAT required to enter it. The hub provides access to two NFC/RFID platforms:

| Tile | Hardware | Status |
|------|----------|--------|
| **Chameleon Ultra** | BLE (any nearby device) | Coming soon |
| **PN532 NFC** | NM-RF-HAT DIP 3, or standalone breakout on CN1 | Available now |

---

## Chameleon Ultra

> **Coming soon.** Concept: **@bkbroiler** | Protocol reference: [ChameleonUltraGUI by GameTec-live](https://github.com/GameTec-live/ChameleonUltraGUI)

The **Chameleon Ultra** is a Bluetooth-connected RFID/NFC research tool that supports both low-frequency and high-frequency card operations:

- **LF 125 kHz** — EM4100, HID Prox, and other common low-frequency card formats
- **HF 13.56 MHz** — MIFARE Classic, NTAG, ISO14443A/B

CYM will connect over BLE to pair with a nearby Chameleon Ultra and expose its full capability set through the CYM touch UI — card reading, writing, cloning, emulation, and file management using the same SD-based storage layout as the PN532 feature (`/sdcard/lab/rfid/lf/`, `/sdcard/lab/rfid/hf/`). Files will be compatible with Proxmark3 and Flipper Zero formats.

The stub screen and hub navigation are present from firmware **v2.11.12**. The full BLE stack and protocol implementation will appear in a future release.

---

## PN532 NFC/RFID

### Hardware

**Two configurations are supported — no RF-HAT required for the standalone path:**

#### NM-RF-HAT (DIP 3 ON)
Standard path. A DIP-switch reminder popup appears before entering the feature screen. The PN532 I2C lines connect via the FPC2 header to GPIO 8 (SCL) and GPIO 9 (SDA).

> **Range note:** The NM-RF-HAT PCB antenna has shorter read range than a dedicated PN532 breakout board. Cards may need to nearly touch the antenna for reliable reads. This is a hardware layout limitation, not a firmware issue.

#### Standalone PN532 Breakout on CN1

Wire a PN532 breakout board directly to the CN1 header on the NM-CYD-C5:

| PN532 pin | CN1 / ESP32-C5 |
|-----------|----------------|
| SCL | GPIO 8 |
| SDA | GPIO 9 |
| VCC | 3.3 V |
| GND | GND |

Set the PN532 to **I2C mode** using its onboard DIP switch or solder bridges (varies by breakout). When the NM-RF-HAT is not enabled in Settings → Hardware Options, tapping the PN532 tile shows these wiring instructions as a reminder popup. Enable the RF-HAT setting to see the DIP 3 reminder instead.

**Hardware specs:** PN532 (I2C mode, fixed by PCB resistors). Supports ISO14443A, ISO14443B, ISO18092. Firmware IC=0x32, FW=1.6.

---

### Scan & Read — Card Enumeration

Continuously polls the NFC field for cards. On detection:
- Identifies card type (NTAG213/215/216, MIFARE Ultralight, MIFARE Classic)
- Reads the UID
- For NTAG/Ultralight: reads all pages and decodes any NDEF TLV records (URI, text)
- Displays raw page data in hex
- Logs to `/sdcard/lab/rfid/cards/`

#### Research use cases

**Access control card enumeration**  
The most common contactless access control cards in use today are MIFARE Classic (13.56 MHz, ISO14443A). CYM reads and logs the UID of every card it sees. UIDs are typically static and used as the sole identifier by access control panels — the critical finding is whether the system validates anything beyond UID presence.

**NFC tag content auditing**  
NTAG213/215/216 tags are ubiquitous: NFC product authentication stickers, marketing tags, asset labels, conference badges. The Scan & Read screen decodes the NDEF payload — revealing the URI or text written to the tag. Common findings: staging URLs still active on production tags, internal URLs exposed on marketing materials, writable tags that should be locked.

**Card inventory during physical assessment**  
Scan every access card and badge presented during a social engineering exercise. Log the UID and card type for each. Compare against the expected card type (many organizations unknowingly use MIFARE Classic when their policy specifies DESFire EV1).

**NDEF data extraction**  
Smart posters and tap-to-pay loyalty cards often store URIs pointing to backend systems. Read the NDEF payload to identify backend URLs, deep links, and app store targets — these sometimes point to staging environments or reveal the app bundle ID.

#### Field scenario

Physical pen test, day one. The receptionist's desk has a stack of visitor badges in a tray — MIFARE Classic, ISO14443A. You ask to see one "to check if it works with your equipment" during a conversation about the security system. CYM reads the UID in under a second while you're holding it. Badge goes back in the tray. You've got the UID logged. The entire interaction looked like a hardware compatibility check. Nobody saw a scan.

---

### Clone / Write — Credential Duplication

Reads a source NTAG/Ultralight card completely (all pages), then writes the identical page-by-page content to a blank target card of the same type.

#### Research use cases

**Access control vulnerability demonstration**  
MIFARE Classic (and many Ultralight/NTAG deployments) are vulnerable to UID cloning because the access control panel uses only the UID for authentication. Clone a card UID onto a blank writable tag (e.g., a $0.10 NTAG213) and present it to the reader. If the door opens, you've demonstrated the vulnerability to the client in 60 seconds — no crypto attack required.

**Backup and restore for authorized testing**  
Before writing test data to a production NFC tag, clone it. You have a bit-exact backup to restore from if the test corrupts the tag.

**Credential mobility testing**  
Test whether your organization's NFC credentials are unique to the physical card (anti-clone measures, rolling codes, challenge-response) or are simply a static UID that any blank tag can impersonate.

#### Field scenario

Thirty minutes after reading the visitor badge UID. You're in your car in the parking lot. You write the captured UID to a blank NTAG213 — a $0.10 sticker tag from a pack of 50. Walk back to the building. Tap your sticker tag to the server room access reader. The door opens. The access control system never looked at anything beyond the UID. MIFARE Classic, deployed correctly, uses sector-level crypto authentication. This deployment didn't. The clone took thirty minutes and cost ten cents.

---

### Card Emulation

Puts the PN532 into **NFC-A target mode** (TgInitAsTarget), making CYM appear to a reader as an NFC card. Emulates any card from the RFID storage library on the SD card.

#### What it responds to
- **READ (0x30)** — returns page data from the stored card image
- **GET_VERSION (0x60)** — returns a static NTAG213 response
- Unknown commands -- NAK

> **Limitation:** MIFARE Classic authentication (CRYPTO1) is not emulated — the PN532 target mode has no CRYPTO1 engine. Readers that require crypto auth after UID selection will fail. Emulation is most effective against readers that only check UID presence.

#### Research use cases

**Reader validation testing**  
Present CYM emulating a cloned card UID to the access reader. This determines whether the reader performs only UID check (vulnerable) or requires crypto challenge-response (resistant). You get the answer in one tap.

**Physical access control penetration test**  
During an authorized physical pen test, emulate a cloned credential and attempt to access restricted areas. The test proves or disproves the hypothesis that a cloned card grants access — and captures it in the assessment report.

**Reader firmware behavior analysis**  
Some readers send unusual APDU sequences after UID selection. Running emulation mode while monitoring the PN532 I2C logs (available in ESP-IDF serial output) reveals exactly what commands the reader sends — useful for reverse-engineering proprietary reader protocols.

#### Field scenario

Same server room reader, but this time you want to know whether CYM itself can get through without the cloned sticker — just by emulating the captured UID directly from the device. You switch to Card Emulation, select the saved badge profile, and tap CYM to the reader. Door opens. You've now demonstrated the vulnerability three ways: scan, clone to blank tag, and live emulation. The client gets all three methods documented, each with a different threat actor profile — opportunistic attacker with a blank tag vs. a researcher with a purpose-built device.

---

### Key Test — Authentication Attempt

Attempts MIFARE Classic authentication against a detected card using a configurable list of known-default and common keys (Key A and Key B for each sector).

#### Research use cases

**Default key detection**  
Many deployed MIFARE Classic access cards — even in enterprise environments — still have factory-default keys (`FF FF FF FF FF FF`, `A0 A1 A2 A3 A4 A5`, etc.) on one or more sectors. Key Test checks all common defaults and highlights which sectors authenticate with default keys, exposing the data in those sectors to anyone with a reader.

**Sector mapping for cloning research**  
Before a full MIFARE Classic clone (which requires knowing the keys for every sector), Key Test identifies which sectors you can access with known keys. Sectors with readable data under default keys may contain cardholder data, facility codes, or access group identifiers.

**Credential system audit**  
Card issuers who claim to use custom keys can be verified — if Key Test cracks any sector with a well-known key, the issuer's key management practices are deficient.

#### Field scenario

The access control vendor insists their MIFARE Classic deployment uses custom sector keys per facility. Key Test runs through the common default list in under a minute. Sector 0 opens with `FF FF FF FF FF FF`. Sector 3 opens with `A0 A1 A2 A3 A4 A5`. The facility code and card number are sitting in sector 1 in plaintext. The vendor's "custom key" claim was true for two of the sixteen sectors. The other fourteen used factory defaults. That's in the report as a vendor misrepresentation finding, not just a configuration gap.
