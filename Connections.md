# Connections

## The list

<img src="images/list.png" alt="Connection list" width="320">

After start t-SSH shows the saved connections:

- **FAVORITES** (amber badge) on top, sorted by name.
- **CONNECTIONS** below, the most recently used first.
- Each entry shows the nickname and `user@host[:port]`; a key symbol means login with a private key.

| Input | Effect |
|---|---|
| Tap / trackball click | connect |
| Long press / hold the click | menu of this connection |
| Trackball up/down | select |
| **+ New** | new connection |
| **Quick** | quick connect |
| WiFi symbol | WiFi networks |
| Gear | [[Settings]] |

The header shows the WiFi symbol when connected (✗ when not) and the battery level.

## Connection menu

<img src="images/hostmenu.png" alt="Connection menu" width="320">

Connect, Edit, Add to / Remove from favorites, Duplicate (opens the copy in the editor), Delete (asks first).

## Editor

<img src="images/edit.png" alt="Connection editor" width="320">

| Field | Meaning |
|---|---|
| Nickname | name in the list (optional; empty shows `user@host`) |
| Host | host name, IP address or `name.local` (mDNS) |
| Port | default 22 |
| Username | login name |
| Password | saved password; **empty = ask at every connect**. With a key file: the key's passphrase |
| Key | private key from the SD card, see [[Keys and login|Keys-and-login]] |
| Favorite | show on top of the list |

The keyboard types into the selected field; Enter or the trackball moves to the next field. **Save** checks that a
host is set and the port is valid.

## Quick connect

<img src="images/quick.png" alt="Quick connect" width="320">

Type `user@host`, `user@host:port` or `user@[ipv6]:port` and press Enter. With *Save to connections* it is added to
the list.

## Host keys

<img src="images/hostkey.png" alt="New host key" width="320">

On the first connection to a host t-SSH shows its key type and SHA256 fingerprint (compare it with
`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` on the server):

- **Accept and save** – remembered for `host:port`; next time no question.
- **Accept once** – connect, ask again next time.
- **Cancel** – disconnect.

If a saved host key **has changed**, t-SSH shows a red warning and focuses *Cancel*. That happens after reinstalling
the server – or when someone intercepts the connection. Saved keys can be cleared in [[Settings]].

## Connecting

While connecting, t-SSH shows the steps (connect, authenticate, open shell); **Cancel** stops. If the login fails,
the reason is shown with **Retry**, **Edit connection** and **Back**:

<img src="images/failed.png" alt="Connection failed" width="320">
