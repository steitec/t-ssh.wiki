# Development

## Building and testing

```bash
pio run                  # firmware: .pio/build/t-deck/firmware.bin
pio test -e native       # host tests (Unity)
scripts/make_release.sh v0.1.0   # release-v0.1.0/t-ssh-v0.1.0-app.bin + SHA256SUMS
```

The host tests cover the terminal emulator (cursor, scroll regions, alternate screen, colours, UTF-8, line drawing,
history, resize), the key encoding, the connection list (sorting, JSON, quick connect parsing) and the known hosts.
`test_render` draws a sample screen in every font; with `TSSH_PREVIEW_DIR=/some/dir` it writes PPM images.

## Project layout

```
src/core/      hardware-free, host-tested: Terminal, TermRender, KeyEncoder, KeyBar, HostList, TermFonts
src/term/      TermView: terminal + key bar drawn directly to the TFT, terminal input
src/ssh/       SshClient: libssh session in its own FreeRTOS task (core 0)
src/ui/        LVGL screens
src/storage/   hosts.json / known_hosts on LittleFS, settings in NVS, keys from the SD card
src/net/       WiFi (own network or T-Boot's)
src/hw/        display, keyboard, trackball, touch
src/DebugConsole.*   serial commands, see [[USB tools|USB-Tools]]
lib/TBootApi/  T-Boot's API header (data folder, NVS namespace, back to the launcher)
scripts/       version from git, app descriptor, font generator, release, serial tool
```

## How it fits together

- **LVGL** draws the menus. In the **terminal** LVGL is paused and `TermView` draws rows of cells straight to the
  display (only rows that changed), so output stays fast.
- **SshClient** runs libssh in its own task with a 40 KB stack. Output and input flow through two FreeRTOS stream
  buffers; host key and password questions go to the UI as states.
- **Terminal** is a VT100/xterm state machine with a ring buffer for history in PSRAM.
- **Fonts:** `scripts/make_fonts.py` turns the X11 misc-fixed PCF fonts into `src/core/TermFonts.cpp` (16 bit per
  glyph row) and generates the table for the box drawing characters from the Unicode names.

## Hardware

| Part | Connection |
|---|---|
| Display ST7789 320×240 | SPI (SCK 40, MOSI 41, MISO 38), CS 12, DC 11, backlight 42 |
| SD card | same SPI bus, CS 39 |
| Keyboard | I2C 0x55 (SDA 18, SCL 8), one ASCII byte per key press |
| Touch GT911 | I2C 0x5D / 0x14 |
| Trackball | up 3, down 15, left 1, right 2, click 0 |
| Battery | ADC GPIO4, divider 1:2 |
| Power | GPIO10 |

## T-Boot

t-SSH is a plain app image (ESP-IDF 4.4.7, like T-Boot's bootloader). `scripts/app_desc.py` writes name and version
into the app descriptor so T-Boot shows *t-SSH 0.1.0*. At runtime t-SSH detects T-Boot by the running partition
(`ota_0`/`ota_1`), uses `tbootDataDir()` and `tbootNvsNamespace()` for its data, reads T-Boot's WiFi from NVS
`tboot_wifi`, and `tbootReturnToLauncher()` for *Back to T-Boot*.
