# Wheel Shed Brand Kit

**Mark:** Reuleaux Square-Bore Wheel (`1A` · 实心勒洛方孔轮)  
**Tagline:** Reinventing wheels for fun.

## 1. Geometry (Compass & Straightedge — `3 : 1`)

A **Reuleaux triangle** — the classic three-compass-arc curve of constant width that rolls smoothly like a wheel without being circular — with a straightedge square mechanical shaft bore centered at its centroid. Built as **one single `<path>`** (`237` bytes) on a clean `64 × 64` integer/half-integer grid:

| Element | Coordinates / Formula (`64 × 64` grid) |
| --- | --- |
| Equilateral triangle vertices (`A, B, C`) | `(32, 8)`, `(56, 49.5)`, `(8, 49.5)` |
| Compass arc radius (constant width) | `R = 48` (margins `8` on all four sides) |
| Centroid (`G`) | `(32, 36)` |
| Square mechanical bore | `16 × 16` (`x = 24..40`, `y = 28..44`) — exact `1/3` of width |

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64" role="img" aria-label="Wheel Shed">
  <path fill="currentColor" fill-rule="evenodd" d="M32 8A48 48 0 0 1 56 49.5A48 48 0 0 1 8 49.5A48 48 0 0 1 32 8ZM24 28H40V44H24Z"/>
</svg>
```

## 2. Theme Color System

Pure monochrome mark (`currentColor`) paired with one unifying signature accent across all Wheel Shed projects.

| Role | Name | HEX | RGB | HSL | CMYK (approx.) |
| --- | --- | --- | --- | --- | --- |
| **Accent (Light)** | International Signal Orange | `#FF4D00` | `255, 77, 0` | `18°, 100%, 50%` | `0, 70, 100, 0` |
| **Accent (Dark)** | Signal Orange Bright | `#FF5A14` | `255, 90, 20` | `18°, 100%, 54%` | `0, 65, 92, 0` |
| **Light Ink** | Deep Graphite | `#22211F` | `34, 33, 31` | `40°, 5%, 13%` | `0, 3, 9, 87` |
| **Light Paper** | Warm Vellum | `#F2F0E9` | `242, 240, 233` | `47°, 27%, 93%` | `0, 1, 4, 5` |
| **Dark Ink** | Matte Chalk | `#E2E0D8` | `226, 224, 216` | `48°, 15%, 87%` | `0, 1, 4, 11` |
| **Dark Ground** | Anodized Charcoal | `#141413` | `20, 20, 19` | `60°, 3%, 8%` | `0, 0, 5, 92` |

- Industrial hardware accent inspired by Braun / precision drafting instruments.

## 3. Files in `brand/`

- `wheelshed-mark.svg` — Universal `currentColor` single-path master (`64 × 64`, 237 B)
- `wheelshed-mark-black.svg` / `.png` (`512×512`) — One-color black master
- `wheelshed-mark-white.svg` / `.png` (`512×512`) — One-color white (reversed) master
- `wheelshed-mark-vermilion.svg` / `.png` (`512×512`) — One-color Swiss Vermilion master
- `wheelshed-avatar-dark.svg` / `.png` (`1024×1024`) — High-DPI GitHub org avatar (obsidian ground + chalk mark)
- `wheelshed-avatar-light.svg` / `.png` (`1024×1024`) — High-DPI GitHub org avatar (warm vellum ground + ink mark)
- `wheelshed-avatar-vermilion.svg` / `.png` (`1024×1024`) — High-DPI GitHub org avatar (Swiss Vermilion `#D9381E` ground + chalk mark)
