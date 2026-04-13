# 💻🔋 macpow Web Dashboard

<p align="center">
  <img src="./screenshot.png" width="80%" alt="macpow web dashboard screenshot"/>
</p>

<p align="center">
  <a href="https://github.com/k06a/macpow"><img src="https://img.shields.io/badge/inspired%20by-k06a%2Fmacpow-orange?logo=github" alt="Inspired by macpow"/></a>
  <img src="https://img.shields.io/badge/platform-Web%20(any%20OS)-blue?logo=googlechrome" alt="Platform: Web"/>
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License"/>
  <img src="https://img.shields.io/badge/built%20with-HTML%20%2F%20CSS%20%2F%20JS-yellow" alt="Built with HTML/CSS/JS"/>
  <img src="https://img.shields.io/badge/no%20build%20tools-required-brightgreen" alt="No build tools"/>
</p>

> A **browser-based real-time power monitoring dashboard** inspired by [macpow](https://github.com/k06a/macpow) — the terminal power tree UI for Apple Silicon Macs.  
> Works on **macOS, Windows, and Linux** — no installation required. Just open `index.html`.

---

## ✨ Features

| Feature | Details |
|---------|---------|
| 🌳 **Power Tree** | Collapsible tree: SoC → CPU → E-Cores / P-Cores, GPU, ANE, DRAM, Fabric, SSD, Display, Fans, Peripherals, Processes |
| 📊 **Live Sparklines** | Per-row animated history bars showing last 80 data points |
| ⚡ **Color-coded Power** | Green < 1W · Yellow 1–5W · Orange 5–10W · Red ≥ 10W |
| 📈 **Pinned Bottom Chart** | Full-width history chart — press `Space` to pin any row |
| 🔍 **Search / Filter** | Search components by name, filter by power level, set min power threshold |
| ⚙ **Advanced Options** | Font size, row density, accent color, temperature unit (°C/°F), power unit (W/mW), column toggles |
| 📤 **Export** | Export current data snapshot as **JSON** or **CSV** |
| ⌨ **Keyboard Navigation** | Full keyboard support (arrow keys, Space, +/-, r, Ctrl+F) |
| 🚫 **No dependencies** | Pure HTML + CSS + Vanilla JS — no Node.js, no build step |

---

## 🚀 Quick Start

### Option 1 — Open directly in your browser
```bash
# Clone this repo
git clone https://github.com/YOUR_USERNAME/macpow-web.git
cd macpow-web

# Just open the file — no server needed!
# On macOS:
open index.html
# On Windows:
start index.html
# On Linux:
xdg-open index.html
```

### Option 2 — Serve locally (optional, for live reload)
```bash
# Python 3
python -m http.server 8080

# Then open: http://localhost:8080
```

---

## 🖼 Dashboard Layout

```
┌──────────────────────────────────────────────────── macpow ──────────────────────────┐
│ Component                        Freq       Temp      Power      Cumulative  History  │
├──────────────────────────────────────────────────────────────────────────────────────┤
│ Battery 72% (4h 31m, 78.1 Wh)             34°C      -9.426 W    1.101 Wh   ███████  │
│ ▼ Apple M5 Max                                        9.426 W    1.100 Wh   ███████  │
│   ▼ SoC                                               4.898 W  642.42 mWh   ███████  │
│     ▼ CPU (18 cores, 15%)        2845 MHz  49°C       2.357 W  347.97 mWh   ███████  │
│       ▼ E-Cores (12 cores, 5%)   1556 MHz  49°C       1.031 W   96.09 mWh   ██████   │
│         PACC_0  ( 73%)  ▓▓▓▓▓▓▓░░░          49°C     0.256 W    0.00 mWh   █████    │
│         ...                                                                           │
│       ▼ P-Cores (6 cores, 36%)   2845 MHz  49°C       1.326 W  251.88 mWh   ███████  │
│       GPU (40 cores, 10%)         732 MHz  48°C       0.146 W   14.49 mWh   █████    │
│       DRAM (105.6/128 GB)                  48°C       0.481 W   56.41 mWh   █████    │
│       Fabric                                          1.791 W  220.96 mWh   ███████  │
│   ▼ SSD (APPLE SSD AP8192Z)                33°C     ≈0.031 W   −2.43 mWh   ████     │
│   Display (31% brightness)                 31°C       0.452 W   35.07 mWh   ████     │
│   ▼ Peripherals                                      ≈0.058 W    4.04 mWh   ████     │
│     WiFi (en0, 802.11ax 5GHz)              ↓35.6 KB/s  ↑15.8 KB/s          ████     │
│     Bluetooth (3 devices)                            ≈0.030 W   −1.89 mWh   ████     │
│ ▼ Software — top 10 by energy                        95.3 mW    5.43 mWh   ████     │
│   Cursor (pid 67669, 1.22 GB)                         0.4 mW    0.54 mWh   ██       │
├──────────────────────────────────────────────────────────────────────────────────────┤
│ 📌 CPU (18 cores) — 2.357 W                                                          │
│  ████░░████████████░░████████████████░░░████████████░░░████████████████░░░███████    │
├──────────────────────────────────────────────────────────────────────────────────────┤
│ q quit  r reset  a avg  l interval  ↑↓←→ tree  Space pin  Ctrl+F search             │
└──────────────────────────────────────────────────────────────────────────────────────┘
```

---

## ⌨ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `↑` / `↓` | Move selection up / down |
| `←` / `→` | Collapse / expand tree node |
| `+` / `=` | Expand all nodes |
| `-` | Collapse all nodes |
| `Space` | Pin selected row to bottom chart |
| `r` | Reset all cumulative totals |
| `a` | Cycle SMA smoothing: 0s → 5s → 10s |
| `l` (via button) | Cycle refresh interval: 250ms → 500ms → 1s → 2s |
| `Ctrl+F` | Open search bar |
| `Esc` | Close search bar |
| `PgUp` / `PgDn` | Jump 10 rows |
| `Home` | Jump to top |

---

## ⚙ Advanced Options

Click the **⚙ Options** button in the toolbar to open the Advanced Options panel:

### Display
- **Font Size** — Slider from 10px to 16px
- **Row Density** — Compact / Normal / Loose
- **Accent Color** — 6 color swatches (blue, green, yellow, orange, purple, cyan)
- **Background Intensity** — Slider from very dark to lighter dark

### Measurement
- **Refresh Interval** — 250ms / 500ms / 1s / 2s
- **Smoothing (SMA)** — 0s / 5s / 10s window
- **Temperature Unit** — °C or °F
- **Power Unit** — Watts or milliwatts (mW)

### Filters
- **Power Level Filter** — Show all / green (<1W) / yellow (1–5W) / orange (5–10W) / red (≥10W)
- **Min Power Threshold** — Hide rows below a given wattage

### Columns
Toggle visibility of: Frequency · Temperature · Cumulative Energy · Sparklines · CPU Util Bars

### Bottom Chart
- Chart height slider
- Auto-pin to top power consumer
- Animate bars toggle

### Export
- 📄 Download as **JSON**
- 📊 Download as **CSV**
- 📋 Copy JSON to **clipboard**

---

## 📊 Color Legend

| Color | Power Range | Meaning |
|-------|------------|---------|
| 🟢 Green | < 1 W | Low power |
| 🟡 Yellow | 1 – 5 W | Moderate power |
| 🟠 Orange | 5 – 10 W | High power |
| 🔴 Red | ≥ 10 W | Very high power |
| 🔵 Blue | Negative | Charging / input |
| ⚫ Gray | 0 W | Idle / inactive |

---

## 🗂 Project Structure

```
macpow-web/
├── index.html          # Complete dashboard (single file, no dependencies)
├── screenshot.png      # Original macpow TUI screenshot (reference)
├── README.md           # This file
└── src/                # Original Rust source (from k06a/macpow)
    └── ...
```

---

## 🔗 Credits & Inspiration

This web dashboard is inspired by and based on the data model from:

> **[macpow](https://github.com/k06a/macpow)** by [@k06a](https://github.com/k06a)  
> Real-time power tree TUI for Apple Silicon — MIT License

The original `macpow` tool reads directly from macOS hardware interfaces (IOReport, SMC, IORegistry, CoreAudio, Mach/kernel APIs) to display per-component power draw, temperatures, frequencies, CPU utilization, and per-process energy attribution. **No sudo required.**

> ⚠ **Note:** This web dashboard uses **simulated data** for demonstration. To connect real hardware data, run `macpow --json` on a Mac and pipe the output to a local WebSocket server.

---

## 🤝 Contributing

Pull requests welcome! Ideas for improvement:
- [ ] WebSocket backend to connect real `macpow --json` output
- [ ] Mobile-responsive layout
- [ ] Dark/light theme toggle
- [ ] More chart types (line chart, area chart)
- [ ] Persistent user settings via localStorage

---

## 📄 License

[MIT](LICENSE) — feel free to use, modify, and distribute.
