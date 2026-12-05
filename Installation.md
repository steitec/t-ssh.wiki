# Installation

## From the T-Boot catalog (recommended)

1. Start [T-Boot](https://github.com/steitec/t-boot) and connect to WiFi.
2. Open the **catalog**; t-SSH is listed under **Tools** as *t-SSH (SSH Terminal)*.
3. Install it into a free slot. The download is checked against its sha256.

T-Boot shows the slot as **t-SSH** with its version. t-SSH uses the WiFi network T-Boot is set up with; nothing to
enter again. From t-SSH, **Settings → Back to T-Boot** (or the session menu) returns to the launcher; power-on always
starts in T-Boot.

## Release image

Each [release](https://github.com/steitec/t-ssh/releases) has `t-ssh-vX.Y.Z-app.bin`, an app image for a T-Boot slot,
and `SHA256SUMS`.

- **SD card:** copy the `.bin` to the card, then in T-Boot **SD** → file → slot.
- **USB** (esptool):
  ```bash
  esptool.py --chip esp32s3 write_flash 0x1A0000 t-ssh-v0.1.0-app.bin   # slot 1
  esptool.py --chip esp32s3 write_flash 0x6A0000 t-ssh-v0.1.0-app.bin   # slot 2
  ```

## Building from source

```bash
git clone https://github.com/steitec/t-ssh.git && cd t-ssh
pio run                  # .pio/build/t-deck/firmware.bin
pio test -e native       # host tests
```

PlatformIO with espressif32 6.9.0 (Arduino core 2.0.17 / ESP-IDF 4.4.7, the same as T-Boot), LVGL 9.2, TFT_eSPI,
ArduinoJson 7 and LibSSH-ESP32 5.10. The image is about 1.5 MB.

## Standalone (without T-Boot)

`pio run -t upload` writes bootloader, partition table (`partitions_standalone.csv`: 5 MB app, 4 MB data) and the app.
**This replaces T-Boot and its slots.** Standalone mode is not tested on hardware yet.

## What is stored where

| Data | Under T-Boot | Standalone |
|---|---|---|
| Connections (`hosts.json`) | T-Boot's `storage` LittleFS, folder `/slotN` | `storage` partition, `/tssh` |
| Known host keys (`known_hosts`) | same folder | same folder |
| Settings (font, trackball, own WiFi) | NVS namespace `nvs_slotN` | NVS namespace `tssh` |
| Private keys | SD card `/ssh/` | SD card `/ssh/` |

T-Boot's **clear data** for the slot deletes connections, host keys and settings. Switching slots keeps them.
