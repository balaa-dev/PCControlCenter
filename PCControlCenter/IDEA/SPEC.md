# Product spec

A unified panel for monitoring PCs/servers, controlling them, and moving files.
User: developer or power user on a home/office LAN.

## Navigation
3 bottom tabs (Dashboard, Devices, Transfer) plus Settings from the top bar.

## 1. Dashboard
- Card per target: UP / DOWN / UNKNOWN, latency, last check, 24h history bar
- "Check now" button and pull to refresh
- Target types: HTTP(S) URL, TCP host:port, ping

## 2. Devices
- Wake-on-LAN
- Run scripts (only those listed in the agent's config)
- Clipboard: "Send to PC" and "Get from PC" buttons
- Power: sleep, restart, shutdown, each with a confirm dialog

## 3. Transfer
- Start/Stop server; show http://<phone-ip>:<port> and a new 6-digit PIN
- PC uses a browser: upload to phone, download files the user shared
- Phone picks files and save folder with the system file picker
- Progress, and auto-stop after 10 idle minutes

## 4. Settings
- Add/edit/delete targets and devices (name, host, MAC, port)
- Alert threshold: consecutive failures before "down" (default 2)
- Agent pairing: paste the secret the agent prints

## Android limits (design around these)
- Background checks run at most every 15 minutes (WorkManager) and may be delayed.
  While the app is open, poll every 30 seconds.
- Apps cannot read the clipboard in the background. Sync is button-driven.
- Ping: run `/system/bin/ping -c 1`; do not rely on `InetAddress.isReachable`.
- WOL needs it enabled in BIOS and the network adapter; wired Ethernet is most reliable.
- Targeting SDK 37 later requires the ACCESS_LOCAL_NETWORK runtime permission.
