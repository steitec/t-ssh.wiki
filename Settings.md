# Settings

<img src="images/settings.png" alt="Settings" width="320">

| Item | Effect |
|---|---|
| Font | terminal font size (tap to cycle), see [[Terminal]] |
| Trackball | *arrow keys*: rolling sends cursor keys; *scroll history*: rolling up/down scrolls back |
| Forget known host keys | t-SSH asks again for every host's key |
| WiFi | network settings (below) |
| Back to T-Boot | start the launcher (only under T-Boot) |

At the bottom: version, free memory and where the data is stored.

## WiFi

t-SSH connects to the network **T-Boot** is set up with (it only reads T-Boot's credentials). To use another network
open **WiFi** (in the list's toolbar or in Settings), **Scan**, choose a network and enter the password. That network
is saved for t-SSH only; **Use T-Boot's network** switches back.

`.local` names (mDNS) work, e.g. `raspberrypi.local`.
