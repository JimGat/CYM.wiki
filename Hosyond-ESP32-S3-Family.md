# Hosyond ESP32-S3 Display Family

> **Development status:** these are documented CYM port targets, not released boards. They are not yet offered by the stable/dev web flasher. The existing 3.5-inch ESP32-S3 image is a hardware bring-up stub, not the full CYM application.

CYM is preparing one shared-code port for the Hosyond/LCDWiki ESP32-S3 display family. All variants use an ESP32-S3 N16R8 module (dual-core Xtensa LX7, 16 MB flash, 8 MB OPI PSRAM), 2.4-GHz Wi-Fi, Bluetooth 5, capacitive touch, microSD, USB-C, battery charging, audio hardware, and an RGB LED. They do not have the ESP32-C5's 5-GHz or 802.15.4 radios.[1][2]

## Model differences

| CYM target | Vendor model | Display | Touch | Resolution | Port state |
|---|---|---|---|---|---|
| `hosyond-s3-28` | ES3C28P | ILI9341V, 4-line SPI | FT6336G, I2C | 240×320 | Planned; official core docs imported |
| `hosyond-s3-35` | Hosyond 3.5-inch | ST77922, QSPI | ST77922/TDDI path in current bring-up | 320×480 | Experimental bring-up; shared CYM app pending |
| `hosyond-s3-40` | ES3C40P | ST7796S, 4-line SPI | FT6336U, I2C | 320×480 | Planned; official individual docs imported |

The 2.8-inch and 4.0-inch boards share most of their peripheral pin map: LCD CS 10, DC 46, SCK 12, MOSI 11, MISO 13, backlight 45; touch SDA 16, SCL 15, reset 18, interrupt 17; SDIO clock 38, command 40, and data 39/41/48/47; battery ADC 9; RGB LED 42; UART RX/TX 43/44; expansion GPIO2/3/14/21.[1][2]

The 3.5-inch board requires a separate low-level HAL backend while still compiling the same CYM application and UI sources. More importantly, the checked-in CYM hardware package and LCDWiki’s current ES3C35P page publish materially different display, touch, SD, backlight, battery, RGB, and audio GPIO maps, suggesting different board revisions or documentation generations.[3]

## Documentation cautions

- The checked-in 3.5-inch package maps QSPI SCK/D0–D3 to GPIO11/12/13/14/15, while LCDWiki’s current ES3C35P page maps them to GPIO12/11/13/14/9 and changes the other major peripheral buses. Identify the exact PCB revision and probe it before changing the currently compiling bring-up map.[3]
- The 2.8-inch and 4.0-inch product pages reverse the published I2S input/output roles for GPIO6 and GPIO8. Audio stays disabled until checked against schematics/vendor demos and hardware.
- LCDWiki's 4.0-inch page links its IO-workbook entry to the 2.8-inch ES3C28P workbook, so CYM uses the 4.0-inch schematic and page pin table rather than treating that workbook as independent 4.0-inch evidence.[2]

## CYM architecture

The S3 family will not receive copied application source. `ESP32S3` will compile the same canonical CYM sources used by the current boards. Display, touch, SD, backlight, orientation, and optional peripherals will be selected through `board_hal` capabilities/backends.

Features that require unavailable hardware—5-GHz Wi-Fi, 802.15.4, and unverified RF-HAT/GPS/peripheral mappings—will be hidden or disabled. Each physical model must independently pass display, touch, orientation, SD, Wi-Fi, BLE, ESP-NOW, reboot/cold-boot, and soak testing before release promotion.

## Current support boundary

- Released: NM-CYD-C5, WS-C5-28, CYD-2432S028.
- Experimental: Hosyond S3 3.5-inch bring-up image.
- Planned/documented: Hosyond S3 2.8-inch and 4.0-inch.
- No Hosyond release binaries, manifests, or web-flasher entries are available yet.

## Sources

[1] https://www.lcdwiki.com/2.8inch_ESP32-S3_Display — 2.8inch ESP32-S3 Display - LCDWiki
[2] https://www.lcdwiki.com/4.0inch_ESP32-S3_Display — 4.0inch ESP32-S3 Display - LCDWiki
[3] https://www.lcdwiki.com/3.5inch_ESP32-S3_Display — 3.5inch ESP32-S3 Display - LCDWiki
