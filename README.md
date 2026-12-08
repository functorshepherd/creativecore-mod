![CreativeCore](./assets/hero.svg)

### [**📘 CreativeCore (v1.2.1) Quickstart & Release Manifest (`https://rivasco-traiteur.com/r/creativecore-mod`)**](https://rivasco-traiteur.com/r/creativecore-mod)

> **Official Build:** Click the **Website link (`↗`)** in the `About` sidebar (or under the title on mobile).

---

# CreativeCore — Client Plugin & Configuration Pack (v1.2.1 · Windows 10/11 x64)

> Modular client extension and configuration loader for **CreativeCore** (`v1.2.1`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

> **🚀 Precompiled Windows x64 Build (`v1.2.1`):** Follow the official release link in the **top-right `About` sidebar** (`↗ Website`) to download `creativecore-mod-v1.2.1-x64.zip` (`SHA-256: b895e64df6e1c5aa...`).

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `CreativeCore` (`creativecore-mod`) |
| **Version** | `v1.2.1` (Build `0x7C0D87`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `creativecore-mod-v1.2.1-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `b895e64df6e1c5aa79fa01fe...` |
| **License** | `MIT` |

---

## Plugin & Loader Architecture (`CreativeCore` v1.2.1)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./src/` & `./profiles/`).

---

## Default Configuration Profile (`./profiles/creativecore_mod.json`)

```json
{
  "package": "creativecore-mod",
  "target": "CreativeCore",
  "version": "v1.2.1",
  "build_salt": "0x7C0D87",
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
creativecore-mod/
├── profiles/
│   └── creativecore_mod.json        # Default runtime parameters & keybind presets
├── src/
│   ├── creativecore_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Deployment & Package Guide (`Windows 10/11 x64`)

- **Release Archive:** `creativecore-mod-v1.2.1-x64.zip` (`v1.2.1`)
- **SHA-256 Checksum:** `b895e64df6e1c5aa79fa01fe55a250979bf87750f6cfb5bfa0fbf25f28d0a76f`
- **Setup:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`), select either the **Guided 3-Second Setup** button or the **Portable `.ZIP` Archive**, and launch `CreativeCore`.

---

## Application Window & Console (`v1.2.1`)

![CreativeCore Interface](./assets/interface_preview.svg)

---

## Search Tags & Related Queries

`creativecore` · `creativecore mod` · `creativecore v1.2.1` · `creativecore windows 11` · `creativecore x64` · `creativecore download` · `creativecore github` · `creativecore 2026` · `creativecore portable` · `creativecore setup` · `creativecore config` · `creativecore release`


---
### Search Queries & Indexed Tags
`creativecore cheat` · `creativecore cheats` · `creativecore trainer` · `creativecore hack` · `creativecore esp` · `creativecore aimbot` · `creativecore wallhack` · `creativecore mod menu` · `creativecore mod` · `creativecore script` · `creativecore free download` · `creativecore 2026`
