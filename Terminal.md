# Terminal

<img src="images/term-shell.png" alt="Shell" width="320"> <img src="images/term-mc.png" alt="Midnight Commander" width="320">

## Controls

| Input | Effect |
|---|---|
| Keyboard | typed into the session; Enter, Backspace; **Alt + key** gives the symbols printed on the keys |
| Trackball roll | arrow keys (or scroll the history, see [[Settings]]) |
| Trackball click | select a key in the **key bar** (see below) |
| **Hold the click** | **session menu** |
| Tap a key in the bar | send it |
| Swipe the bar sideways | more keys |
| Swipe on the terminal | scroll back through the history; tap or type to return |

## The key bar

<img src="images/term-bar.png" alt="Key bar with a selected key" width="320">

The row under the terminal has the keys the T-Deck keyboard lacks:

`Esc` `Ctrl` `Alt` `Tab` `▲` `▼` `◀` `▶` `|` `~` `/` `\` `-` `_` `` ` `` `{` `}` `[` `]` `<` `>` `$` `&` `;` `*`
`=` `%` `^` `Home` `End` `PgUp` `PgDn` `Del` `Ins` `F1`–`F12` `Menu`

- **Ctrl** and **Alt** are sticky: tap Ctrl, then type `c` = Ctrl+C. They light up while active and switch off after
  the next key. Ctrl works with letters and `@ [ \ ] ^ _ ?` (e.g. Ctrl+`\`), Alt sends Esc before the key.
- **With the trackball:** click once – a key gets a frame; roll left/right to choose; click again sends it. Rolling
  up or down leaves the bar.
- **Menu** opens the session menu.

## Session menu

<img src="images/sessionmenu.png" alt="Session menu" width="320">

Hold the trackball click (about 0.7 s) or tap **Menu** in the bar.

| Item | Effect |
|---|---|
| Back to terminal | close the menu |
| Font | next font size; the remote terminal is resized right away |
| Send password | types the saved (or entered) password, e.g. for `sudo` |
| Send Ctrl+C | interrupt |
| Disconnect | end the session, back to the list |
| Back to T-Boot | end the session and start T-Boot (only under T-Boot) |

When the shell ends (`exit`) or the connection drops, a yellow `[Connection closed …]` line appears; any key returns
to the list.

## Fonts

<img src="images/font-small.png" alt="5x8 font" width="320"> <img src="images/font-large.png" alt="10x20 font" width="320">

| Font | Characters |
|---|---|
| 5x8 | 64 x 27 |
| 6x10 | 53 x 21 |
| 7x13 | 45 x 16 |
| 8x13 | 40 x 16 |
| 9x15 | 35 x 14 |
| 10x20 | 32 x 10 |

The fonts are the X11 *misc-fixed* bitmap fonts (Latin-1). Box drawing (`┌─┐`), blocks (`█▒░`) and the DEC line
graphics are drawn by t-SSH itself, so `htop`, `mc` and `dialog` look right in every size.

## History

1000 lines (kept in PSRAM). Swipe down on the terminal to scroll back; the bar shows *History -N*. Typing or a tap
returns to the live screen. Full-screen programs (alternate screen) have no history, like in xterm.

## Terminal emulation

`TERM=xterm-256color`: UTF-8, 16/256 colours (24-bit colours mapped to the nearest), bold, underline, reverse,
scroll regions, insert/delete lines and characters, alternate screen, application cursor keys, cursor position and
device attribute reports, window title. Wide characters (CJK, emoji) take two cells and are shown as `?`.
Not supported: mouse reporting, sixel/images.
