# WheelShed Brand Kit

**Tagline:** Reinventing wheels for fun.

## 1. Geometry (Compass & Straightedge — `1 : 2 : 4`)

Built on a `256 × 256` integer canvas with modular unit **`u = 24`** and exact `20` unit margins on all four sides:

| Element | Formula | Value (`256` canvas) |
| --- | --- | --- |
| Axle hub radius | `1u` | `24` |
| Annular air gap | `1u` | `24` |
| Inner rim radius | `2u` | `48` |
| Rim thickness | `2u` | `48` |
| Outer rim radius | `4u` | `96` |
| Primary center (`C₁`) | — | `(116, 140)` |
| Exploded center (`C₂`) | `C₁ + (+1u, -1u)` | `(140, 116)` |

## 2. Theme Color System

One high-saturation signature color paired with crisp monochrome neutrals, intended as the unifying accent across all WheelShed projects.

| Role | Name | HEX | RGB | HSL | CMYK (approx.) |
| --- | --- | --- | --- | --- | --- |
| **Theme Accent** | Signal Vermilion | `#FF3B00` | `255, 59, 0` | `14°, 100%, 50%` | `0, 77, 100, 0` |
| **Light Ink** | Drafting Ink | `#111111` | `17, 17, 17` | `0°, 0%, 7%` | `0, 0, 0, 93` |
| **Light Paper** | Warm Vellum | `#F6F5F2` | `246, 245, 242` | `45°, 18%, 96%` | `0, 0, 2, 4` |
| **Dark Ink** | Chalk White | `#F5F5F3` | `245, 245, 243` | `60°, 9%, 96%` | `0, 0, 1, 4` |
| **Dark Ground** | Obsidian | `#0C0C0C` | `12, 12, 12` | `0°, 0%, 5%` | `0, 0, 0, 95` |

- Contrast of `#FF3B00`: `3.57:1` on `#FFFFFF` (passes WCAG AA UI/graphic `≥ 3:1`), `5.44:1` on `#0D0D0D` (passes WCAG AA body text `≥ 4.5:1`).

## 3. Files in `brand/`

- `wheelshed-symbol-color.svg` — Primary two-color master for light backgrounds (`#111111` + `#FF3B00`)
- `wheelshed-symbol-dark.svg` — Primary two-color master for dark backgrounds (`#F5F5F3` + `#FF3B00`)
- `wheelshed-symbol-black.svg` / `-512.png` — One-color black master
- `wheelshed-symbol-white.svg` / `-512.png` — One-color white (reversed) master
- `wheelshed-symbol-mono-ff3b00.svg` / `-512.png` — One-color theme accent master
- `wheelshed-avatar-dark.svg` / `.png` (`512×512`) — GitHub organization avatar (dark tile)
- `wheelshed-avatar-light.svg` / `.png` (`512×512`) — GitHub organization avatar (light tile)

## 4. Usage Notes

- **Clear space**: Keep at least `1u` (one hub radius, ~9.4% of symbol width) clear around all four sides.
- **Minimum size**: Tested down to `16 × 16 px` favicon.
- **Misuse**: Do not add drop shadows, gradients, outlines, or rotate the `45°` displacement axis.
