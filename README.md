# tele

> Minimalist tactile hardware forms, physical interfaces, and subtleties.

Part of the **Intelligent Interfaces Group (IIG)** platforms.

**Live Deployment**: [https://tele-iig.web.app](https://tele-iig.web.app)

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
