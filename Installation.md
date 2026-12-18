# Installation

There are two ways to get t-SSH onto a T-Deck:

| Method | Needs | Notes |
|---|---|---|
| **[With T-Boot from the catalog](#recommended-install-with-t-boot)** (recommended) | [T-Boot](https://github.com/steitec/t-boot) on the T-Deck, WiFi | no computer, sha256 checked, updates from the dashboard |
| [Flash the `.bin` directly](#alternative-flash-the-bin-file-directly) | the release image, SD card or USB + esptool | for devices without WiFi or for testing a build |

Both put t-SSH into a **T-Boot slot**. t-SSH is made to run under T-Boot: it uses T-Boot's WiFi and returns to the
launcher. Without T-Boot see [Standalone](#standalone-without-t-boot).

## Recommended: install with T-Boot

The screenshots show a T-Deck with Meshtastic in slot 1 and the C64 emulator t-64 in slot 2; t-SSH replaces t-64.

### 0. T-Boot

If T-Boot is not on the T-Deck yet, install it first: open
**[steitec.github.io/t-boot](https://steitec.github.io/t-boot/)** in Chrome, Edge or Firefox (151 or newer), connect the T-Deck by USB and
click **Install T-Boot** (details in the [T-Boot wiki](https://github.com/steitec/t-boot/wiki/Installation)).
Installed firmwares in the slots stay where they are.

T-Boot starts on every power-on. If *Auto-boot last slot* is on, a countdown starts the last firmware; touch the
screen or move the trackball to stay in T-Boot.

**Before:** the dashboard with Meshtastic in slot 1 and t-64 in slot 2.

<img src="images/install-before.png" alt="T-Boot dashboard before: Meshtastic and t-64" width="400">

### 1. Connect to WiFi

Open the **gear** (Settings) → **WiFi** → **Scan & connect**, pick the network and enter the password. The WiFi icon
in the status bar shows the connection. t-SSH uses this network later as well; there is nothing to enter again.

### 2. Open the catalog and find t-SSH

Tap **Catalog** on the dashboard. T-Boot loads the list of firmwares from the online catalog. t-SSH is in the
category **Tools** as **t-SSH (SSH Terminal)**; scroll down, type `ssh` into **Search** or choose **Tools** in the
category filter.

<img src="images/install-catalog.png" alt="Catalog with t-SSH" width="400">

Tap the entry (or roll the trackball onto it and click).

### 3. Choose a slot

The detail page shows version, size, description and changelog. At the bottom there is one button per slot. Choose
the slot t-SSH should go into – here **Slot 2**.

<img src="images/install-details.png" alt="Details of t-SSH with the slot buttons" width="400">

A slot that already holds t-SSH shows a refresh symbol instead of the download arrow: that is an update.

### 4. Confirm overwriting

If the slot is occupied, T-Boot asks first. Here slot 2 holds t-64:

<img src="images/install-confirm.png" alt="Overwrite slot 2 with t-SSH?" width="400">

**Overwrite** replaces the firmware. The **data folder of the slot is kept**: connections, host keys and settings of
an earlier t-SSH in that slot stay, and so do the old firmware's data. To start clean, open **Slots** on the
dashboard and tap **✕ Data** next to the slot (clears its folder and settings).

### 5. Download and install

T-Boot downloads the image (about 1.4 MB) straight into the slot and checks it against the sha256 from the catalog.
If the checksum does not match, T-Boot shows *SHA256 mismatch – image rejected*. The download takes about
half a minute.

<img src="images/install-done.png" alt="Installed successfully" width="400">

**Start now** starts t-SSH right away; **Dashboard** goes back.

### 6. Start t-SSH

Tap **Start now**, or on the dashboard tap the t-SSH tile (or roll the trackball onto it and click).

<img src="images/install-started.png" alt="t-SSH connection list" width="400">

t-SSH starts with the connection list (empty on the first start; the screenshot shows sample connections). Continue
with [[Connections]].

**After:** back in T-Boot, slot 2 shows **t-SSH (SSH Terminal)** with its version.

<img src="images/install-dashboard.png" alt="T-Boot dashboard after: Meshtastic and t-SSH" width="400">

**Back to T-Boot:** **Settings → Back to T-Boot** in t-SSH, the session menu, or switch the T-Deck off and on.

### Updates

When the catalog has a newer t-SSH, long-press t-SSH on the dashboard and choose **Update**. It opens the
catalog page; install into the **same slot** again (step 3–5). Connections, host keys and settings are kept.

## Alternative: flash the `.bin` file directly

Each [release](https://github.com/steitec/t-ssh/releases) has the app image `t-ssh-vX.Y.Z-app.bin` and
`SHA256SUMS`. The image is a plain app image for a T-Boot slot – **not** a full image with bootloader, so T-Boot must
already be installed.

Download both files and check the image:

```bash
sha256sum -c SHA256SUMS
```

### Via SD card

1. Copy `t-ssh-vX.Y.Z-app.bin` to the SD card (any folder) and put the card into the T-Deck.
2. In T-Boot tap **SD**, then the file.
3. Choose **Install** and the slot. If the slot is occupied, confirm as in step 4 above.

### Via USB with esptool

Connect the T-Deck by USB (T-Boot or any firmware may be running; if the port is not found, hold the trackball
pressed while plugging in USB for download mode) and write the image to the slot's address:

| Slot | Address |
|---|---|
| Slot 1 | `0x1A0000` |
| Slot 2 | `0x6A0000` |

```bash
pip install esptool
esptool.py --chip esp32s3 write_flash 0x6A0000 t-ssh-v0.1.1-app.bin   # slot 2
esptool.py --chip esp32s3 write_flash 0x1A0000 t-ssh-v0.1.1-app.bin   # slot 1
```

On Linux the port is usually `/dev/ttyACM0` (`-p` chooses another one); on Windows a `COM` port. Then switch the
T-Deck off and on: T-Boot starts and shows t-SSH in the slot.

Notes:

- esptool **does not ask** before overwriting the slot.
- Write only to `0x1A0000` or `0x6A0000`. Other addresses overwrite T-Boot, the partition table or the data.
- T-Boot recognises the image by its sha256 in the catalog and shows name and version as with a catalog install. A
  self-built image that is not in the catalog appears under its project name.
- Do not use the image for `0x0` or `0x10000`; for a device without T-Boot see below.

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

T-Boot's **✕ Data** for the slot (in **Slots**) deletes connections, host keys and settings. Switching slots keeps them.
