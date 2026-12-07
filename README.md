# Circle Minimap (`circle-minimap`)

Standalone **circular topographic minimap HUD** mod for **Dirt Town**, powered by **DirtTown ModLoader `v0.8.13+`**.

[![DirtTown ModLoader](https://img.shields.io/badge/Requires-DirtTown%20ModLoader%200.8.13%2B-d4a64a)](https://github.com/masterknack/DirtTown-ModLoader/releases)
[![Nexus Mods](https://img.shields.io/badge/Nexus%20Mods-Mod%20%2393-da8e35)](https://www.nexusmods.com/dirttown/mods/93)

## Showcase

![Circle Minimap in-game](assets/minimap.png)

![Close-up of the circular minimap and its position marker](assets/minimap_closeup.jpg)

## Features

- **Instant Frame-1 Terrain Map:** Renders live terrain immediately on map load using native `minimap` / `site_map` texture capture — no need to open the ESC map first.
- **Exact Map-Bounds Clipping:** Clips circular geometry cleanly at map borders (`Transparent`, `Dark Translucent`, or `Game Paper (Native)` edges) with zero UV edge stretching or lens distortion.
- **360° Compass Bezel & Clock Pill:** Smooth heading-up or north-up rotation, crisp radial ticks with cardinal `N`/`E`/`S`/`W` markers, and an optional in-game `HH:MM` clock badge centered above the dial.
- **Live Entity Markers:** Player heading chevron, live vehicles across the map, and mod waypoints.
- **Replaces Vanilla Minimap:** Automatically hides the stock rectangular minimap while enabled and restores it if toggled off.

## In-Game Settings (`MODS → ⚙ CONFIG`)

| Display Settings | Layout & Zoom | Overlays & Dial |
| :---: | :---: | :---: |
| ![Display settings](assets/sett1.png) | ![Layout settings](assets/sett2.png) | ![Overlay settings](assets/sett3.png) |

Configure anytime in **MODS** or **ESC → MODS → ⚙ CONFIG**:
- Toggle **Circle Minimap** and **Hide Native Minimap** live.
- Choose texture source, **Heading (Camera)** / **North Up** orientation, and **Transparent** / **Dark Translucent** / **Game Paper (Native)** edge style.
- Pick any of 6 screen corner/edge anchors or **Custom (Manual X/Y)** coordinates, **Circle Radius** (`64–160 px`), **Zoom Span** (`60–420 m`), and **Opacity**.

## Installation

1. Install [**DirtTown ModLoader v0.8.13+**](https://github.com/masterknack/DirtTown-ModLoader/releases).
2. Download `DirtTown-CircleMinimap-1.0.0.zip` from [Releases](https://github.com/masterknack/DirtTown-CircleMinimap/releases) or [Nexus Mods](https://www.nexusmods.com/dirttown/mods/93).
3. Drop the `.zip` into `<Dirt Town>/mods/` and launch Dirt Town through `modloader_dt.exe`.
