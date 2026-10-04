<script lang="ts">
  import TeleBar from './lib/TeleBar.svelte';

  // Subtle studio lighting environment
  let env = $state<'studio' | 'neutral' | 'subdued'>('studio');
  let scale = $state<number>(1.1);
  let showOverlay = $state<boolean>(false);
</script>

<main class="viewport env-{env}">
  <!-- Minimal top ambient space -->
  <div class="canvas-stage">
    <!-- Reference Comparison (Subtle Ghost Overlay) -->
    {#if showOverlay}
      <div class="reference-ghost" style:--bar-scale={scale}>
        <img
          src="/assets/reference/reference_spec.png"
          alt="Reference specification"
          class="ghost-img"
        />
      </div>
    {/if}

    <!-- Triad of Tele Hardware Bars (As in Reference Spec) -->
    <div class="bars-stack" style:--bar-scale={scale}>
      <!-- Bar 1: Sage Muted Finish -->
      <div class="bar-slot">
        <TeleBar theme="sage" {scale} />
      </div>

      <!-- Bar 2: Slate Blue Finish -->
      <div class="bar-slot">
        <TeleBar theme="slate" {scale} />
      </div>

      <!-- Bar 3: Porcelain Alabaster Finish -->
      <div class="bar-slot">
        <TeleBar theme="porcelain" {scale} />
      </div>
    </div>
  </div>

  <!-- Ultra-subtle minimal bottom controller (pure forms, zero text clutter) -->
  <nav class="subtle-dock" aria-label="Workbench controls">
    <!-- Environment switcher dots -->
    <div class="dock-cluster">
      <button
        type="button"
        class="dock-dot dot-studio"
        class:selected={env === 'studio'}
        onclick={() => (env = 'studio')}
        title="Studio Pure White"
        aria-label="Studio pure white background"
      ></button>
      <button
        type="button"
        class="dock-dot dot-neutral"
        class:selected={env === 'neutral'}
        onclick={() => (env = 'neutral')}
        title="Soft Neutral Canvas"
        aria-label="Soft neutral background"
      ></button>
      <button
        type="button"
        class="dock-dot dot-subdued"
        class:selected={env === 'subdued'}
        onclick={() => (env = 'subdued')}
        title="Low-Key Matte Slate"
        aria-label="Subdued background"
      ></button>
    </div>

    <div class="dock-divider"></div>

    <!-- Scale toggles (subtle geometric capsules) -->
    <div class="dock-cluster">
      <button
        type="button"
        class="scale-pill"
        class:selected={scale === 1}
        onclick={() => (scale = 1)}
        title="1.0x 1:1 Reference Scale"
        aria-label="1.0x Scale"
      >
        <span class="scale-bar bar-1"></span>
      </button>
      <button
        type="button"
        class="scale-pill"
        class:selected={scale === 1.15}
        onclick={() => (scale = 1.15)}
        title="1.15x Presentation Scale"
        aria-label="1.15x Scale"
      >
        <span class="scale-bar bar-2"></span>
      </button>
      <button
        type="button"
        class="scale-pill"
        class:selected={scale === 1.35}
        onclick={() => (scale = 1.35)}
        title="1.35x Micro-Detail Inspection Scale"
        aria-label="1.35x Scale"
      >
        <span class="scale-bar bar-3"></span>
      </button>
    </div>

    <div class="dock-divider"></div>

    <!-- Overlay toggle (geometric double ring) -->
    <button
      type="button"
      class="dock-action"
      class:active={showOverlay}
      onclick={() => (showOverlay = !showOverlay)}
      title="Toggle Reference Alignment Overlay"
      aria-label="Toggle reference alignment overlay"
    >
      <div class="target-glyph">
        <span class="ring-outer"></span>
        <span class="ring-inner"></span>
      </div>
    </button>
  </nav>
</main>

<style>
  .viewport {
    width: 100vw;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 60px 24px 80px;
    box-sizing: border-box;
    transition: background-color 0.4s ease;
    position: relative;
  }

  .env-studio {
    background-color: #ffffff;
  }

  .env-neutral {
    background-color: #f7f6f4;
  }

  .env-subdued {
    background-color: #e4e7e6;
  }

  .canvas-stage {
    position: relative;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    width: 100%;
    max-width: 900px;
  }

  /* Vertical stack matching reference cadence */
  .bars-stack {
    display: flex;
    flex-direction: column;
    align-items: center;
    /* Exactly matching the vertical rhythm in the reference image: ~76px at 1x */
    gap: calc(76px * var(--bar-scale, 1));
    z-index: 2;
  }

  .bar-slot {
    display: flex;
    align-items: center;
    justify-content: center;
  }

  /* Ghost overlay for pixel-accurate fidelity checking */
  .reference-ghost {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    pointer-events: none;
    z-index: 5;
    opacity: 0.35;
    filter: contrast(1.1);
  }

  .ghost-img {
    width: calc(741px * var(--bar-scale, 1));
    height: auto;
    display: block;
  }

  /* Minimal floating dock at bottom */
  .subtle-dock {
    position: fixed;
    bottom: 28px;
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 8px 16px;
    background: rgba(255, 255, 255, 0.65);
    backdrop-filter: blur(16px);
    -webkit-backdrop-filter: blur(16px);
    border: 1px solid rgba(0, 0, 0, 0.06);
    border-radius: 9999px;
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.04);
    z-index: 100;
  }

  .dock-cluster {
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .dock-divider {
    width: 1px;
    height: 16px;
    background: rgba(0, 0, 0, 0.08);
  }

  /* Dot environment switchers */
  .dock-dot {
    all: unset;
    cursor: pointer;
    width: 14px;
    height: 14px;
    border-radius: 50%;
    box-sizing: border-box;
    transition: transform 0.2s ease, border-color 0.2s ease;
    border: 1.5px solid transparent;
  }

  .dot-studio {
    background-color: #ffffff;
    box-shadow: inset 0 0 0 1px rgba(0, 0, 0, 0.15);
  }

  .dot-neutral {
    background-color: #e5e3de;
    box-shadow: inset 0 0 0 1px rgba(0, 0, 0, 0.08);
  }

  .dot-subdued {
    background-color: #c0c6c4;
    box-shadow: inset 0 0 0 1px rgba(0, 0, 0, 0.1);
  }

  .dock-dot:hover {
    transform: scale(1.15);
  }

  .dock-dot.selected {
    transform: scale(1.2);
    border-color: rgba(0, 0, 0, 0.4);
  }

  /* Scale geometric toggles */
  .scale-pill {
    all: unset;
    cursor: pointer;
    width: 26px;
    height: 18px;
    border-radius: 9px;
    background: rgba(0, 0, 0, 0.04);
    display: flex;
    align-items: center;
    justify-content: center;
    transition: background 0.15s ease, transform 0.15s ease;
  }

  .scale-pill:hover {
    background: rgba(0, 0, 0, 0.08);
  }

  .scale-pill.selected {
    background: rgba(0, 0, 0, 0.14);
  }

  .scale-bar {
    display: block;
    background: rgba(0, 0, 0, 0.5);
    border-radius: 1px;
    height: 3px;
  }

  .bar-1 { width: 8px; }
  .bar-2 { width: 12px; }
  .bar-3 { width: 16px; }

  /* Overlay toggle action */
  .dock-action {
    all: unset;
    cursor: pointer;
    width: 24px;
    height: 24px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 50%;
    transition: background 0.15s ease;
  }

  .dock-action:hover {
    background: rgba(0, 0, 0, 0.05);
  }

  .dock-action.active {
    background: rgba(0, 0, 0, 0.1);
  }

  .target-glyph {
    position: relative;
    width: 14px;
    height: 14px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .ring-outer {
    position: absolute;
    width: 12px;
    height: 12px;
    border-radius: 50%;
    border: 1.5px solid rgba(0, 0, 0, 0.45);
  }

  .ring-inner {
    position: absolute;
    width: 4px;
    height: 4px;
    border-radius: 50%;
    background: rgba(0, 0, 0, 0.5);
  }
</style>
