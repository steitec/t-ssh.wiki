# t-SSH

t-SSH is an **SSH client for the LilyGO T-Deck** and **T-Deck Plus**, made like the Android app JuiceSSH: a list of
saved connections with **favorites**, quick connect, and a **row of special keys** under the terminal for everything
the small keyboard does not have (Esc, Ctrl, Tab, arrows, `| ~ { } [ ]` …).

<img src="images/list.png" alt="Connection list with favorites" width="320"> <img src="images/term-htop.png" alt="htop in the terminal" width="320">

## Features

- **Connections:** favorites on top, the rest sorted by last use; edit, duplicate, delete with a long press.
- **Quick connect:** `user@host:port`, optionally saved.
- **Login** with password (saved or asked each time) or a **private key** from the SD card.
- **Host key check:** new hosts show their fingerprint; a changed key gives a red warning.
- **Terminal:** xterm-256color, UTF-8, line drawing, alternate screen – `htop`, `vim`, `mc`, `nano` work.
- **Special key bar** with sticky Ctrl/Alt, cursor keys, symbols and F1–F12; the trackball sends arrow keys.
- **Six font sizes** from 5x8 (64x27 characters) to 10x20 (32x10), 1000 lines of history.
- **Runs under [T-Boot](https://github.com/steitec/t-boot)** (install from the T-Boot catalog, uses T-Boot's WiFi) or
  standalone.

## Pages

- [[Installation]] – step by step with T-Boot (recommended), flashing the `.bin`, building from source
- [[Connections]] – list, favorites, editor, quick connect, host keys
- [[Terminal]] – controls, key bar, session menu, fonts, history
- [[Keys and login|Keys-and-login]] – passwords, private keys on the SD card
- [[Settings]] – font, trackball, WiFi, known hosts
- [[USB tools|USB-Tools]] – screenshots and remote control over USB
- [[Troubleshooting]] – connection errors, keys, display
- [[Development]] – project layout, tests, terminal emulation
- [[Changelog]] – all versions and their changes

## License

MIT. Source: [github.com/steitec/t-ssh](https://github.com/steitec/t-ssh). Uses
[LibSSH-ESP32](https://github.com/ewpa/LibSSH-ESP32) (libssh, LGPL-2.1).
