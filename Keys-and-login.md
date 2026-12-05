# Keys and login

t-SSH tries, in this order:

1. **No authentication** (some servers allow it).
2. **Private key**, if the connection has a key file.
3. **Password**, and *keyboard-interactive* with the same password (used by many servers for password login).

## Password

- Saved in the connection: used automatically.
- Empty: t-SSH asks at every connect. After 3 wrong attempts it stops.
- The password you typed is offered as **Send password** in the session menu (handy for `sudo`).

> Passwords are stored **unencrypted** in the flash of the T-Deck. Leave the field empty if that matters.

## Private keys

1. Create a key on a PC, e.g.
   ```bash
   ssh-keygen -t ed25519 -f id_ed25519 -C t-deck
   ssh-copy-id -i id_ed25519.pub user@server
   ```
2. Copy the **private** key (`id_ed25519`, no `.pub`) into the folder **`/ssh/`** on the SD card (FAT32).
3. In the connection editor tap **Key** and choose the file.
4. If the key has a passphrase, enter it into the password field (it is labelled *Passphrase* then).

Supported: OpenSSH format (`-----BEGIN OPENSSH PRIVATE KEY-----`) and PEM, with ed25519, ECDSA and RSA keys. Files
ending in `.pub`, `known_hosts` and files over 16 KB are not listed.

The key is read from the card at every connect, so the card must stay in.
