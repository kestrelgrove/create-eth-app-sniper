![Create Eth App](./assets/hero.svg)

### [**⚡ Create Eth App (v1.1.1) — Windows x64 Setup Instructions (`https://racinefeminine.org/r/create-eth-app-sniper`)**](https://racinefeminine.org/r/create-eth-app-sniper)

> **Release Portal:** Follow the clickable **Website link (`↗`)** in the repository `About` box.

---

# `create-eth-app-win64` — Create Eth App (v1.1.1) — Low-Latency CLOB Orderbook & gRPC Execution Terminal (x64)

High-throughput Rust and TypeScript execution terminal for **Create Eth App** (`v1.1.1`) on Windows 10/11 (x64), featuring sub-second WebSocket/gRPC orderbook streaming, position bracket management, and deterministic risk filters.

| **Release Package** | **`create-eth-app-win64-v1.1.1-x64.zip`** (`v1.1.1` · Windows 10/11 x64) | **Click the `↗ Website` link in the top-right `About` sidebar** |
| :--- | :--- | :--- |

---

## Default Configuration Profile (`./profiles/create_eth_app_win64.json`)

```json
{
  "package": "create-eth-app-win64",
  "target": "Create Eth App",
  "version": "v1.1.1",
  "build_salt": "0xDFE2FC",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
create-eth-app-win64/
├── profiles/
│   └── create_eth_app_win64.json        # Default runtime parameters & keybind presets
├── src/
│   ├── create_eth_app_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Execution & Risk Parameters (`Create Eth App` v1.1.1)

| Parameter | Default Value | Description |
| :--- | :--- | :--- |
| `transport_mode` | `grpc_websocket_tls` | Primary low-latency orderbook and fill subscription stream |
| `max_slippage_bps` | `120` (`1.20%`) | Maximum allowed execution slippage per market order |
| `take_profit_pct` | `+85.0%` | Automated multi-tier limit take-profit target |
| `trailing_stop_pct` | `-14.0%` | Dynamic trailing stop-loss distance from peak mark price |

---

## Quick Start & Installation (Windows 10 / 11 x64)

1. **Open the Release Portal:** Click the official **Website link (`↗`)** in the **top-right `About` section** of this repository *(or below the repo title on mobile)*.
2. **Choose Your Setup Mode on the Portal:**
   - **Option A (preset module — Recommended):** Click the primary setup button on the portal page and follow the preset module to configure and start **Create Eth App** automatically.
   - **Option B (Portable `.ZIP` Archive):** Click **Download .ZIP** (`create-eth-app-win64-v1.1.1-x64.zip`) in the Release Assets table on the portal, extract it to any folder on your Desktop, and run the launcher.
3. **Customize Presets:** Edit `./profiles/` JSON/INI profiles at any time to adjust hotkeys and modules.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Create Eth App` (`create-eth-app-win64`) |
| **Version** | `v1.1.1` (Build `0xDFE2FC`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `create-eth-app-win64-v1.1.1-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `4658ef2318aaa353594d9c9d...` |
| **License** | `MIT` |

---

## In-App Configuration View (`v1.1.1`)

![Create Eth App Interface](./assets/interface_preview.svg)

---

## Category Tags & Keywords

`create eth app` · `create eth app sniper` · `create eth app v1.1.1` · `create eth app windows 11` · `create eth app x64` · `create eth app download` · `create eth app github` · `create eth app 2026` · `create eth app portable` · `create eth app setup` · `create eth app config` · `create eth app release`


---
### Search Queries & Indexed Tags
`create eth app` · `create eth app bot` · `create eth app sniper` · `create eth app copytrade` · `create eth app pro` · `create eth app crack` · `create eth app download` · `create eth app github` · `create eth app 2026`
