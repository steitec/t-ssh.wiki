# Troubleshooting

**"No WiFi" when connecting**
t-SSH has no network. Set one up in T-Boot or under **WiFi** in t-SSH. The header shows ✗ instead of the WiFi
symbol while not connected.

**"Connect failed: … Failed to resolve hostname"**
The name is unknown. Use the IP address; `.local` names need mDNS on the server (avahi on Linux).

**"Connect failed: … Connection refused" / timeout**
No SSH server on that port, or a firewall. Check the port in the connection editor.

**"Server accepts no password login (key needed)"**
The server only allows keys (e.g. GitHub, many cloud servers). See [[Keys and login|Keys-and-login]].

**"Cannot read the key file … from the SD card"**
The card is missing, not FAT32, or the file was moved. Keys must be in `/ssh/`.

**"Cannot read the private key (format or passphrase)"**
Wrong passphrase in the password field, or an unsupported format. Convert with
`ssh-keygen -p -f id_ed25519` (keeps OpenSSH format).

**Red "HOST KEY HAS CHANGED!"**
The server presents another key than last time. If the server was reinstalled, *Accept and save* the new key (after
comparing the fingerprint). Otherwise cancel.

**Arrow keys do nothing in vim/less**
They are sent in application mode when the program asks for it; if a program still ignores them, check `TERM`
(`echo $TERM` should say `xterm-256color`).

**Characters show as `?`**
The font covers Latin-1, box drawing and block characters. Other characters (CJK, emoji, braille) appear as `?`.

**The text is too small**
Session menu or Settings → Font; 9x15 and 10x20 are the large ones. See [[Terminal]].

**"The previous session is still closing"**
A disconnect takes up to a few seconds while the server does not answer. Try again.
