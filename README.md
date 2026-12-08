# tele

> Minimalist tactile hardware forms, physical interfaces, and subtleties.

Part of the **Intelligent Interfaces Group (IIG)** platforms.

**Live Deployment**: [https://tele-iig.web.app](https://tele-iig.web.app)

![tele remote over a vibrational swarm](docs/view-vibration.png)

---

## Views

One controller state, drawn as a vibrational swarm, as ink-wash water, or a blend of both. The remote can address an open-water, tank, tub, wetsuit or dry (vibration only) interface. It opens in dark mode with the baby-blue shell active.

Choosing an interface switches from the vibration backdrop to its sketch; other backdrops remain selected. Use `w` to return to vibration. A non-open `?vessel=` link also shows the sketch unless `?bg=` is specified.

The experimental **reef** backdrop sends waves through a visible reef photograph and its drifting, softly undulating image-colored cells. Image luminance gradients guide the marks, inspired by museum-brain's image-guided flow. The fader changes wave and drift strength, step changes their pattern, the pad creates a brief pulse, and the center control holds motion. Reduced-motion preferences hold the image still. Reef is a full-frame image treatment; the interface outlines remain in the water and blend views.

An independently implemented WebGL 2 particle layer takes inspiration from [OpenProcessing sketch 1600774](https://openprocessing.org/sketch/1600774): particles move around the pointer and change color with their movement. The pointer doesn't block the controller. If WebGL 2 is unavailable, the reef remains visible and the app reports the particle error.

Reef image: “[Sea fans coral reef Pagan 2022](https://commons.wikimedia.org/wiki/File:Sea_fans_coral_reef_Pagan_2022.png),” NOAA Fisheries / Andrew Gray, public domain.

| Water, tank | Dark, blend, tub | 3D cascade |
| --- | --- | --- |
| ![water](docs/view-water.png) | ![dark](docs/view-dark.png) | ![cascade](docs/view-cascade.png) |

Poster context (MIT Health Sciences & Semiconductors Symposium): [docs/poster.png](docs/poster.png).

### Shortcuts and URL parameters

| Key | Action | URL param |
| --- | --- | --- |
| `w` | cycle backdrop: vibration, blend, water, reef | `?bg=vibration\|blend\|water\|reef` |
| `v` | cycle interface: open, tank, tub, suit, dry | `?vessel=open\|tank\|tub\|suit\|dry` |
| `k` | toggle dark (default) and light | `?dark=false` |
| `e` | expand or collapse the dock | |
| `←` `→` | switch strip color (all views) | `?view=solo\|array\|carousel\|cascade\|monolith` |
| `c` / `z` | minimize controller / dock | `?zen=true`, `?droplet=true` |

### Droplets

Minimized, the controller and dock become droplets with their own physics.

- **Drag / fling:** gravity, bounces and squash. Hard drops dive into the backdrop and re-emerge.
- **Pin:** hold still for half a second to catch a droplet in place (dashed ring); hold again to release. Shift-release after a drag pins it where you let go.
- **Wander:** resting droplets walk, skate or swim along the surface, sometimes toward each other.
- **Contact:** droplets bump, push each other aside and stretch a gently flowing liquid bridge when close.

### Docs images

`docs/` is flat on purpose. To update a design, overwrite the file with the same name; no README edits are needed.

- `view-*.png`: app screenshots at 1400x900 (use the URL params above)
- `poster.png`: current poster frame

---

## Concept

`tele` explores software interfaces that emulate physical hardware with extreme subtlety. Rather than relying on textual labels, icons, or visual clutter, it focuses strictly on **pure forms, material surfaces, lighting physics, and tactile mechanics**:

- **Molded Capsule Chassis**: Pill-shaped horizontal bar with continuous curvature, ambient perimeter occlusion, and subtle directional specular rim highlights.
- **Micro-Relief Elements**:
  - **Left Pill**: Flush-to-subtly-embossed capsule with delicate rim shadows.
  - **Center Pill**: Distinct raised physical lozenge with diffuse directional drop shadow.
  - **Right Trio**:
    1. *Recessed Pill*: Debossed micro-groove cutout.
    2. *Squircle Pad*: Flush rounded-rectangular tactile surface.
    3. *Accent Keycap*: Tinted physical cap with mechanical travel.
- **Three Material Finishes**:
  - **Sage**: Muted eucalyptus matte rubber/silicone (`#b8ccc6`).
  - **Slate Blue**: Soft misted air-force blue (`#c4d7dc`).
  - **Porcelain White**: Warm alabaster matte resin (`#f8f5f5`).

---

## Reference Assets

Original design specifications and isolated control crops are archived in `assets/reference/`:
- `reference_spec.png` — Full reference specification showing the triad of three bars.
- `bar1_crop.png`, `bar2_crop.png`, `bar3_crop.png` — Individual material bar crops.
- `left_pill.png`, `center_pill.png`, `right_small.png`, `right_rect.png`, `right_pill.png` — Isolated control geometry crops.

---

## Development

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Production build
npm run build

# Deploy to Firebase Hosting
firebase deploy --only hosting
```

---

## Stack

- **Svelte 5** (Runes reactivity, `$state`, `$derived`)
- **TypeScript**
- **Vite**
- **Vanilla CSS** (hardware lighting gradients, ambient occlusion, tactile spring transitions)
