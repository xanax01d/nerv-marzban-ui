<p align="center">
  <img src="assets/nerv-hero.svg" alt="NERV MARZBAN UI Banner" width="100%">
</p>

<p align="center">
  <img src="assets/nerv-status-bar-v2.svg" alt="NERV Status Modules" width="100%">
</p>

> [!IMPORTANT]
> **CLASSIFIED // MAGI-01 INTERFACE:** Drop-in **Neon Genesis Evangelion** subscription terminal for [Marzban](https://github.com/Gozargah/Marzban) and an animated `EMERGENCY` → `A.T. FIELD` decoy relay page for Nginx / [`tproxy-server`](https://github.com/telegramdesktop/tproxy-server). Zero build steps, single-file templates, dynamic cluster & user telemetry.

<p align="center"><img src="assets/nerv-divider.svg" width="100%" alt="divider"></p>

<p align="center"><img src="assets/nerv-sec-01.svg" alt="01 // VISUAL TELEMETRY" width="100%"></p>

<p align="center"><img src="assets/nerv-sub-01a.svg" alt="UNIT-01 // SUBSCRIPTION TERMINAL" width="100%"></p>

| DESKTOP (`1440×900`) | MOBILE (`390×844`) |
| :---: | :---: |
| <img src="assets/desktop-preview.png" alt="Desktop Subscription Preview" width="600"> | <img src="assets/mobile-preview.png" alt="Mobile Subscription Preview" width="220"> |

<p align="center"><img src="assets/nerv-sub-01b.svg" alt="ALERT // DECOY RELAY" width="100%"></p>

| DESKTOP (`1440×900`) | MOBILE (`390×844`) |
| :---: | :---: |
| <img src="assets/decoy-preview.png" alt="EMERGENCY Decoy Desktop Preview" width="600"> | <img src="assets/decoy-mobile-preview.png" alt="EMERGENCY Decoy Mobile Preview" width="220"> |

<p align="center"><img src="assets/nerv-sub-01c.svg" alt="POST-ACKNOWLEDGE STATE — A.T. FIELD MONITOR" width="100%"></p>

| DESKTOP (`1440×900`) | MOBILE (`390×844`) |
| :---: | :---: |
| <img src="assets/decoy-relay-preview.png" alt="A.T. Field Relay Desktop Preview" width="600"> | <img src="assets/decoy-relay-mobile-preview.png" alt="A.T. Field Relay Mobile Preview" width="220"> |

<p align="center"><img src="assets/nerv-divider.svg" width="100%" alt="divider"></p>

<p align="center"><img src="assets/nerv-sec-02.svg" alt="02 // SYSTEM MODULES" width="100%"></p>

<p align="center"><img src="assets/nerv-magi-v3.svg" alt="MAGI Triad Consensus and Phase Harmonics" width="100%"></p>

<p align="center"><img src="assets/nerv-controls-v1.svg" alt="7-Segment Timer &amp; Alert Presets" width="100%"></p>

<p align="center"><img src="assets/nerv-themes-v3.svg" alt="ORIGINAL / MODERN / MONO Themes" width="100%"></p>

| MODULE | CODE | TELEMETRY & BEHAVIOR |
| :--- | :--- | :--- |
| **Switchable Themes** | `ORIGINAL / MODERN / MONO` | Instant theme switch in header, persisted in `localStorage` |
| **CRT Phosphor FX** | `SCANLINES + RGB GRILLE` | Dark scanline mask, subtle RGB aperture grille & curved tube vignette |
| **7-Segment SVG Clock** | `活動限界まで` | Skewed bold 7-segment display with centiseconds + `INTERNAL` (red) / `EXTERNAL` (yellow-green gradient) |
| **Tempo & Alert Controls** | `STANDBY → BERSERK 400%` | `STOP` pauses all animations; `SLOW` / `NORMAL` / `RACING` / `DANGER` control live speed & `SYNC` ratio |
| **Phase Harmonics** | `同調波形` | 12 phase-shifted spectral sine traces, phase ellipses & `-5..+5` calibration scale |
| **A.T. Field Monitor** | `絶対領域` | Animated hexagonal field, QR code, copyable link & 1-click imports (`Happ`, `v2rayNG`, `Hiddify`, `Streisand`, `Shadowrocket`, `Clash`) |
| **Synapse Connectors** | `神経接続` | Channel list (`CH-01..CH-N`) with sweeping signal pulse & one-click copy |
| **Triad Consensus** | `三層決議` | Interactive `MELCHIOR·1` / `BALTHASAR·2` / `CASPER·3` diagram with animated bus packets |
| **Dynamic Cluster Parsing** | `AUTO-DETECT` | Extracts unit name, host, port & cluster code from Jinja2 `user` object and link remarks |
| **Emergency Decoy** | `非常事態` | Random-order hex grid reveal + neon red pulse → `ACKNOWLEDGE` reveals the relay panel |

