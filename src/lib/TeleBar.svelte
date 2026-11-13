<script lang="ts">
  export type ThemeVariant =
    | 'platinum'
    | 'ivory'
    | 'coral'
    | 'sky'
    | 'sage'
    | 'terracotta'
    | 'frost';

  export interface ControlState {
    sliderValue: number;       // 0..1 continuous fader on center lozenge
    centerActive: boolean;     // center lozenge latch
    smallStep: number;         // 0, 1, 2 detented step
    rectPressure: number;      // 0..1 momentary impulse
    rightActive: boolean;      // accent capsule latch
    leftActive: boolean;       // base capsule latch
  }

  interface Props {
    theme?: ThemeVariant;
    material?: 'soft-matte' | 'laminated';
    interactive?: boolean;
    scale?: number;
    glass?: boolean;
    opacity?: number;
    orientation?: 'horizontal' | 'vertical';
    decomposed?: boolean;
    activeComponent?: string | null;
    sliderValue?: number;
    centerActive?: boolean;
    smallStep?: number;
    rectPressure?: number;
    rightActive?: boolean;
    leftActive?: boolean;
    hasDarkAccentCap?: boolean;
    onchange?: (state: ControlState) => void;
    onselectcomponent?: (componentId: string | null) => void;
  }

  let {
    theme = 'sage',
    material = 'soft-matte',
    interactive = true,
    scale = 1,
    glass = false,
    opacity = 1,
    orientation = 'horizontal',
    decomposed = false,
    activeComponent = null,
    sliderValue = $bindable(0.35),
    centerActive = $bindable(false),
    smallStep = $bindable(1),
    rectPressure = $bindable(0),
    rightActive = $bindable(false),
    leftActive = $bindable(false),
    hasDarkAccentCap = false,
    onchange,
    onselectcomponent
  }: Props = $props();

  // Control interactive press states
  let lozengeDragging = $state(false);
  let lozengeDragStartPos = $state(0);
  let lozengeDragStartVal = $state(0);

  let leftPressed = $state(false);
  let centerPressed = $state(false);
  let smallPressed = $state(false);
  let rectPressed = $state(false);
  let rightPressed = $state(false);

  // Pressure pad decay loop
  let decayTimer: number;
  function triggerSquircleImpulse() {
    rectPressure = 1;
    rectPressed = true;
    notifyChange();
    cancelAnimationFrame(decayTimer);
    function decay() {
      rectPressure *= 0.88;
      if (rectPressure < 0.01) {
        rectPressure = 0;
        rectPressed = false;
        notifyChange();
      } else {
        decayTimer = requestAnimationFrame(decay);
      }
    }
    decayTimer = requestAnimationFrame(decay);
  }

  function notifyChange() {
    onchange?.({
      sliderValue,
      centerActive,
      smallStep,
      rectPressure,
      rightActive,
      leftActive
    });
  }

  // Lozenge Sliding Drag Handlers
  function onLozengePointerDown(e: PointerEvent) {
    if (!interactive) return;
    lozengeDragging = true;
    lozengeDragStartPos = orientation === 'horizontal' ? e.clientX : e.clientY;
    lozengeDragStartVal = sliderValue;
    (e.currentTarget as HTMLElement).setPointerCapture(e.pointerId);
    onselectcomponent?.('center-lozenge');
  }

  function onLozengePointerMove(e: PointerEvent) {
    if (!lozengeDragging) return;
    const travelRange = scale * 56;
    const delta = orientation === 'horizontal'
      ? (e.clientX - lozengeDragStartPos) / travelRange
      : (lozengeDragStartPos - e.clientY) / travelRange;
    sliderValue = Math.max(0, Math.min(1, lozengeDragStartVal + delta));
    notifyChange();
  }

  function onLozengePointerUp(e: PointerEvent) {
    if (!lozengeDragging) return;
    lozengeDragging = false;
    try {
      (e.currentTarget as HTMLElement).releasePointerCapture(e.pointerId);
    } catch {}
  }
</script>

<div
  class="tele-bar-housing orient-{orientation}"
  style:--bar-scale={scale}
