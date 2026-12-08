# WheelShed Brand Kit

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
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64" role="img" aria-label="WheelShed">
  <path fill="currentColor" fill-rule="evenodd" d="M32 8A48 48 0 0 1 56 49.5A48 48 0 0 1 8 49.5A48 48 0 0 1 32 8ZM24 28H40V44H24Z"/>
</svg>
```

## 2. Theme Color System

Pure monochrome mark (`currentColor`) paired with one unifying signature accent across all WheelShed projects.

| Role | Name | HEX | RGB | HSL | CMYK (approx.) |
| --- | --- | --- | --- | --- | --- |
| **Theme Accent** | Swiss Vermilion | `#D9381E` | `217, 56, 30` | `8°, 76%, 48%` | `0, 74, 86, 15` |
| **Light Ink** | Drafting Ink | `#111111` | `17, 17, 17` | `0°, 0%, 7%` | `0, 0, 0, 93` |
| **Light Paper** | Warm Vellum | `#F6F5F2` | `246, 245, 242` | `45°, 18%, 96%` | `0, 0, 2, 4` |
| **Dark Ink** | Chalk White | `#F5F5F3` | `245, 245, 243` | `60°, 9%, 96%` | `0, 0, 1, 4` |
| **Dark Ground** | Obsidian | `#0C0C0C` | `12, 12, 12` | `0°, 0%, 5%` | `0, 0, 0, 95` |

- Contrast of `#D9381E`: `4.25:1` on `#F6F5F2`, `4.22:1` on `#0C0C0C`.

## 3. Files in `brand/`

- `wheelshed-mark.svg` — Universal `currentColor` single-path master (`64 × 64`, 237 B)
- `wheelshed-mark-black.svg` / `.png` (`512×512`) — One-color black master
- `wheelshed-mark-white.svg` / `.png` (`512×512`) — One-color white (reversed) master
- `wheelshed-mark-vermilion.svg` / `.png` (`512×512`) — One-color Swiss Vermilion master
- `wheelshed-avatar-dark.svg` / `.png` (`1024×1024`) — High-DPI GitHub org avatar (obsidian ground + chalk mark)
- `wheelshed-avatar-light.svg` / `.png` (`1024×1024`) — High-DPI GitHub org avatar (warm vellum ground + ink mark)
- `wheelshed-avatar-vermilion.svg` / `.png` (`1024×1024`) — High-DPI GitHub org avatar (Swiss Vermilion `#D9381E` ground + chalk mark)