<p align="center"><img src="assets/nerv-divider.svg" width="100%" alt="divider"></p>

<p align="center"><img src="assets/nerv-sec-03.svg" alt="03 // UMBILICAL DEPLOYMENT" width="100%"></p>

<p align="center"><img src="assets/nerv-deploy-v1.svg" alt="Umbilical Deployment Sequence" width="100%"></p>

<p align="center"><img src="assets/nerv-sub-03a.svg" alt="TARGET A // MARZBAN SUBSCRIPTION TERMINAL" width="100%"></p>
```bash
mkdir -p /var/lib/marzban/templates/subscription
curl -sL https://raw.githubusercontent.com/xanax01d/nerv-marzban-ui/main/subscription/index.html \
  -o /var/lib/marzban/templates/subscription/index.html
```
Enable custom templates in `/opt/marzban/.env`:
```env
CUSTOM_TEMPLATES_DIRECTORY="/var/lib/marzban/templates/"
SUBSCRIPTION_PAGE_TEMPLATE="subscription/index.html"
```
Restart Marzban:
```bash
docker restart marzban-marzban-1
```

<p align="center"><img src="assets/nerv-sub-03b.svg" alt="TARGET B // DECOY RELAY PAGE" width="100%"></p>
```bash
curl -sL https://raw.githubusercontent.com/xanax01d/nerv-marzban-ui/main/decoy/index.html \
  -o /var/www/html/index.html
```
> [!TIP]
> If served via [`telegramdesktop/tproxy-server`](https://github.com/telegramdesktop/tproxy-server) (`public_dir`), run `systemctl restart tproxy-server` after replacing `index.html` since static files are cached on startup.

<p align="center"><img src="assets/nerv-divider.svg" width="100%" alt="divider"></p>

<p align="center"><img src="assets/nerv-sec-04-v2.svg" alt="04 // ARCHITECTURE &amp; FILE MAP" width="100%"></p>

<p align="center"><img src="assets/nerv-architecture.svg" alt="NERV Umbilical Routing Architecture" width="100%"></p>

```text
nerv-marzban-ui/
├── subscription/
│   └── index.html              # Marzban Jinja2 subscription UI (NERV / EVA-UI)
├── decoy/
│   └── index.html              # EMERGENCY hex overlay + A.T. Field relay decoy
├── assets/
│   ├── nerv-hero.svg           # Header SVG banner (NERV + TRIAD)
│   ├── nerv-status-bar-v2.svg  # Tactical status badges SVG
│   ├── nerv-magi-v3.svg        # Triad consensus & phase harmonics SVG
│   ├── nerv-controls-v1.svg    # 7-segment clock & alert presets SVG
│   ├── nerv-themes-v3.svg      # Theme matrix (ORIGINAL / MODERN / MONO)
│   ├── nerv-deploy-v1.svg      # 3-step umbilical deployment pipeline SVG
│   ├── nerv-credits-v1.svg     # Credits & MIT clearance cards SVG
│   ├── nerv-sec-01..05.svg     # Section header SVGs
│   ├── nerv-sub-01..03*.svg    # Tactical sub-header SVGs
│   ├── nerv-architecture.svg   # Umbilical routing diagram SVG
│   ├── nerv-divider.svg        # Hazard stripe divider
│   ├── nerv-end.svg            # NERV / MAGI terminal footer SVG
│   └── *-preview.png           # Desktop & mobile screenshots
├── LICENSE                     # MIT License
└── README.md
```

<p align="center"><img src="assets/nerv-divider.svg" width="100%" alt="divider"></p>

<p align="center"><img src="assets/nerv-sec-05-v2.svg" alt="05 // REFERENCES &amp; LICENSE" width="100%"></p>

<p align="center"><img src="assets/nerv-credits-v1.svg" alt="External Synapse Links &amp; MIT Clearance" width="100%"></p>

- **UI Inspiration & Design System:** [EVA-UI](https://www.ff.bio/ui/evangelion) by Soham Waychal (`ff.bio`)
- **VPN Panel:** [Gozargah/Marzban](https://github.com/Gozargah/Marzban)
- **Telegram WEB Proxy Relay:** [telegramdesktop/tproxy-server](https://github.com/telegramdesktop/tproxy-server)
- **QR Code Generator:** [QRCode.js](https://github.com/davidshimjs/qrcodejs)
- **Typography:** [Google Fonts](https://fonts.google.com/) (`Shippori Mincho`, `Barlow Condensed`, `League Gothic`, `Share Tech Mono`)

Licensed under the [MIT License](LICENSE).

<p align="center"><img src="assets/nerv-end.svg" alt="NERV Footer" width="100%"></p>