>
  <div
    class="tele-bar theme-{theme} orient-{orientation}"
    class:material-soft-matte={material === 'soft-matte'}
    class:material-laminated={material === 'laminated'}
    class:glass-mode={glass && material === 'laminated'}
    class:decomposed={decomposed}
    class:dark-accent={hasDarkAccentCap}
    style:--layer-opacity={opacity}
    style:--fader-travel="calc({sliderValue} * 50px * var(--bar-scale, 1))"
    role="group"
    aria-label="Hardware"
  >
  <!-- Ambient chassis base & specular edge -->
  <div class="chassis-bed">
    <div class="chassis-specular-edge"></div>
    {#if glass && material === 'laminated'}
      <div class="glass-reflection-streak" aria-hidden="true"></div>
    {/if}

    <!-- In Decomposed Mode: Molded Socket Recesses matching exact button coordinates -->
    {#if decomposed}
      <div class="molded-socket socket-capsule-a" aria-hidden="true"></div>
      <div class="molded-socket socket-lozenge" aria-hidden="true"></div>
      <div class="molded-socket socket-small-pill" aria-hidden="true"></div>
      <div class="molded-socket socket-squircle" aria-hidden="true"></div>
      <div class="molded-socket socket-capsule-b" aria-hidden="true"></div>
    {/if}
  </div>

  <!-- =========================================================================
       1. CAPSULE A (Horizontal: Far-Left at 12px | Vertical: Bottom at 514px)
       ========================================================================= -->
  <div
    class="component-node node-capsule-a"
    class:highlighted={activeComponent === 'capsule-a'}
  >
    {#if decomposed}
      <div class="projection-line" aria-hidden="true"></div>
    {/if}
    <button
      type="button"
      class="hardware-control ctrl-capsule-a"
      class:pressed={leftPressed}
      class:active={leftActive}
      onmousedown={() => { if (interactive) leftPressed = true; }}
      onmouseup={() => {
        if (interactive) {
          leftPressed = false;
          leftActive = !leftActive;
          notifyChange();
          onselectcomponent?.('capsule-a');
        }
      }}
      onmouseleave={() => { if (interactive) leftPressed = false; }}
      ontouchstart={() => { if (interactive) leftPressed = true; }}
      ontouchend={() => {
        if (interactive) {
          leftPressed = false;
          leftActive = !leftActive;
          notifyChange();
          onselectcomponent?.('capsule-a');
        }
      }}
      title="Capsule A"
      aria-label="Capsule A"
    >
      <span class="cap-surface"></span>
    </button>
  </div>

  <!-- =========================================================================
       2. CENTER LOZENGE (Horizontal: Center-Left at 205px | Vertical: Mid-Lower at 370px)
       Distinct Raised Lozenge with Sliding Fader Travel
       ========================================================================= -->
  <div
    class="component-node node-center-lozenge"
    class:highlighted={activeComponent === 'center-lozenge'}
  >
    {#if decomposed}
      <div class="projection-line" aria-hidden="true"></div>
    {/if}
    <button
      type="button"
      class="hardware-control ctrl-center-lozenge"
      class:pressed={centerPressed}
      class:active={centerActive}
      class:dragging={lozengeDragging}
      onpointerdown={onLozengePointerDown}
      onpointermove={onLozengePointerMove}
      onpointerup={onLozengePointerUp}
      onpointercancel={onLozengePointerUp}
      onclick={() => onselectcomponent?.('center-lozenge')}
      title="Fader"
      aria-label="Fader"
    >
      <span class="cap-surface">
        <span class="fader-indicator" style:--val={sliderValue}></span>
      </span>
    </button>
  </div>

  <!-- =========================================================================
       3. SMALL PILL GROOVE (Horizontal: Right Cluster at 386px | Vertical: Upper-Mid at 198px)
       Detented 3-Step Recessed Notch
       ========================================================================= -->
  <div
    class="component-node node-small-pill"
    class:highlighted={activeComponent === 'small-pill'}
  >
    {#if decomposed}
      <div class="projection-line" aria-hidden="true"></div>
    {/if}
    <button
      type="button"
      class="hardware-control ctrl-small-pill step-{smallStep}"
      class:pressed={smallPressed}
      onmousedown={() => { if (interactive) smallPressed = true; }}
      onmouseup={() => {
        if (interactive) {
          smallPressed = false;
          smallStep = (smallStep + 1) % 3;
          notifyChange();
          onselectcomponent?.('small-pill');
        }
      }}
      onmouseleave={() => { if (interactive) smallPressed = false; }}
      ontouchstart={() => { if (interactive) smallPressed = true; }}
      ontouchend={() => {
        if (interactive) {
          smallPressed = false;
          smallStep = (smallStep + 1) % 3;
          notifyChange();
          onselectcomponent?.('small-pill');
        }
      }}
      title="Step Selector"
      aria-label="Step"
    >
      <span class="cap-surface"></span>
    </button>
  </div>

  <!-- =========================================================================
       4. SQUIRCLE PAD (Horizontal: Right Cluster at 446px | Vertical: Upper at 112px)
       Tactile Squircle Impulse Pad
       ========================================================================= -->
  <div
    class="component-node node-squircle"
    class:highlighted={activeComponent === 'squircle'}
  >
    {#if decomposed}
      <div class="projection-line" aria-hidden="true"></div>
    {/if}
    <button
      type="button"
      class="hardware-control ctrl-squircle"
      class:pressed={rectPressed}
      class:impulse={rectPressure > 0.05}
      onpointerdown={() => {
        if (interactive) {
          triggerSquircleImpulse();
          onselectcomponent?.('squircle');
        }
      }}
      title="Pad"
      aria-label="Pad"
    >
      <span class="cap-surface"></span>
    </button>
  </div>

  <!-- =========================================================================
       5. CAPSULE B (Horizontal: Far-Right at 514px | Vertical: Top Accent Cap at 14px)
       Accent Keycap with Optional Dark Head & Emblem
       ========================================================================= -->
  <div
    class="component-node node-capsule-b"
    class:highlighted={activeComponent === 'capsule-b'}
  >
    {#if decomposed}
      <div class="projection-line" aria-hidden="true"></div>
    {/if}
    <button
      type="button"
      class="hardware-control ctrl-capsule-b"
      class:dark-cap={hasDarkAccentCap}
      class:pressed={rightPressed}
      class:active={rightActive}
      onmousedown={() => { if (interactive) rightPressed = true; }}
      onmouseup={() => {
        if (interactive) {
          rightPressed = false;
          rightActive = !rightActive;
          notifyChange();
          onselectcomponent?.('capsule-b');
        }
      }}
      onmouseleave={() => { if (interactive) rightPressed = false; }}
      ontouchstart={() => { if (interactive) rightPressed = true; }}
      ontouchend={() => {
        if (interactive) {
          rightPressed = false;
          rightActive = !rightActive;
          notifyChange();
          onselectcomponent?.('capsule-b');
        }
      }}
      title="Capsule B"
      aria-label="Capsule B"
    >
      <span class="cap-surface"></span>
    </button>
  </div>
  </div>
</div>


<style>
  /* Base Hardware Bar */
  /* Housing wrapper manages the bounding box on the layout stage */
  .tele-bar-housing {
    position: relative;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    transition: width 0.5s cubic-bezier(0.16, 1, 0.3, 1),
                height 0.5s cubic-bezier(0.16, 1, 0.3, 1);
  }

  .tele-bar-housing.orient-vertical {
    width: calc(56px * var(--bar-scale, 1));
    height: calc(598px * var(--bar-scale, 1));
  }

  .tele-bar-housing.orient-horizontal {
    width: calc(598px * var(--bar-scale, 1));
    height: calc(56px * var(--bar-scale, 1));
  }

  /* Physical Hardware Bar: Unified 56px × 598px chassis that physically rotates */
  .tele-bar {
    position: absolute;
    top: 50%;
    left: 50%;
    width: calc(56px * var(--bar-scale, 1));
    height: calc(598px * var(--bar-scale, 1));
    border-radius: calc(28px * var(--bar-scale, 1));
    box-sizing: border-box;
    user-select: none;
    -webkit-user-select: none;
    opacity: var(--layer-opacity, 1);
    transform-origin: center center;
    transform-style: preserve-3d;
    transition: transform 0.5s cubic-bezier(0.16, 1, 0.3, 1),
                box-shadow 0.4s cubic-bezier(0.16, 1, 0.3, 1),
                opacity 0.3s ease,
                background 0.35s ease;
  }

  /* Vertical Orientation (0deg): Clean studio ceiling lighting, tight physical contact */
  .tele-bar.orient-vertical {
    transform: translate(-50%, -50%) rotate(0deg);
    box-shadow:
      0 1px 2px rgba(0, 0, 0, 0.04),
      0 3px 8px -1px rgba(0, 0, 0, 0.035),
      0 8px 16px -4px var(--chassis-ambient-shadow, rgba(0, 0, 0, 0.03));
  }

  /* Horizontal Orientation (90deg clockwise): 
     Local +X translates to screen +Y (downwards) after rotate(90deg). */
  .tele-bar.orient-horizontal {
    transform: translate(-50%, -50%) rotate(90deg);
    box-shadow:
      1px 0 2px rgba(0, 0, 0, 0.04),
      3px 0 8px -1px rgba(0, 0, 0, 0.035),
      8px 0 16px -4px var(--chassis-ambient-shadow, rgba(0, 0, 0, 0.03));
  }

  /* =========================================================================
   * HARDWARE CONTROLS (Canonical Unified Coordinates)
   * Exact physical layout along the 598px chassis from Accent Cap (top)
   * to Base Cap (bottom). Rotates as a single rigid body.
   * ========================================================================= */
  /* Control Dimensions and Absolute Coordinates */
  .node-capsule-b {
    top: calc(14px * var(--bar-scale, 1));
    left: calc(11px * var(--bar-scale, 1));
    width: calc(34px * var(--bar-scale, 1));
    height: calc(70px * var(--bar-scale, 1));
    border-radius: calc(17px * var(--bar-scale, 1));
  }

  .node-squircle {
    top: calc(95px * var(--bar-scale, 1));
    left: calc(11px * var(--bar-scale, 1));
    width: calc(34px * var(--bar-scale, 1));
    height: calc(57px * var(--bar-scale, 1));
    border-radius: calc(8.5px * var(--bar-scale, 1));
  }

  .node-small-pill {
    top: calc(163px * var(--bar-scale, 1));
    left: calc(16px * var(--bar-scale, 1));
    width: calc(24px * var(--bar-scale, 1));
    height: calc(49px * var(--bar-scale, 1));
    border-radius: calc(12px * var(--bar-scale, 1));
  }

  .node-center-lozenge {
    top: calc(323px * var(--bar-scale, 1));
    left: calc(11px * var(--bar-scale, 1));
    width: calc(34px * var(--bar-scale, 1));
    height: calc(70px * var(--bar-scale, 1));
    border-radius: calc(17px * var(--bar-scale, 1));
  }

  .node-capsule-a {
    top: calc(514px * var(--bar-scale, 1));
    left: calc(11px * var(--bar-scale, 1));
    width: calc(34px * var(--bar-scale, 1));
    height: calc(70px * var(--bar-scale, 1));
    border-radius: calc(17px * var(--bar-scale, 1));
  }

  /* Molded Sockets for Decomposed View */
  .socket-capsule-b {
    top: calc(14px * var(--bar-scale, 1));
    left: calc(11px * var(--bar-scale, 1));
    width: calc(34px * var(--bar-scale, 1));
    height: calc(70px * var(--bar-scale, 1));
    border-radius: calc(17px * var(--bar-scale, 1));
  }

  .socket-squircle {
    top: calc(95px * var(--bar-scale, 1));
    left: calc(11px * var(--bar-scale, 1));
    width: calc(34px * var(--bar-scale, 1));
    height: calc(57px * var(--bar-scale, 1));
    border-radius: calc(8.5px * var(--bar-scale, 1));
  }

  .socket-small-pill {
    top: calc(163px * var(--bar-scale, 1));
    left: calc(16px * var(--bar-scale, 1));
    width: calc(24px * var(--bar-scale, 1));
    height: calc(49px * var(--bar-scale, 1));
    border-radius: calc(12px * var(--bar-scale, 1));
  }

  .socket-lozenge {
    top: calc(323px * var(--bar-scale, 1));
    left: calc(11px * var(--bar-scale, 1));
    width: calc(34px * var(--bar-scale, 1));
    height: calc(70px * var(--bar-scale, 1));
    border-radius: calc(17px * var(--bar-scale, 1));
  }

  .socket-capsule-a {
    top: calc(514px * var(--bar-scale, 1));
    left: calc(11px * var(--bar-scale, 1));
    width: calc(34px * var(--bar-scale, 1));
    height: calc(70px * var(--bar-scale, 1));
    border-radius: calc(17px * var(--bar-scale, 1));
  }

  /* Chassis bed housing */
  .chassis-bed {
    position: absolute;
    inset: 0;
    z-index: 1;
    border-radius: inherit;
    background: inherit;
    pointer-events: none;
    transform-style: preserve-3d;
    transition: transform 0.4s cubic-bezier(0.16, 1, 0.3, 1),
                opacity 0.4s ease;
  }

  .tele-bar.decomposed .chassis-bed {
    transform: translateZ(-24px) scale(0.98);
    opacity: 0.85;
    box-shadow: 0 4px 14px rgba(0, 0, 0, 0.05);
  }

  .chassis-specular-edge {
    position: absolute;
    inset: 0;
    border-radius: inherit;
    pointer-events: none;
    border: 1px solid var(--chassis-border);
  }

  .tele-bar.orient-vertical .chassis-specular-edge {
    box-shadow: inset 0 1px 1.5px var(--chassis-highlight),
                inset 0 -1px 1px var(--chassis-shadow-edge);
  }

  .tele-bar.orient-horizontal .chassis-specular-edge {
    box-shadow: inset 1px 0 1.5px var(--chassis-highlight),
                inset -1px 0 1px var(--chassis-shadow-edge);
  }

  .molded-socket {
    position: absolute;
    border-radius: inherit;
    border: 1px dashed rgba(0, 0, 0, 0.15);
    background: rgba(0, 0, 0, 0.03);
    box-shadow: inset 0 1.5px 3px rgba(0, 0, 0, 0.08);
  }

  .glass-reflection-streak {
    position: absolute;
    inset: 0;
    border-radius: inherit;
    pointer-events: none;
    background: linear-gradient(
      115deg,
      rgba(255, 255, 255, 0.45) 0%,
      rgba(255, 255, 255, 0.15) 24%,
      rgba(255, 255, 255, 0) 45%,
      rgba(255, 255, 255, 0.1) 75%,
      rgba(255, 255, 255, 0) 100%
    );
    opacity: 0.75;
    mix-blend-mode: overlay;
  }

  /* =========================================================================
   * COMPONENT NODES & CONTROLS (Absolute Rigid Positioning along 598px body)
   * ========================================================================= */
  .component-node {
    position: absolute;
    z-index: 5;
    transform-style: preserve-3d;
    box-sizing: border-box;
    transition: transform 0.45s cubic-bezier(0.16, 1, 0.3, 1),
                filter 0.2s ease;
  }

  .tele-bar.decomposed .node-capsule-a { transform: translate3d(0, 0, 32px); }
  .tele-bar.decomposed .node-center-lozenge { transform: translate3d(0, 0, 48px); }
  .tele-bar.decomposed .node-small-pill { transform: translate3d(0, 0, 24px); }
  .tele-bar.decomposed .node-squircle { transform: translate3d(0, 0, 40px); }
  .tele-bar.decomposed .node-capsule-b { transform: translate3d(0, 0, 54px); }

  .component-node.highlighted {
    filter: drop-shadow(0 0 8px rgba(120, 160, 150, 0.6));
  }

  /* Tactile Hardware Control Buttons */
  .hardware-control {
    all: unset;
    position: relative;
    display: block;
    width: 100%;
    height: 100%;
    cursor: pointer;
    box-sizing: border-box;
    border-radius: inherit;
    border: 1px solid var(--btn-border);
    touch-action: manipulation;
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
    position: relative;
  }

  /* Hardware Controls (Vertical: light from top, shadow down) */
  .tele-bar.orient-vertical .ctrl-capsule-a,
  .tele-bar.orient-vertical .ctrl-center-lozenge,
  .tele-bar.orient-vertical .ctrl-squircle,
  .tele-bar.orient-vertical .ctrl-capsule-b {
    box-shadow: inset 0 1.5px 1.5px var(--btn-highlight),
                inset 0 -1px 1px var(--btn-bevel-shadow),
                var(--btn-drop-shadow);
  }
  .tele-bar.orient-vertical .ctrl-capsule-a.pressed,
  .tele-bar.orient-vertical .ctrl-squircle.pressed,
  .tele-bar.orient-vertical .ctrl-capsule-b.pressed {
    transform: scale(0.975);
    box-shadow: inset 0 1px 1px var(--btn-highlight),
                inset 0 1px 2px rgba(0, 0, 0, 0.15),
                var(--btn-drop-shadow-pressed);
  }

  /* Hardware Controls (Horizontal: light from screen top, shadow down) */
  .tele-bar.orient-horizontal .ctrl-capsule-a,
  .tele-bar.orient-horizontal .ctrl-center-lozenge,
  .tele-bar.orient-horizontal .ctrl-squircle,
  .tele-bar.orient-horizontal .ctrl-capsule-b {
    box-shadow: inset 1.5px 0 1.5px var(--btn-highlight),
                inset -1px 0 1px var(--btn-bevel-shadow),
                var(--btn-drop-shadow-h);
  }
  .tele-bar.orient-horizontal .ctrl-capsule-a.pressed,
  .tele-bar.orient-horizontal .ctrl-squircle.pressed,
  .tele-bar.orient-horizontal .ctrl-capsule-b.pressed {
    transform: scale(0.975);
    box-shadow: inset 1px 0 1px var(--btn-highlight),
                inset 1px 0 2px rgba(0, 0, 0, 0.15),
                var(--btn-drop-shadow-pressed-h);
  }

  /* Capsule A (Base Cap) */
  .ctrl-capsule-a {
    background: var(--pill-bg);
  }
  .ctrl-capsule-a:hover { filter: brightness(1.02); }

  /* Center Lozenge / Fader */
  .ctrl-center-lozenge {
    background: var(--pill-bg);
    transform: translateY(calc(-1 * var(--fader-travel, 0px)));
    touch-action: none;
    cursor: ns-resize;
  }
  .tele-bar.orient-horizontal .ctrl-center-lozenge {
    cursor: ew-resize;
  }
  .ctrl-center-lozenge:hover { filter: brightness(1.025); }
  .ctrl-center-lozenge.pressed {
    filter: brightness(0.98);
  }
  .tele-bar.orient-vertical .ctrl-center-lozenge.dragging {
    cursor: grabbing;
    filter: brightness(1.03);
    box-shadow: inset 0 1.5px 1.5px var(--btn-highlight),
                0 4px 10px rgba(0, 0, 0, 0.18);
  }
  .tele-bar.orient-horizontal .ctrl-center-lozenge.dragging {
    cursor: grabbing;
    filter: brightness(1.03);
    box-shadow: inset 1.5px 0 1.5px var(--btn-highlight),
                4px 0 10px rgba(0, 0, 0, 0.18);
  }

  .fader-indicator {
    position: absolute;
    top: 50%;
    left: 50%;
    width: calc(4.5px * var(--bar-scale, 1));
    height: calc(4.5px * var(--bar-scale, 1));
    border-radius: 50%;
    background: rgba(0, 0, 0, 0.32);
    box-shadow: 0 1px 1px rgba(255, 255, 255, 0.65);
    transform: translate(-50%, -50%);
  }

  /* Small Pill Groove (Recessed 3-Step Notch) */
  .ctrl-small-pill {
    background: var(--small-pill-bg);
    border: 1px solid var(--recess-border);
  }
  .tele-bar.orient-vertical .ctrl-small-pill {
    box-shadow: inset 0 2px 4px var(--recess-shadow),
                inset 0 -1px 1px var(--recess-highlight);
  }
  .tele-bar.orient-horizontal .ctrl-small-pill {
    box-shadow: inset 2px 0 4px var(--recess-shadow),
                inset -1px 0 1px var(--recess-highlight);
  }
  .ctrl-small-pill:hover { filter: brightness(0.97); }
  .ctrl-small-pill.pressed {
    transform: scale(0.97);
  }
  .tele-bar.orient-vertical .ctrl-small-pill.pressed {
    box-shadow: inset 0 2.5px 5px var(--recess-shadow);
  }
  .tele-bar.orient-horizontal .ctrl-small-pill.pressed {
    box-shadow: inset 2.5px 0 5px var(--recess-shadow);
  }

  /* Squircle Pad */
  .ctrl-squircle {
    background: var(--squircle-bg);
  }
  .ctrl-squircle:hover { filter: brightness(1.02); }
  .ctrl-squircle.pressed,
  .ctrl-squircle.impulse {
    transform: scale(0.97);
  }
  .tele-bar.orient-vertical .ctrl-squircle.pressed,
  .tele-bar.orient-vertical .ctrl-squircle.impulse {
    box-shadow: inset 0 1.5px 3px rgba(0, 0, 0, 0.25),
                var(--btn-drop-shadow-pressed);
  }
  .tele-bar.orient-horizontal .ctrl-squircle.pressed,
  .tele-bar.orient-horizontal .ctrl-squircle.impulse {
    box-shadow: inset 1.5px 0 3px rgba(0, 0, 0, 0.25),
                var(--btn-drop-shadow-pressed-h);
  }

  /* Capsule B (Accent Cap) */
  .ctrl-capsule-b {
    background: var(--pill-bg);
  }
  .ctrl-capsule-b.dark-cap {
    background: linear-gradient(180deg, #2c2c2c 0%, #171717 100%);
    border: 1px solid rgba(0, 0, 0, 0.35);
  }
  .tele-bar.orient-vertical .ctrl-capsule-b.dark-cap {
    box-shadow:
      inset 0 1.5px 1.5px rgba(255, 255, 255, 0.35),
      inset 0 -1.5px 1.5px rgba(0, 0, 0, 0.8),
      0 3px 6px rgba(0, 0, 0, 0.35);
  }
  .tele-bar.orient-horizontal .ctrl-capsule-b.dark-cap {
    box-shadow:
      inset 1.5px 0 1.5px rgba(255, 255, 255, 0.35),
      inset -1.5px 0 1.5px rgba(0, 0, 0, 0.8),
      3px 0 6px rgba(0, 0, 0, 0.35);
  }
  .ctrl-capsule-b:hover { filter: brightness(1.02); }

  /* Soft-matte monochromatic unibody overrides */
  .tele-bar.material-soft-matte .ctrl-capsule-b.dark-cap {
    background: var(--pill-bg);
    border: 1px solid var(--btn-border);
  }
  .tele-bar.material-soft-matte.orient-vertical .ctrl-capsule-b.dark-cap {
    box-shadow: inset 0 1.5px 1.5px var(--btn-highlight),
                inset 0 -1px 1px var(--btn-bevel-shadow),
                var(--btn-drop-shadow);
  }
  .tele-bar.material-soft-matte.orient-horizontal .ctrl-capsule-b.dark-cap {
    box-shadow: inset 1.5px 0 1.5px var(--btn-highlight),
                inset -1px 0 1px var(--btn-bevel-shadow),
                var(--btn-drop-shadow-h);
  }
  .tele-bar.material-soft-matte .fader-indicator {
    background: rgba(0, 0, 0, 0.12);
    box-shadow: inset 0 1px 1px rgba(0, 0, 0, 0.16),
                0 0.5px 1px rgba(255, 255, 255, 0.5);
  }

  /* =========================================================================
   * THEMES (MONOCHROMATIC SOFT PLASTIC UNIBODY BY DEFAULT, LAMINATED ON TOGGLE)
   * ========================================================================= */
  .theme-platinum {
    background: linear-gradient(180deg, #dedada 0%, #d8d4d4 45%, #cecaca 100%);
    --chassis-border: rgba(0, 0, 0, 0.04);
    --chassis-highlight: rgba(255, 255, 255, 0.65);
    --chassis-shadow-edge: rgba(120, 115, 115, 0.14);
    --chassis-ambient-shadow: rgba(50, 50, 50, 0.035);
    --chassis-color-bounce: transparent;

    --pill-bg: linear-gradient(180deg, #e0dcdc 0%, #d8d4d4 45%, #d0cccc 100%);
    --squircle-bg: linear-gradient(180deg, #e0dcdc 0%, #d8d4d4 45%, #d0cccc 100%);
    --small-pill-bg: linear-gradient(180deg, #c7c3c3 0%, #d1cdcd 100%);
    --btn-border: rgba(0, 0, 0, 0.04);
    --btn-highlight: rgba(255, 255, 255, 0.58);
    --btn-bevel-shadow: rgba(80, 75, 75, 0.12);
    --btn-drop-shadow: 0 1px 2.5px rgba(0, 0, 0, 0.06), 0 2px 6px -1px rgba(0, 0, 0, 0.04);
    --btn-drop-shadow-h: 1px 0 2.5px rgba(0, 0, 0, 0.06), 2px 0 6px -1px rgba(0, 0, 0, 0.04);
    --btn-drop-shadow-pressed: 0 0.5px 1.5px rgba(0, 0, 0, 0.1);
    --btn-drop-shadow-pressed-h: 0.5px 0 1.5px rgba(0, 0, 0, 0.1);

    --recess-border: rgba(0, 0, 0, 0.05);
    --recess-shadow: rgba(70, 65, 65, 0.18);
    --recess-highlight: rgba(255, 255, 255, 0.55);
  }
  .theme-platinum.material-laminated {
    --pill-bg: linear-gradient(180deg, #faf8f8 0%, #ebe7e7 100%);
    --squircle-bg: linear-gradient(180deg, #fbf9f9 0%, #ede9e9 100%);
    --small-pill-bg: linear-gradient(180deg, #c2bebe 0%, #d1cdcd 100%);
    --btn-border: rgba(0, 0, 0, 0.06);
    --btn-highlight: rgba(255, 255, 255, 0.98);
  }

  .theme-ivory {
    background: linear-gradient(180deg, #fdf9f9 0%, #f8f4f4 45%, #f1eded 100%);
    --chassis-border: rgba(0, 0, 0, 0.035);
    --chassis-highlight: rgba(255, 255, 255, 0.85);
    --chassis-shadow-edge: rgba(140, 125, 125, 0.12);
    --chassis-ambient-shadow: rgba(90, 80, 70, 0.03);
    --chassis-color-bounce: transparent;

    --pill-bg: linear-gradient(180deg, #fefafa 0%, #f8f4f4 45%, #f2eeee 100%);
    --squircle-bg: linear-gradient(180deg, #fefafa 0%, #f8f4f4 45%, #f2eeee 100%);
    --small-pill-bg: linear-gradient(180deg, #eae4e4 0%, #f0ebeb 100%);
    --btn-border: rgba(0, 0, 0, 0.035);
    --btn-highlight: rgba(255, 255, 255, 0.72);
    --btn-bevel-shadow: rgba(130, 110, 110, 0.09);
    --btn-drop-shadow: 0 1px 2.5px rgba(100, 80, 80, 0.06), 0 2px 6px -1px rgba(100, 80, 80, 0.04);
    --btn-drop-shadow-h: 1px 0 2.5px rgba(100, 80, 80, 0.06), 2px 0 6px -1px rgba(100, 80, 80, 0.04);
    --btn-drop-shadow-pressed: 0 0.5px 1.5px rgba(100, 80, 80, 0.1);
    --btn-drop-shadow-pressed-h: 0.5px 0 1.5px rgba(100, 80, 80, 0.1);

    --recess-border: rgba(0, 0, 0, 0.04);
    --recess-shadow: rgba(100, 85, 85, 0.14);
    --recess-highlight: rgba(255, 255, 255, 0.65);
  }
  .theme-ivory.material-laminated {
    --pill-bg: linear-gradient(180deg, #ffffff 0%, #f7f5f2 100%);
    --squircle-bg: linear-gradient(180deg, #ffffff 0%, #f8f6f3 100%);
    --small-pill-bg: linear-gradient(180deg, #dfdad5 0%, #e8e4df 100%);
    --btn-border: rgba(0, 0, 0, 0.05);
    --btn-highlight: rgba(255, 255, 255, 1);
  }

  .theme-coral {
    background: linear-gradient(180deg, #f0b2b2 0%, #e8a9a9 45%, #df9e9e 100%);
    --chassis-border: rgba(120, 40, 40, 0.05);
    --chassis-highlight: rgba(255, 255, 255, 0.55);
    --chassis-shadow-edge: rgba(140, 60, 60, 0.15);
    --chassis-ambient-shadow: rgba(130, 45, 45, 0.04);
    --chassis-color-bounce: transparent;

    --pill-bg: linear-gradient(180deg, #f0b2b2 0%, #e8a9a9 45%, #e0a0a0 100%);
    --squircle-bg: linear-gradient(180deg, #f0b2b2 0%, #e8a9a9 45%, #e0a0a0 100%);
    --small-pill-bg: linear-gradient(180deg, #d89696 0%, #e2a2a2 100%);
    --btn-border: rgba(100, 35, 35, 0.05);
    --btn-highlight: rgba(255, 255, 255, 0.48);
    --btn-bevel-shadow: rgba(110, 45, 45, 0.13);
    --btn-drop-shadow: 0 1px 2.5px rgba(80, 25, 25, 0.08), 0 2px 6px -1px rgba(80, 25, 25, 0.05);
    --btn-drop-shadow-h: 1px 0 2.5px rgba(80, 25, 25, 0.08), 2px 0 6px -1px rgba(80, 25, 25, 0.05);
    --btn-drop-shadow-pressed: 0 0.5px 1.5px rgba(80, 25, 25, 0.12);
    --btn-drop-shadow-pressed-h: 0.5px 0 1.5px rgba(80, 25, 25, 0.12);

    --recess-border: rgba(100, 35, 35, 0.06);
    --recess-shadow: rgba(110, 45, 45, 0.18);
    --recess-highlight: rgba(255, 255, 255, 0.5);
  }
  .theme-coral.material-laminated {
    --pill-bg: linear-gradient(180deg, #fef0f0 0%, #f7d6d6 100%);
    --squircle-bg: linear-gradient(180deg, #fef2f2 0%, #f8dad8 100%);
    --small-pill-bg: linear-gradient(180deg, #d69696 0%, #e6a7a7 100%);
    --btn-border: rgba(140, 50, 50, 0.08);
    --btn-highlight: rgba(255, 255, 255, 0.95);
  }

  .theme-sky {
    background: linear-gradient(180deg, #ccdee3 0%, #c6d8dd 45%, #bdcfd4 100%);
    --chassis-border: rgba(30, 75, 85, 0.04);
    --chassis-highlight: rgba(255, 255, 255, 0.6);
    --chassis-shadow-edge: rgba(70, 115, 125, 0.15);
    --chassis-ambient-shadow: rgba(40, 95, 105, 0.04);
    --chassis-color-bounce: transparent;

    --pill-bg: linear-gradient(180deg, #ccdee3 0%, #c6d8dd 45%, #bdcfd4 100%);
    --squircle-bg: linear-gradient(180deg, #ccdee3 0%, #c6d8dd 45%, #bdcfd4 100%);
    --small-pill-bg: linear-gradient(180deg, #b6cad0 0%, #c1d4da 100%);
    --btn-border: rgba(30, 65, 75, 0.04);
    --btn-highlight: rgba(255, 255, 255, 0.52);
    --btn-bevel-shadow: rgba(40, 75, 85, 0.13);
    --btn-drop-shadow: 0 1px 2.5px rgba(25, 60, 70, 0.08), 0 2px 6px -1px rgba(25, 60, 70, 0.05);
    --btn-drop-shadow-h: 1px 0 2.5px rgba(25, 60, 70, 0.08), 2px 0 6px -1px rgba(25, 60, 70, 0.05);
    --btn-drop-shadow-pressed: 0 0.5px 1.5px rgba(25, 60, 70, 0.12);
    --btn-drop-shadow-pressed-h: 0.5px 0 1.5px rgba(25, 60, 70, 0.12);

    --recess-border: rgba(30, 70, 80, 0.05);
    --recess-shadow: rgba(40, 70, 80, 0.18);
    --recess-highlight: rgba(255, 255, 255, 0.5);
  }
  .theme-sky.material-laminated {
    --pill-bg: linear-gradient(180deg, #f0fbfc 0%, #d8edf0 100%);
    --squircle-bg: linear-gradient(180deg, #f2fcfe 0%, #daf0f2 100%);
    --small-pill-bg: linear-gradient(180deg, #a8cbcf 0%, #b8dbe0 100%);
    --btn-border: rgba(40, 95, 105, 0.08);
    --btn-highlight: rgba(255, 255, 255, 0.98);
  }

  .theme-sage {
    background: linear-gradient(180deg, #c1d2cf 0%, #bbccc9 45%, #b2c3c0 100%);
    --chassis-border: rgba(35, 65, 60, 0.04);
    --chassis-highlight: rgba(255, 255, 255, 0.6);
    --chassis-shadow-edge: rgba(80, 110, 105, 0.15);
    --chassis-ambient-shadow: rgba(50, 80, 55, 0.035);
    --chassis-color-bounce: transparent;

    --pill-bg: linear-gradient(180deg, #c0d1ce 0%, #bbccc9 45%, #b3c4c1 100%);
    --squircle-bg: linear-gradient(180deg, #c0d1ce 0%, #bbccc9 45%, #b3c4c1 100%);
    --small-pill-bg: linear-gradient(180deg, #abc0bc 0%, #b5c7c4 100%);
    --btn-border: rgba(40, 65, 60, 0.04);
    --btn-highlight: rgba(255, 255, 255, 0.52);
    --btn-bevel-shadow: rgba(60, 85, 80, 0.13);
    --btn-drop-shadow: 0 1px 2.5px rgba(30, 55, 50, 0.08), 0 2px 6px -1px rgba(30, 55, 50, 0.05);
    --btn-drop-shadow-h: 1px 0 2.5px rgba(30, 55, 50, 0.08), 2px 0 6px -1px rgba(30, 55, 50, 0.05);
    --btn-drop-shadow-pressed: 0 0.5px 1.5px rgba(30, 55, 50, 0.12);
    --btn-drop-shadow-pressed-h: 0.5px 0 1.5px rgba(30, 55, 50, 0.12);

    --recess-border: rgba(30, 60, 55, 0.05);
    --recess-shadow: rgba(50, 75, 70, 0.18);
    --recess-highlight: rgba(255, 255, 255, 0.5);
  }
  .theme-sage.material-laminated {
    --pill-bg: linear-gradient(180deg, #f5fbf4 0%, #e6efe5 100%);
    --squircle-bg: linear-gradient(180deg, #f7fcf6 0%, #e9f2e8 100%);
    --small-pill-bg: linear-gradient(180deg, #c2cec0 0%, #d2ded0 100%);
    --btn-border: rgba(50, 80, 55, 0.08);
    --btn-highlight: rgba(255, 255, 255, 0.98);
  }

  .theme-terracotta {
    background: linear-gradient(180deg, #efa07a 0%, #e7946e 45%, #dc8760 100%);
    --chassis-border: rgba(100, 40, 15, 0.05);
    --chassis-highlight: rgba(255, 255, 255, 0.52);
    --chassis-shadow-edge: rgba(130, 60, 25, 0.16);
    --chassis-ambient-shadow: rgba(130, 55, 20, 0.045);
    --chassis-color-bounce: transparent;

    --pill-bg: linear-gradient(180deg, #f0a27c 0%, #e7946e 45%, #de8a63 100%);
    --squircle-bg: linear-gradient(180deg, #f0a27c 0%, #e7946e 45%, #de8a63 100%);
    --small-pill-bg: linear-gradient(180deg, #d6835d 0%, #e0906a 100%);
    --btn-border: rgba(90, 35, 10, 0.05);
    --btn-highlight: rgba(255, 255, 255, 0.45);
    --btn-bevel-shadow: rgba(100, 40, 15, 0.13);
    --btn-drop-shadow: 0 1px 2.5px rgba(70, 25, 5, 0.09), 0 2px 6px -1px rgba(70, 25, 5, 0.05);
    --btn-drop-shadow-h: 1px 0 2.5px rgba(70, 25, 5, 0.09), 2px 0 6px -1px rgba(70, 25, 5, 0.05);
    --btn-drop-shadow-pressed: 0 0.5px 1.5px rgba(70, 25, 5, 0.12);
    --btn-drop-shadow-pressed-h: 0.5px 0 1.5px rgba(70, 25, 5, 0.12);

    --recess-border: rgba(80, 30, 10, 0.06);
    --recess-shadow: rgba(100, 40, 15, 0.18);
    --recess-highlight: rgba(255, 255, 255, 0.5);
  }
  .theme-terracotta.material-laminated {
    --pill-bg: linear-gradient(180deg, #feedde 0%, #f8cfbb 100%);
    --squircle-bg: linear-gradient(180deg, #fef0e3 0%, #f9d3c0 100%);
    --small-pill-bg: linear-gradient(180deg, #d17b50 0%, #e28e64 100%);
    --btn-border: rgba(130, 55, 20, 0.09);
    --btn-highlight: rgba(255, 255, 255, 0.95);
  }

  .theme-frost {
    background: linear-gradient(180deg, #dfeef0 0%, #d9e6e8 45%, #cfe0e2 100%);
    --chassis-border: rgba(40, 75, 80, 0.04);
    --chassis-highlight: rgba(255, 255, 255, 0.65);
    --chassis-shadow-edge: rgba(90, 125, 130, 0.15);
    --chassis-ambient-shadow: rgba(50, 90, 100, 0.03);
    --chassis-color-bounce: transparent;

    --pill-bg: linear-gradient(180deg, #e0eff1 0%, #d9e6e8 45%, #d1e1e4 100%);
    --squircle-bg: linear-gradient(180deg, #e0eff1 0%, #d9e6e8 45%, #d1e1e4 100%);
    --small-pill-bg: linear-gradient(180deg, #c8dadc 0%, #d3e3e6 100%);
    --btn-border: rgba(40, 70, 75, 0.04);
    --btn-highlight: rgba(255, 255, 255, 0.58);
    --btn-bevel-shadow: rgba(50, 80, 85, 0.1);
    --btn-drop-shadow: 0 1px 2.5px rgba(25, 50, 55, 0.07), 0 2px 6px -1px rgba(25, 50, 55, 0.04);
    --btn-drop-shadow-h: 1px 0 2.5px rgba(25, 50, 55, 0.07), 2px 0 6px -1px rgba(25, 50, 55, 0.04);
    --btn-drop-shadow-pressed: 0 0.5px 1.5px rgba(25, 50, 55, 0.1);
    --btn-drop-shadow-pressed-h: 0.5px 0 1.5px rgba(25, 50, 55, 0.1);

    --recess-border: rgba(30, 65, 70, 0.05);
    --recess-shadow: rgba(45, 75, 80, 0.16);
    --recess-highlight: rgba(255, 255, 255, 0.55);
  }
  .theme-frost.material-laminated {
    --pill-bg: linear-gradient(180deg, #fafefe 0%, #edf6f8 100%);
    --squircle-bg: linear-gradient(180deg, #fcffff 0%, #eff8fa 100%);
    --small-pill-bg: linear-gradient(180deg, #c2d6da 0%, #d3e5e8 100%);
    --btn-border: rgba(50, 90, 100, 0.06);
    --btn-highlight: rgba(255, 255, 255, 1);
  }

  /* Glass Mode */
  .tele-bar.glass-mode {
    backdrop-filter: blur(12px) saturate(1.15);
    -webkit-backdrop-filter: blur(12px) saturate(1.15);
  }
</style>
