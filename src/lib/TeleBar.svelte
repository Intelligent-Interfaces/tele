<script lang="ts">
  type ThemeVariant = 'sage' | 'slate' | 'porcelain';

  interface Props {
    theme?: ThemeVariant;
    interactive?: boolean;
    scale?: number;
  }

  let { theme = 'sage', interactive = true, scale = 1 }: Props = $props();

  // Control interactive states
  let leftPressed = $state(false);
  let leftActive = $state(false);

  let centerPressed = $state(false);
  let centerActive = $state(false);

  let smallPressed = $state(false);
  let smallActive = $state(false);

  let rectPressed = $state(false);
  let rectActive = $state(false);

  let rightPressed = $state(false);
  let rightActive = $state(false);
</script>

<div
  class="tele-bar theme-{theme}"
  style:--bar-scale={scale}
  role="group"
  aria-label="Tele hardware bar"
>
  <!-- Ambient chassis highlight line -->
  <div class="chassis-specular-edge"></div>

  <!-- Left Pill (Embossed / Flush Capsule) -->
  <button
    type="button"
    class="hardware-control ctrl-pill-left"
    class:pressed={leftPressed}
    class:active={leftActive}
    onmousedown={() => { leftPressed = true; }}
    onmouseup={() => { leftPressed = false; leftActive = !leftActive; }}
    onmouseleave={() => { leftPressed = false; }}
    ontouchstart={() => { leftPressed = true; }}
    ontouchend={() => { leftPressed = false; leftActive = !leftActive; }}
    aria-label="Primary capsule control"
  >
    <span class="cap-surface"></span>
  </button>

  <!-- Center Pill (Distinct Raised Physical Lozenge) -->
  <button
    type="button"
    class="hardware-control ctrl-pill-center"
    class:pressed={centerPressed}
    class:active={centerActive}
    onmousedown={() => { centerPressed = true; }}
    onmouseup={() => { centerPressed = false; centerActive = !centerActive; }}
    onmouseleave={() => { centerPressed = false; }}
    ontouchstart={() => { centerPressed = true; }}
    ontouchend={() => { centerPressed = false; centerActive = !centerActive; }}
    aria-label="Center lozenge switch"
  >
    <span class="cap-surface"></span>
  </button>

  <!-- Right Cluster -->
  <div class="right-cluster">
    <!-- Right Control 1: Recessed / Debossed Small Pill -->
    <button
      type="button"
      class="hardware-control ctrl-small-pill"
      class:pressed={smallPressed}
      class:active={smallActive}
      onmousedown={() => { smallPressed = true; }}
      onmouseup={() => { smallPressed = false; smallActive = !smallActive; }}
      onmouseleave={() => { smallPressed = false; }}
      ontouchstart={() => { smallPressed = true; }}
      ontouchend={() => { smallPressed = false; smallActive = !smallActive; }}
      aria-label="Recessed status pill"
    >
      <span class="cap-surface"></span>
    </button>

    <!-- Right Control 2: Squircle / Rounded Rect Pad -->
    <button
      type="button"
      class="hardware-control ctrl-squircle"
      class:pressed={rectPressed}
      class:active={rectActive}
      onmousedown={() => { rectPressed = true; }}
      onmouseup={() => { rectPressed = false; rectActive = !rectActive; }}
      onmouseleave={() => { rectPressed = false; }}
      ontouchstart={() => { rectPressed = true; }}
      ontouchend={() => { rectPressed = false; rectActive = !rectActive; }}
      aria-label="Tactile squircle pad"
    >
      <span class="cap-surface"></span>
    </button>

    <!-- Right Control 3: Accent Raised Pill Keycap -->
    <button
      type="button"
      class="hardware-control ctrl-pill-right"
      class:pressed={rightPressed}
      class:active={rightActive}
      onmousedown={() => { rightPressed = true; }}
      onmouseup={() => { rightPressed = false; rightActive = !rightActive; }}
      onmouseleave={() => { rightPressed = false; }}
      ontouchstart={() => { rightPressed = true; }}
      ontouchend={() => { rightPressed = false; rightActive = !rightActive; }}
      aria-label="Accent keycap pill"
    >
      <span class="cap-surface"></span>
    </button>
  </div>
</div>

