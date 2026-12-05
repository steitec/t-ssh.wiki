# USB tools

While t-SSH runs, it listens on the USB serial port (115200 baud) for a few commands. `scripts/tssh_serial.py` in the
repository speaks the protocol (needs pyserial, e.g. PlatformIO's Python):

```bash
PY=~/.platformio/penv/bin/python
$PY scripts/tssh_serial.py shot screen.png              # screenshot, 320x240 PNG
$PY scripts/tssh_serial.py shot screen.png --scale 2    # 640x480
$PY scripts/tssh_serial.py cmd "show settings"          # open a screen
$PY scripts/tssh_serial.py cmd "key ls -l\n"            # type (\n = Enter)
$PY scripts/tssh_serial.py cmd "tb down 2" "click"      # trackball
```

| Command | Effect |
|---|---|
| `shot` | screenshot (LVGL screens and the terminal) |
| `key <text>` | type; `\n` Enter, `\b` Backspace, `\e` Esc |
| `tb up/down/left/right [n]` | roll the trackball n steps |
| `click [ms]` | trackball click; `click 1000` = long press |
| `show list/new/edit/quick/wifi/settings/menu` | open a screen |
| `demo` | sample connections (in memory only, nothing is saved; restart to get yours back) |
| `demoterm 0/1/2` | terminal with sample content (shell, htop-like, file manager-like), no SSH |
| `font 0..5` | terminal font until restart |

The screenshots in this wiki were made this way, with `demo` and `demoterm`.

The port is `/dev/ttyACM0` (or `ACM1` after a reset) on Linux; `-p` chooses another one.
