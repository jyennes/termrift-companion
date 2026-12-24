# TermRift Companion

The desktop side of TermRift. It lets the TermRift Android app see and control this computer: running
apps, saved commands, and power. It runs quietly in the background and only answers phones you pair.

## Install

> The first release here is not out yet. The links below start working when it is.

**Windows:** download
[TermRift-Companion-Windows-Setup.exe](https://github.com/jyennes/termrift-companion/releases/latest/download/TermRift-Companion-Windows-Setup.exe)
and run it. It updates itself. The installer is not signed yet, so Windows may show an "unknown publisher" notice.

**Mac:** install [Node.js](https://nodejs.org) 20 or newer, then run this in Terminal. Run it again to update.

```bash
curl -fsSLo /tmp/termrift-install.sh https://github.com/jyennes/termrift-companion/releases/latest/download/install-companion.sh && /bin/bash /tmp/termrift-install.sh
```

**From your phone:** if the computer already has SSH turned on, open a terminal to it in TermRift, then
choose **Set up TermRift Companion** and **Set up for me**.

## Pair your phone

Open the Companion, choose **Pairing**, and scan the QR code with TermRift. Use it only on a network you
trust, or over Tailscale: traffic on your home network is not encrypted.