<style>
  /* 
   * Tele Physical Bar Specification:
   * Width: 598px, Height: 56px (Aspect Ratio: ~10.68)
   * Border radius: 28px (half-height pill)
   */
  .tele-bar {
    position: relative;
    width: calc(598px * var(--bar-scale, 1));
    height: calc(56px * var(--bar-scale, 1));
    border-radius: calc(28px * var(--bar-scale, 1));
    display: flex;
    align-items: center;
    justify-content: flex-start;
    padding: 0 calc(12px * var(--bar-scale, 1));
    box-sizing: border-box;
    user-select: none;
    -webkit-user-select: none;
    transition: transform 0.25s cubic-bezier(0.16, 1, 0.3, 1),
                box-shadow 0.25s cubic-bezier(0.16, 1, 0.3, 1);
  }

  .chassis-specular-edge {
    position: absolute;
    inset: 0;
    border-radius: inherit;
    pointer-events: none;
    border: 1px solid var(--chassis-border);
    box-shadow: inset 0 1px 1px var(--chassis-highlight),
                inset 0 -1px 1px var(--chassis-shadow-edge);
  }

  /* Base button reset for tactile physical controls */
  .hardware-control {
    all: unset;
    position: relative;
    display: block;
    cursor: pointer;
    box-sizing: border-box;
    -webkit-tap-highlight-color: transparent;
    transition: transform 0.12s cubic-bezier(0.2, 0.9, 0.3, 1),
                box-shadow 0.12s cubic-bezier(0.2, 0.9, 0.3, 1),
                background 0.15s ease,
                filter 0.12s ease;
  }

  .hardware-control .cap-surface {
    display: block;
    width: 100%;
    height: 100%;
    border-radius: inherit;
    pointer-events: none;
  }

  /* Control 1: Left Pill (w=71px, h=34px, rounded-full) */
  .ctrl-pill-left {
    position: absolute;
    left: calc(12px * var(--bar-scale, 1));
    top: 50%;
    transform: translateY(-50%);
    width: calc(71px * var(--bar-scale, 1));
    height: calc(34px * var(--bar-scale, 1));
    border-radius: calc(17px * var(--bar-scale, 1));
    background: var(--pill-left-bg);
    box-shadow: var(--pill-left-shadow);
  }

  .ctrl-pill-left:hover {
    filter: brightness(1.015);
  }

  .ctrl-pill-left.pressed {
    transform: translateY(calc(-50% + 1px));
    box-shadow: var(--pill-pressed-shadow);
    filter: brightness(0.985);
  }

  .ctrl-pill-left.active {
    box-shadow: var(--pill-active-shadow);
  }

  /* Control 2: Center Pill (w=70px, h=34px, rounded-full, distinct drop shadow) */
  .ctrl-pill-center {
    position: absolute;
    left: calc(205px * var(--bar-scale, 1));
    top: 50%;
    transform: translateY(-50%);
    width: calc(70px * var(--bar-scale, 1));
    height: calc(34px * var(--bar-scale, 1));
    border-radius: calc(17px * var(--bar-scale, 1));
    background: var(--pill-center-bg);
    box-shadow: var(--pill-center-shadow);
  }

  .ctrl-pill-center:hover {
    filter: brightness(1.018);
  }

  .ctrl-pill-center.pressed {
    transform: translateY(calc(-50% + 1.2px));
    box-shadow: var(--pill-pressed-shadow);
    filter: brightness(0.98);
  }

  .ctrl-pill-center.active {
    box-shadow: var(--pill-center-active-shadow);
  }

  /* Right Cluster Container */
  .right-cluster {
    position: absolute;
    left: calc(386px * var(--bar-scale, 1));
    top: 50%;
    transform: translateY(-50%);
    display: flex;
    align-items: center;
    gap: calc(11px * var(--bar-scale, 1));
  }

  /* Right 1: Small Pill (w=49px, h=24px, recessed groove / debossed) */
  .ctrl-small-pill {
    width: calc(49px * var(--bar-scale, 1));
    height: calc(24px * var(--bar-scale, 1));
    border-radius: calc(12px * var(--bar-scale, 1));
    background: var(--small-pill-bg);
    box-shadow: var(--small-pill-shadow);
  }

  .ctrl-small-pill:hover {
    filter: brightness(0.985);
  }

  .ctrl-small-pill.pressed {
    transform: translateY(0.8px);
    box-shadow: var(--small-pill-pressed-shadow);
  }

  .ctrl-small-pill.active {
    background: var(--small-pill-active-bg);
  }

  /* Right 2: Squircle / Rounded Rect (w=57px, h=34px, r=8px) */
  .ctrl-squircle {
    width: calc(57px * var(--bar-scale, 1));
    height: calc(34px * var(--bar-scale, 1));
    border-radius: calc(8.5px * var(--bar-scale, 1));
    background: var(--squircle-bg);
    box-shadow: var(--squircle-shadow);
  }

  .ctrl-squircle:hover {
    filter: brightness(1.015);
  }

  .ctrl-squircle.pressed {
    transform: translateY(1px);
    box-shadow: var(--squircle-pressed-shadow);
  }

  .ctrl-squircle.active {
    box-shadow: var(--squircle-active-shadow);
  }

  /* Right 3: Accent Pill Keycap (w=69px, h=34px, rounded-full, raised keycap) */
  .ctrl-pill-right {
    width: calc(69px * var(--bar-scale, 1));
    height: calc(34px * var(--bar-scale, 1));
    border-radius: calc(17px * var(--bar-scale, 1));
    background: var(--pill-right-bg);
    box-shadow: var(--pill-right-shadow);
  }

  .ctrl-pill-right:hover {
    filter: brightness(1.02);
  }

  .ctrl-pill-right.pressed {
    transform: translateY(1.2px);
    box-shadow: var(--pill-pressed-shadow);
    filter: brightness(0.98);
  }

  .ctrl-pill-right.active {
    box-shadow: var(--pill-right-active-shadow);
  }

  /* =========================================================================
   * THEME: SAGE (Top Bar in Reference)
   * Exact RGB samples: Chassis ~ [187, 204, 201] (#BBC8C9 / #b8ccc6)
   * ========================================================================= */
  .theme-sage {
    background: linear-gradient(
      180deg,
      #c4d5cf 0%,
      #b8ccc6 42%,
      #b0c4bd 100%
    );
    box-shadow:
      0 12px 28px -4px rgba(66, 88, 82, 0.16),
      0 4px 10px -2px rgba(66, 88, 82, 0.1),
      0 1px 2px rgba(66, 88, 82, 0.08);

    --chassis-border: rgba(155, 177, 171, 0.75);
    --chassis-highlight: rgba(255, 255, 255, 0.55);
    --chassis-shadow-edge: rgba(125, 146, 140, 0.35);

    /* Left pill */
    --pill-left-bg: linear-gradient(180deg, #b8ccc6 0%, #b3c7c1 100%);
    --pill-left-shadow:
      inset 0 1px 1px rgba(255, 255, 255, 0.4),
      inset 0 -1px 1px rgba(135, 155, 150, 0.3),
      0 1.5px 3px rgba(120, 140, 135, 0.25);

    /* Center pill - raised */
    --pill-center-bg: linear-gradient(180deg, #bacdc7 0%, #b2c6c0 100%);
    --pill-center-shadow:
      inset 0 1px 1.5px rgba(255, 255, 255, 0.5),
      inset 0 -1px 1px rgba(130, 152, 146, 0.3),
      0 3px 6px -1px rgba(85, 108, 102, 0.28),
      0 1.5px 3px -0.5px rgba(85, 108, 102, 0.2);

    --pill-center-active-shadow:
      inset 0 1.5px 2px rgba(95, 118, 112, 0.28),
      inset 0 -0.5px 1px rgba(255, 255, 255, 0.4),
      0 1px 2px rgba(85, 108, 102, 0.15);

    /* Right 1: Small pill (recessed groove) */
    --small-pill-bg: linear-gradient(180deg, #aebdbe 0%, #b5c7c2 100%);
    --small-pill-shadow:
      inset 0 1.5px 2.5px rgba(105, 126, 121, 0.32),
      inset 0 -1px 1px rgba(255, 255, 255, 0.35),
      0 0.5px 1px rgba(255, 255, 255, 0.4);
    --small-pill-pressed-shadow:
      inset 0 2px 3px rgba(95, 115, 110, 0.45);
    --small-pill-active-bg: #abbdb8;

    /* Right 2: Squircle */
    --squircle-bg: linear-gradient(180deg, #b9ccc7 0%, #b2c5bf 100%);
    --squircle-shadow:
      inset 0 1px 1px rgba(255, 255, 255, 0.45),
      inset 0 -1px 1px rgba(130, 152, 146, 0.3),
      0 1px 2px rgba(115, 137, 131, 0.2);
    --squircle-pressed-shadow:
      inset 0 1.5px 2.5px rgba(100, 122, 116, 0.3);
    --squircle-active-shadow:
      inset 0 1.5px 2px rgba(100, 122, 116, 0.25);

    /* Right 3: Accent Pill (contrast keycap) */
    --pill-right-bg: linear-gradient(180deg, #a4beb7 0%, #9cb6af 100%);
    --pill-right-shadow:
      inset 0 1px 1.5px rgba(255, 255, 255, 0.45),
      inset 0 -1px 1px rgba(110, 135, 128, 0.35),
      0 3.5px 7px -1px rgba(70, 95, 88, 0.32),
      0 1.5px 3px -0.5px rgba(70, 95, 88, 0.22);
    --pill-right-active-shadow:
      inset 0 1.5px 2px rgba(80, 105, 98, 0.35),
      0 1px 2px rgba(70, 95, 88, 0.18);

    /* Pressed universal */
    --pill-pressed-shadow:
      inset 0 1.5px 2.5px rgba(100, 122, 116, 0.35),
      0 1px 1.5px rgba(80, 102, 96, 0.15);
    --pill-active-shadow:
      inset 0 1px 2px rgba(100, 122, 116, 0.25),
      0 1px 2px rgba(100, 122, 116, 0.15);
  }

  /* =========================================================================
   * THEME: SLATE (Middle Bar in Reference)
   * Exact RGB samples: Chassis ~ [198, 216, 221] (#C6D8DD / #c4d7dc)
   * ========================================================================= */
  .theme-slate {
    background: linear-gradient(
      180deg,
      #d1e3e8 0%,
      #c4d7dc 42%,
      #bcd0d6 100%
    );
    box-shadow:
      0 12px 28px -4px rgba(62, 85, 96, 0.16),
      0 4px 10px -2px rgba(62, 85, 96, 0.1),
      0 1px 2px rgba(62, 85, 96, 0.08);

    --chassis-border: rgba(162, 185, 193, 0.75);
    --chassis-highlight: rgba(255, 255, 255, 0.6);
    --chassis-shadow-edge: rgba(132, 155, 163, 0.35);

    /* Left pill */
    --pill-left-bg: linear-gradient(180deg, #c4d7dc 0%, #bdd1d7 100%);
    --pill-left-shadow:
      inset 0 1px 1px rgba(255, 255, 255, 0.45),
      inset 0 -1px 1px rgba(138, 160, 168, 0.3),
      0 1.5px 3px rgba(125, 148, 156, 0.25);

    /* Center pill - raised */
    --pill-center-bg: linear-gradient(180deg, #c6d9df 0%, #bdd2d8 100%);
    --pill-center-shadow:
      inset 0 1px 1.5px rgba(255, 255, 255, 0.55),
      inset 0 -1px 1px rgba(135, 158, 166, 0.3),
      0 3px 6px -1px rgba(80, 105, 116, 0.28),
      0 1.5px 3px -0.5px rgba(80, 105, 116, 0.2);

    --pill-center-active-shadow:
      inset 0 1.5px 2px rgba(90, 115, 126, 0.28),
      inset 0 -0.5px 1px rgba(255, 255, 255, 0.4),
      0 1px 2px rgba(80, 105, 116, 0.15);

    /* Right 1: Small pill (recessed groove) */
    --small-pill-bg: linear-gradient(180deg, #b8ccd2 0%, #c1d4da 100%);
    --small-pill-shadow:
      inset 0 1.5px 2.5px rgba(100, 125, 135, 0.32),
      inset 0 -1px 1px rgba(255, 255, 255, 0.4),
      0 0.5px 1px rgba(255, 255, 255, 0.45);
    --small-pill-pressed-shadow:
      inset 0 2px 3px rgba(90, 115, 125, 0.45);
    --small-pill-active-bg: #b4c8ce;

    /* Right 2: Squircle */
    --squircle-bg: linear-gradient(180deg, #c5d8de 0%, #bdd1d7 100%);
    --squircle-shadow:
      inset 0 1px 1px rgba(255, 255, 255, 0.5),
      inset 0 -1px 1px rgba(135, 158, 166, 0.3),
      0 1px 2px rgba(118, 142, 150, 0.2);
    --squircle-pressed-shadow:
      inset 0 1.5px 2.5px rgba(98, 122, 130, 0.3);
    --squircle-active-shadow:
      inset 0 1.5px 2px rgba(98, 122, 130, 0.25);

    /* Right 3: Accent Pill */
    --pill-right-bg: linear-gradient(180deg, #b2cdd4 0%, #aac6ce 100%);
    --pill-right-shadow:
      inset 0 1px 1.5px rgba(255, 255, 255, 0.5),
      inset 0 -1px 1px rgba(118, 142, 150, 0.35),
      0 3.5px 7px -1px rgba(68, 92, 102, 0.32),
      0 1.5px 3px -0.5px rgba(68, 92, 102, 0.22);
    --pill-right-active-shadow:
      inset 0 1.5px 2px rgba(78, 102, 112, 0.35),
      0 1px 2px rgba(68, 92, 102, 0.18);

    /* Pressed universal */
    --pill-pressed-shadow:
      inset 0 1.5px 2.5px rgba(98, 122, 130, 0.35),
      0 1px 1.5px rgba(78, 102, 110, 0.15);
    --pill-active-shadow:
      inset 0 1px 2px rgba(98, 122, 130, 0.25),
      0 1px 2px rgba(98, 122, 130, 0.15);
  }

  /* =========================================================================
   * THEME: PORCELAIN (Bottom Bar in Reference)
   * Exact RGB samples: Chassis ~ [248, 244, 244] (#F8F4F4)
   * Pure minimal tactile warm alabaster finish
   * ========================================================================= */
  .theme-porcelain {
    background: linear-gradient(
      180deg,
      #ffffff 0%,
      #f8f5f5 42%,
      #f2eeee 100%
    );
    box-shadow:
      0 12px 28px -4px rgba(140, 130, 130, 0.14),
      0 4px 10px -2px rgba(140, 130, 130, 0.08),
      0 1px 2px rgba(140, 130, 130, 0.06);

    --chassis-border: rgba(228, 222, 222, 0.85);
    --chassis-highlight: rgba(255, 255, 255, 0.95);
    --chassis-shadow-edge: rgba(195, 185, 185, 0.35);

    /* Left pill */
    --pill-left-bg: linear-gradient(180deg, #faf7f7 0%, #f4f0f0 100%);
    --pill-left-shadow:
      inset 0 1px 1px rgba(255, 255, 255, 0.9),
      inset 0 -1px 1px rgba(200, 192, 192, 0.3),
      0 1.5px 3.5px rgba(160, 150, 150, 0.18);

    /* Center pill - raised */
    --pill-center-bg: linear-gradient(180deg, #ffffff 0%, #f4f1f1 100%);
    --pill-center-shadow:
      inset 0 1px 1.5px rgba(255, 255, 255, 0.95),
      inset 0 -1px 1px rgba(198, 188, 188, 0.3),
      0 3px 6px -1px rgba(140, 130, 130, 0.22),
      0 1.5px 3px -0.5px rgba(140, 130, 130, 0.15);

    --pill-center-active-shadow:
      inset 0 1.5px 2px rgba(150, 140, 140, 0.22),
      inset 0 -0.5px 1px rgba(255, 255, 255, 0.8),
      0 1px 2px rgba(140, 130, 130, 0.12);

    /* Right 1: Small pill (recessed groove) */
    --small-pill-bg: linear-gradient(180deg, #ede7e7 0%, #f5f0f0 100%);
    --small-pill-shadow:
      inset 0 1.5px 2.5px rgba(160, 148, 148, 0.25),
      inset 0 -1px 1px rgba(255, 255, 255, 0.8),
      0 0.5px 1px rgba(255, 255, 255, 0.7);
    --small-pill-pressed-shadow:
      inset 0 2px 3px rgba(150, 138, 138, 0.35);
    --small-pill-active-bg: #e6dfdf;

    /* Right 2: Squircle */
    --squircle-bg: linear-gradient(180deg, #faf7f7 0%, #f4f0f0 100%);
    --squircle-shadow:
      inset 0 1px 1px rgba(255, 255, 255, 0.9),
      inset 0 -1px 1px rgba(198, 188, 188, 0.3),
      0 1px 2px rgba(150, 140, 140, 0.14);
    --squircle-pressed-shadow:
      inset 0 1.5px 2.5px rgba(150, 140, 140, 0.24);
    --squircle-active-shadow:
      inset 0 1.5px 2px rgba(150, 140, 140, 0.2);

    /* Right 3: Accent Pill */
    --pill-right-bg: linear-gradient(180deg, #f8f3f3 0%, #efe9e9 100%);
    --pill-right-shadow:
      inset 0 1px 1.5px rgba(255, 255, 255, 0.9),
      inset 0 -1px 1px rgba(185, 175, 175, 0.35),
      0 3.5px 7px -1px rgba(135, 125, 125, 0.24),
      0 1.5px 3px -0.5px rgba(135, 125, 125, 0.16);
    --pill-right-active-shadow:
      inset 0 1.5px 2px rgba(145, 135, 135, 0.28),
      0 1px 2px rgba(135, 125, 125, 0.12);

    /* Pressed universal */
    --pill-pressed-shadow:
      inset 0 1.5px 2.5px rgba(150, 140, 140, 0.28),
      0 1px 1.5px rgba(130, 120, 120, 0.1);
    --pill-active-shadow:
      inset 0 1px 2px rgba(150, 140, 140, 0.2),
      0 1px 2px rgba(150, 140, 140, 0.1);
  }
</style>
