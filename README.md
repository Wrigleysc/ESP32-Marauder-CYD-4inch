<p align="center">
  <img src="img/readme0.png" alt="Marauder on the Cheap Yellow Display" width="200">
</p>

<h1 align="center">ESP32 Marauder for the 4.0" CYD (E32R40T)</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Marauder-v1.4.3-000000?style=flat" alt="Marauder v1.4.3">
  <img src="https://img.shields.io/badge/board-E32R40T%204.0%22-F2C200?style=flat" alt="Board: E32R40T 4.0 inch">
  <img src="https://img.shields.io/badge/license-MIT-2EA44F?style=flat" alt="MIT license">
</p>

This repo adds the 4.0" E32R40T board to ESP32 Marauder. It builds on [Fr4nkFletcher's Cheap Yellow Display port](https://github.com/Fr4nkFletcher/ESP32-Marauder-Cheap-Yellow-Display), which is based on [justcallmekoko's ESP32 Marauder](https://github.com/justcallmekoko/ESP32Marauder). Neither had support for this board, so I added it here with help from Claude, `CYD_40`.

The E32R40T is LCDWiki's 4.0" ESP32-32E display module: an ESP32-WROOM-32E with a 320×480 ST7796 SPI panel, resistive touch, and USB-C ([specs](https://www.lcdwiki.com/4.0inch_ESP32-32E_Display)).

## What this repo adds

| Change | Details |
|---|---|
| New board target | `CYD_40` in `configs.h`. ST7796 driver, 320×480, screen buffer and battery I²C pins, based on the 3.5" `CYD_35` target |
| Touch calibration | Portrait and landscape calibration, measured on real E32R40T hardware |
| UI fit | Status bar offsets adjusted for the 4.0" panel |
| RGB LED | `CYD_40` added to the RGB LED pin group (R=4, G=17, B=16) |
| Display config | `User_Setup_cyd40.h`, the TFT_eSPI setup for this board |
| Prebuilt firmware | v1.4.3 builds with and without GPS in `bins/` |
| Default board | `CYD_40` is selected by default in `configs.h` |

Everything else, including the Marauder features, menus, and the other board targets, comes from the upstream projects.

## What you need

- An E32R40T 4.0" board ([Amazon](https://www.amazon.com/dp/B0FGJJ24S1))
- A USB-C cable that carries data, not just power
- *(Optional)* A GPS module (see [GPS](#gps))

## Flashing

### Option 1: Prebuilt binaries (recommended)

```bash
pip install esptool

esptool.py --chip esp32 --port /dev/YOUR_SERIAL_PORT write_flash \
  0x1000  bins/esp32_marauder.ino.bootloader.bin \
  0x8000  bins/esp32_marauder.ino.partitions.bin \
  0x10000 bins/esp32_marauder_v1_4_3_20260627_cyd40_nogps.bin
```

If you have a GPS module wired up, use `esp32_marauder_v1_4_3_20260627_cyd40_gps.bin` for the last file instead.

If you'd rather not install anything, Espressif's [browser flasher](https://espressif.github.io/esptool-js/) takes the same three files at the same offsets. It needs Chrome or Edge.

<details>
<summary>Flash won't start?</summary>

1. Unplug the board and plug it back in.
2. Put it in download mode: hold `BOOT`, tap `RST`, then let go of `BOOT`. The screen should go blank.
3. Run the flash command again.

On Linux, if the port doesn't show up, check `dmesg` for the CH340 serial adapter. Make sure your user is in the `dialout` group.

</details>

### Option 2: Build from source (Arduino IDE)

1. Set up your Arduino environment following the [ESP32 Marauder Arduino IDE Setup Guide](https://github.com/justcallmekoko/ESP32Marauder/wiki/arduino-ide-setup)
2. Update your platform.txt
3. Add the necessary libraries to your Arduino libraries folder
4. Set the upload speed to `115200`
5. In `configs.h`, uncomment the `#define` for your board (default is `CYD_40`)
6. Upload to your CYD module

## GPS

GPS is supported via the 4-pin connector near the MicroUSB port. For compatible hardware, refer to the [official wiki](https://github.com/justcallmekoko/ESP32Marauder/wiki/gps-modification).

| GPS | -> | CYD |
|-----|:--:|-----|
| VCC | -> | VIN |
| GND | -> | GND |
| TX  | -> | TX  |
| RX  | -> | RX  |

Note: On 2.4" and 3.5" models swap RX/TX

## Other CYD boards

This repo still contains every board target from upstream (1.9", 2.4", 2.8", 3.2" and 3.5"). To build for one, comment out `#define CYD_40` in `configs.h` and uncomment yours. I've only tested the 4.0" board. For the other boards and the web flasher, [Fr4nkFletcher's repo](https://github.com/Fr4nkFletcher/ESP32-Marauder-Cheap-Yellow-Display) is the better place to start.

## Usage

Once it's flashed, the board boots straight into Marauder. For features and menus, see the [ESP32 Marauder wiki](https://github.com/justcallmekoko/ESP32Marauder/wiki).

## Credits & license

- **[justcallmekoko](https://github.com/justcallmekoko/ESP32Marauder)** wrote ESP32 Marauder.
- **[Fr4nkFletcher](https://github.com/Fr4nkFletcher/ESP32-Marauder-Cheap-Yellow-Display)** ported it to the Cheap Yellow Display. Most of the code and the history in this repo are his work.
- **[Wrigleysc](https://github.com/Wrigleysc)** added E32R40T 4.0" support.

The code is released under the [MIT License](LICENSE), the same license as both upstream projects. The libraries bundled in `libraries/` keep their own licenses, which are included in each library's folder.

## Disclaimer

This firmware is for security research and education. Only test networks and devices you own or have explicit written permission to test. Unauthorized use may be illegal where you live.
