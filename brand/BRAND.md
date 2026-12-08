# WheelShed Brand Kit

**Mark:** Squared Wheel (方圆轮)  
**Tagline:** Reinventing wheels for fun.

## 1. Geometry (Compass & Straightedge — `1 : 2 : 4`)

Half compass wheel (`规`), half straightedge square frame (`矩`), rotating on a single precision pivot. Built on a `256 × 256` integer canvas with modular unit **`u = 24`**:

| Element | Formula | Value (`256` canvas) |
| --- | --- | --- |
| Pivot hub radius | `1u` | `24` (centered at `(128, 128)`) |
| Center seam gap | `1u` | `24` (`x = 116..140`) |
| Inner rim radius | `2u` | `48` |
| Rim / frame thickness | `2u` | `48` |
| Outer rim radius | `4u` | `96` |
| Compass center (`C_L`) | — | `(116, 128)` |
| Straightedge frame | — | `x = 140..236`, `y = 32..224` |

## 2. Theme Color System

One high-saturation signature color paired with crisp monochrome neutrals, intended as the unifying accent across all WheelShed projects.

| Role | Name | HEX | RGB | HSL | CMYK (approx.) |
| --- | --- | --- | --- | --- | --- |
| **Theme Accent** | Blueprint Cobalt | `#2E5BFF` | `46, 91, 255` | `227°, 100%, 59%` | `82, 64, 0, 0` |
| **Light Ink** | Drafting Ink | `#111111` | `17, 17, 17` | `0°, 0%, 7%` | `0, 0, 0, 93` |
| **Light Paper** | Warm Vellum | `#F6F5F2` | `246, 245, 242` | `45°, 18%, 96%` | `0, 0, 2, 4` |
| **Dark Ink** | Chalk White | `#F5F5F3` | `245, 245, 243` | `60°, 9%, 96%` | `0, 0, 1, 4` |
| **Dark Ground** | Obsidian | `#0C0C0C` | `12, 12, 12` | `0°, 0%, 5%` | `0, 0, 0, 95` |

- Contrast of `#2E5BFF`: `4.75:1` on `#F6F5F2` (passes WCAG AA body text `≥ 4.5:1`), `3.78:1` on `#0C0C0C` (passes WCAG AA UI/graphic `≥ 3:1`).

## 3. Files in `brand/`

- `wheelshed-symbol-color.svg` — Primary two-color master for light backgrounds (`#111111` + `#2E5BFF`)
- `wheelshed-symbol-dark.svg` — Primary two-color master for dark backgrounds (`#F5F5F3` + `#2E5BFF`)
- `wheelshed-symbol-black.svg` / `-512.png` — One-color black master
- `wheelshed-symbol-white.svg` / `-512.png` — One-color white (reversed) master
- `wheelshed-symbol-mono-2e5bff.svg` / `-512.png` — One-color theme accent master
- `wheelshed-avatar-dark.svg` / `.png` (`512×512`) — GitHub organization avatar (dark tile)
- `wheelshed-avatar-light.svg` / `.png` (`512×512`) — GitHub organization avatar (light tile)

## 4. Usage Notes

- **Clear space**: Keep at least `1u` (one pivot radius, ~9.4% of symbol width) clear around all four sides.
- **Minimum size**: Tested down to `16 × 16 px` favicon (solid dark `#141414` tile for universal contrast across light & dark browser tabs).
- **Misuse**: Do not add drop shadows, gradients, outlines, or flip the left-compass / right-straightedge orientation.
