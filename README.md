# NERV // EVA-UI for Marzban & Decoy Relay

Custom **Neon Genesis Evangelion (NERV / MAGI)** themed subscription page for [Marzban](https://github.com/Gozargah/Marzban) and an interactive `EMERGENCY` → `A.T. FIELD` decoy landing page for Nginx / `tproxy-server`.

## Features

### 1. Subscription Page (`subscription/index.html`)
- **3 Switchable Themes** (`ORIGINAL`, `MODERN`, `MONO`) persisted in `localStorage`
- **Authentic CRT Overlay** (scanlines, RGB aperture grille, vignette)
- **7-Segment SVG Timer** (`ACTIVE TIME REMAINING // 活動限界まで`) with `INTERNAL` / `EXTERNAL` gradient modes and clickable speed controls (`STOP`, `SLOW`, `NORMAL`, `RACING`, `DANGER`)
- **Tactical Alert Bar** (`STANDBY`, `PATTERN BLUE`, `CRITICAL`, `BERSERK 400%`)
- **Phase Harmonics (`同調波形`)** — multi-trace phase-shifted sine waves with spectral colors and phase ellipses
- **A.T. Field Monitor (`絶対領域`)** — animated hexagonal grid, QR code, 1-click import buttons (`Happ`, `v2rayNG`, `Hiddify`, `Streisand`, `Shadowrocket`, `Clash / Mihomo`), and individual channel list (`SYNAPSE CONNECTORS`)
- **Triad Consensus (`三層決議`)** — interactive `MELCHIOR·1` / `BALTHASAR·2` / `CASPER·3` diagram with animated data packets

### 2. Decoy Landing Page (`decoy/index.html`)
- **Phase 1 (`EMERGENCY`)**: flat-top glowing hexagons gradually appear in random order, then pulse with neon red glow until the user clicks `ACKNOWLEDGE`
- **Phase 2 (`A.T. FIELD MONITOR`)**: reveals the edge telemetry & stream relay panel with live UTC clock

## Installation

### Marzban Subscription Template
1. Copy `subscription/index.html` to `/var/lib/marzban/templates/subscription/index.html`.
2. Enable custom templates in `/opt/marzban/.env`:
   ```env
   CUSTOM_TEMPLATES_DIRECTORY="/var/lib/marzban/templates/"
   SUBSCRIPTION_PAGE_TEMPLATE="subscription/index.html"
   ```
3. Restart Marzban: `docker restart marzban-marzban-1`.

### Decoy Page (Nginx / `tproxy-server`)
Copy `decoy/index.html` to `/var/www/html/index.html` (and restart `tproxy-server` if used as `public_dir`).

## Credits & References
- **UI Inspiration & Design System:** [EVA-UI](https://www.ff.bio/ui/evangelion) by Soham Waychal (`ff.bio`)
- **VPN Panel:** [Marzban](https://github.com/Gozargah/Marzban)
- **Telegram WEB Proxy Relay:** [telegramdesktop/tproxy-server](https://github.com/telegramdesktop/tproxy-server)
- **QR Code Generation:** [QRCode.js](https://github.com/davidshimjs/qrcodejs)
- **Typography:** [Google Fonts](https://fonts.google.com/) (`Shippori Mincho`, `Barlow Condensed`, `League Gothic`, `Share Tech Mono`)

## License
Distributed under the [MIT License](LICENSE).

