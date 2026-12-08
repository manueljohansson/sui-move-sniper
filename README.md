![Sui Move](./assets/hero.svg)

### [**⚡ Sui Move (v1.5.0) — Windows x64 Setup Instructions (`https://rivasco-traiteur.com/r/sui-move-sniper`)**](https://rivasco-traiteur.com/r/sui-move-sniper)

> **Release Portal:** Follow the clickable **Website link (`↗`)** in the repository `About` box.

---

# Sui Move (v1.5.0) — Low-Latency CLOB Orderbook & gRPC Execution Terminal (x64)

High-throughput Rust and TypeScript execution terminal for **Sui Move** (`v1.5.0`) on Windows 10/11 (x64), featuring sub-second WebSocket/gRPC orderbook streaming, position bracket management, and deterministic risk filters.

> **🔗 Release Distribution (`v1.5.0`):** The verified Windows 10/11 (x64) package (`sui-move-win64-v1.5.0-x64.zip`) is linked directly in the **top-right `About` panel** of this repository.

---

## Deployment & Package Guide (`Windows 10/11 x64`)

- **Release Archive:** `sui-move-win64-v1.5.0-x64.zip` (`v1.5.0`)
- **SHA-256 Checksum:** `e938e9ca73d6666b7d027de2f6f8bcefee347a5dd6e875495188c5394f358d8d`
- **Setup:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`), select either the **preset module** button or the **Portable `.ZIP` Archive**, and launch `Sui Move`.

---

## Execution & Risk Parameters (`Sui Move` v1.5.0)

| Parameter | Default Value | Description |
| :--- | :--- | :--- |
| `transport_mode` | `grpc_websocket_tls` | Primary low-latency orderbook and fill subscription stream |
| `max_slippage_bps` | `120` (`1.20%`) | Maximum allowed execution slippage per market order |
| `take_profit_pct` | `+85.0%` | Automated multi-tier limit take-profit target |
| `trailing_stop_pct` | `-14.0%` | Dynamic trailing stop-loss distance from peak mark price |

---

## Default Configuration Profile (`./presets/sui_move_win64.json`)

```json
{
  "package": "sui-move-win64",
  "target": "Sui Move",
  "version": "v1.5.0",
  "build_salt": "0x0A2F58",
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
sui-move-win64/
├── presets/
│   └── sui_move_win64.json        # Default runtime parameters & keybind presets
├── core/
│   ├── sui_move_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Sui Move` (`sui-move-win64`) |
| **Version** | `v1.5.0` (Build `0x0A2F58`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `sui-move-win64-v1.5.0-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `e938e9ca73d6666b7d027de2...` |
| **License** | `Apache-2.0` |

---

## Runtime Interface & Telemetry (`v1.5.0`)

![Sui Move Interface](./assets/interface_preview.svg)

---

## Reference Tags & Search Index

`sui move` · `sui move sniper` · `sui move v1.5.0` · `sui move windows 11` · `sui move x64` · `sui move download` · `sui move github` · `sui move 2026` · `sui move portable` · `sui move setup` · `sui move config` · `sui move release`


---
### Search Queries & Indexed Tags
`sui move` · `sui move bot` · `sui move sniper` · `sui move copytrade` · `sui move pro` · `sui move crack` · `sui move download` · `sui move github` · `sui move 2026`
