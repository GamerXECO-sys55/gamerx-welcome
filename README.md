# gamerx-welcome

First-boot welcome app and lightweight tweaker for GamerX OS.

A GTK4 app that runs on first login (and can be re-opened later) for:

1. **Welcome wizard** — palette, density, animation, optional packs, mirror selection, Aria setup tile.
2. **Lightweight tweaker** — switch palette / density / animation / launcher style / bar style / notification style / GRUB theme / SDDM theme / Plymouth theme / icon pack.

## Architecture

This app **never writes configs directly**. It calls the `gamerx-theme` CLI for
every change. That keeps the OS in a consistent state regardless of whether
changes come from the welcome app, GamerX Settings (v1.2), or the user typing
the CLI directly.

## Layout (planned)

```
src/
├── main.rs                  # GTK4 entry point (or main.py if Python+PyGObject)
├── pages/
│   ├── welcome.rs
│   ├── palette.rs
│   ├── density.rs
│   ├── animation.rs
│   ├── packs.rs
│   ├── mirrors.rs
│   └── aria.rs
└── api/
    └── gamerx_theme.rs      # thin wrapper around the CLI

resources/
├── ui/                      # .ui XML files
└── icons/

data/
├── packs.json               # the App Bundles definition
└── palettes.json            # links to palettes shipped in gamerx-branding
```

## Stack decision (pending)

GTK4 + Rust (gtk4-rs) is the leaner choice and matches the GamerX Settings
v1.2 plans. GTK4 + Python (PyGObject) is faster to prototype. Decision will
be locked when we start P8.

## Status

🚧 **Phase 8 — not started.**

## See also

- [Meta repo](https://github.com/GamerXECO-sys55/gamerx-os) — spec, roadmap, decisions
- [gamerx-shell](https://github.com/GamerXECO-sys55/gamerx-shell) — defines the CLI we call

## License

GPL-3.0
