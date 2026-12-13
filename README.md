<div align="center">

# 特務機関 // NERV MARZBAN UI

**Neon Genesis Evangelion (NERV / MAGI) control-room templates for [Marzban](https://github.com/Gozargah/Marzban) & decoy relays.**

[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b.svg?style=flat-square)](LICENSE)
[![Marzban](https://img.shields.io/badge/Marzban-Subscription_UI-ef2318.svg?style=flat-square)](https://github.com/Gozargah/Marzban)
[![Themes](https://img.shields.io/badge/Themes-Original_%7C_Modern_%7C_Mono-5ef2a0.svg?style=flat-square)](#features)
[![Zero Build](https://img.shields.io/badge/Build-Pure_HTML%2FCSS%2FJS-38bdf8.svg?style=flat-square)](#quick-install)

</div>

---

## Preview

| Desktop (`1440×900`) | Mobile |
| :---: | :---: |
| <img src="assets/desktop-preview.png" alt="Desktop Subscription Preview" width="600"> | <img src="assets/mobile-preview.png" alt="Mobile Subscription Preview" width="220"> |

### Decoy Page (`EMERGENCY` Overlay → `A.T. FIELD` Relay)

| Desktop (`1440×900`) | Mobile |
| :---: | :---: |
| <img src="assets/decoy-preview.png" alt="EMERGENCY Decoy Desktop Preview" width="600"> | <img src="assets/decoy-mobile-preview.png" alt="EMERGENCY Decoy Mobile Preview" width="220"> |

<p align="center">
  <em>After clicking <code>ACKNOWLEDGE</code>:</em>
</p>

| Desktop (`1440×900`) | Mobile |
| :---: | :---: |
| <img src="assets/decoy-relay-preview.png" alt="A.T. Field Relay Desktop Preview" width="600"> | <img src="assets/decoy-relay-mobile-preview.png" alt="A.T. Field Relay Mobile Preview" width="220"> |

---

## Features

| Module | Description |
| :--- | :--- |
| **Themes (`ORIGINAL` / `MODERN` / `MONO`)** | Switchable in header and persisted in `localStorage` |
| **CRT Monitor FX** | Authentic dark scanlines, RGB aperture grille & vignette |
| **7-Segment SVG Timer (`活動限界まで`)** | Live countdown / UTC clock with `INTERNAL` (red) & `EXTERNAL` (yellow-green gradient) power states + speed controls (`STOP`, `SLOW`, `NORMAL`, `RACING`, `DANGER`) |
| **Tactical Alert Bar** | `STANDBY`, `PATTERN BLUE`, `CRITICAL`, `BERSERK 400%` modes |
| **Phase Harmonics (`同調波形`)** | 12-trace phase-shifted sine waves with spectral palette & phase ellipses |
| **A.T. Field Monitor (`絶対領域`)** | Animated hexagonal field, QR code, copyable sub URL & 1-click app imports |
| **Synapse Connectors (`神経接続`)** | Individual channel list with sweep animation & one-click copy |
| **Triad Consensus (`三層決議`)** | Interactive `MELCHIOR·1` / `BALTHASAR·2` / `CASPER·3` diagram with animated bus packets |
| **Dynamic Cluster Detection** | Automatically parses `user.username`, host, port, and cluster name from `subscription_url` and link remarks |
| **Decoy Page (`decoy/index.html`)** | Random-reveal pulsing `EMERGENCY` hex grid that transitions to `A.T. FIELD MONITOR` on `ACKNOWLEDGE` |

### Supported Clients (1-Click Import)
- **Happ** (`happ://add/...`)
- **v2rayNG** (`v2rayng://install-config?url=...`)
- **Hiddify** (`hiddify://import/...`)
- **Streisand** (`streisand://import/...`)
- **Shadowrocket** (`sub://...`)
- **Clash / Mihomo** (`clash://install-config?url=...`)

---

## Quick Install

### 1. Marzban Subscription Page
```bash
mkdir -p /var/lib/marzban/templates/subscription
curl -sL https://raw.githubusercontent.com/xanax01d/nerv-marzban-ui/main/subscription/index.html \
  -o /var/lib/marzban/templates/subscription/index.html
```
Add to `/opt/marzban/.env`:
```env
CUSTOM_TEMPLATES_DIRECTORY="/var/lib/marzban/templates/"
SUBSCRIPTION_PAGE_TEMPLATE="subscription/index.html"
```
Restart Marzban:
```bash
docker restart marzban-marzban-1
```

### 2. Decoy Page (Nginx / `tproxy-server`)
```bash
curl -sL https://raw.githubusercontent.com/xanax01d/nerv-marzban-ui/main/decoy/index.html \
  -o /var/www/html/index.html
```
*(If served via [`tproxy-server`](https://github.com/telegramdesktop/tproxy-server), restart `tproxy-server.service` after updating `public_dir`.)*

---

## Credits & References
- **UI Inspiration & Design System:** [EVA-UI](https://www.ff.bio/ui/evangelion) by Soham Waychal (`ff.bio`)
- **VPN Panel:** [Marzban](https://github.com/Gozargah/Marzban)
- **Telegram WEB Proxy Relay:** [telegramdesktop/tproxy-server](https://github.com/telegramdesktop/tproxy-server)
- **QR Code Generation:** [QRCode.js](https://github.com/davidshimjs/qrcodejs)
- **Typography:** [Google Fonts](https://fonts.google.com/) (`Shippori Mincho`, `Barlow Condensed`, `League Gothic`, `Share Tech Mono`)

## License
Distributed under the [MIT License](LICENSE).
