<script lang="ts">
  import type { ThemeVariant } from './TeleBar.svelte';

  interface Props {
    theme?: ThemeVariant;
    controllerActive?: boolean;
    dockbarActive?: boolean;
    onexpandcontroller?: () => void;
    onexpanddockbar?: () => void;
    onstimulus?: (
      d1: { x: number; y: number; pressure: number },
      d2: { x: number; y: number; pressure: number }
    ) => void;
  }

  let {
    theme = 'sage',
    controllerActive = false,
    dockbarActive = false,
    onexpandcontroller,
    onexpanddockbar,
    onstimulus
  }: Props = $props();

  // theme palettes for realistic optical water refraction
  const themeSpecs: Record<string, {
    accent: string;
    glow: string;
    rim: string;
    badge: string;
  }> = {
    sage: {
      accent: '#6e8e86',
      glow: 'rgba(110, 142, 134, 0.35)',
      rim: 'rgba(180, 205, 200, 0.85)',
      badge: 'sage'
    },
    terracotta: {
      accent: '#e07a5f',
      glow: 'rgba(196, 77, 59, 0.38)',
      rim: 'rgba(235, 150, 130, 0.85)',
      badge: 'terracotta'
    },
    coral: {
      accent: '#f4a261',
      glow: 'rgba(224, 122, 95, 0.35)',
      rim: 'rgba(248, 185, 135, 0.85)',
      badge: 'coral'
    },
    sky: {
      accent: '#38bdf8',
      glow: 'rgba(56, 189, 248, 0.35)',
      rim: 'rgba(145, 218, 254, 0.85)',
      badge: 'sky'
    },
    frost: {
      accent: '#0ea5e9',
      glow: 'rgba(14, 165, 233, 0.35)',
      rim: 'rgba(196, 235, 254, 0.85)',
      badge: 'frost'
    },
    ivory: {
      accent: '#b4966e',
      glow: 'rgba(180, 150, 110, 0.32)',
      rim: 'rgba(220, 195, 160, 0.82)',
      badge: 'ivory'
    },
    platinum: {
      accent: '#c44d3b',
      glow: 'rgba(196, 77, 59, 0.32)',
      rim: 'rgba(220, 226, 232, 0.85)',
      badge: 'platinum'
    }
  };

  const currentTheme = $derived(themeSpecs[theme] || themeSpecs.sage);

  // decoupled positions: each droplet sits still in its natural resting place
  let cX = $state<number | null>(null);
  let cY = $state<number | null>(null);
  let isDraggingC = false;
  let dragStartCX = 0;
  let dragStartCY = 0;
  let initialCX = 0;
  let initialCY = 0;
  let dragDistC = 0;

  let dX = $state<number | null>(null);
  let dY = $state<number | null>(null);
  let isDraggingD = false;
  let dragStartDX = 0;
  let dragStartDY = 0;
  let initialDX = 0;
  let initialDY = 0;
  let dragDistD = 0;

  // controller droplet pointer interactions
  function handleDownC(e: PointerEvent) {
    isDraggingC = true;
    dragDistC = 0;
    dragStartCX = e.clientX;
    dragStartCY = e.clientY;

    if (cX === null || cY === null) {
      if (typeof window !== 'undefined') {
        cX = window.innerWidth * 0.5;
        cY = window.innerHeight * 0.44;
      } else {
        cX = 600;
        cY = 360;
      }
    }
    initialCX = cX;
    initialCY = cY;

    try {
      (e.currentTarget as HTMLElement).setPointerCapture(e.pointerId);
    } catch {}

    onstimulus?.(
      { x: cX, y: cY, pressure: 0.9 },
      { x: dX ?? (typeof window !== 'undefined' ? window.innerWidth * 0.5 : 600), y: dY ?? 680, pressure: 0.2 }
    );
  }

  function handleMoveC(e: PointerEvent) {
    if (!isDraggingC) return;
    const dx = e.clientX - dragStartCX;
    const dy = e.clientY - dragStartCY;
    dragDistC = Math.hypot(dx, dy);

    const pad = 32;
    const w = typeof window !== 'undefined' ? window.innerWidth : 1200;
    const h = typeof window !== 'undefined' ? window.innerHeight : 800;

    cX = Math.max(pad, Math.min(w - pad, initialCX + dx));
    cY = Math.max(pad, Math.min(h - pad, initialCY + dy));

    onstimulus?.(
      { x: cX, y: cY, pressure: 0.6 },
      { x: dX ?? (w * 0.5), y: dY ?? (h - 70), pressure: 0.2 }
    );
  }

  function handleUpC(e: PointerEvent) {
    if (!isDraggingC) return;
    isDraggingC = false;

    try {
      (e.currentTarget as HTMLElement).releasePointerCapture(e.pointerId);
    } catch {}

    // tap detection: if tapped without dragging, expand form
    if (dragDistC < 6) {
      onexpandcontroller?.();
    }
  }

  // dockbar dewdrop pointer interactions
  function handleDownD(e: PointerEvent) {
    isDraggingD = true;
    dragDistD = 0;
    dragStartDX = e.clientX;
    dragStartDY = e.clientY;

    if (dX === null || dY === null) {
      if (typeof window !== 'undefined') {
        dX = window.innerWidth * 0.5;
        dY = window.innerHeight - 56;
      } else {
        dX = 600;
        dY = 680;
      }
    }
    initialDX = dX;
    initialDY = dY;

    try {
      (e.currentTarget as HTMLElement).setPointerCapture(e.pointerId);
    } catch {}

    onstimulus?.(
      { x: cX ?? (typeof window !== 'undefined' ? window.innerWidth * 0.5 : 600), y: cY ?? 360, pressure: 0.2 },
      { x: dX, y: dY, pressure: 0.9 }
    );
  }

  function handleMoveD(e: PointerEvent) {
    if (!isDraggingD) return;
    const dx = e.clientX - dragStartDX;
    const dy = e.clientY - dragStartDY;
    dragDistD = Math.hypot(dx, dy);

    const pad = 32;
    const w = typeof window !== 'undefined' ? window.innerWidth : 1200;
    const h = typeof window !== 'undefined' ? window.innerHeight : 800;

    dX = Math.max(pad, Math.min(w - pad, initialDX + dx));
    dY = Math.max(pad, Math.min(h - pad, initialDY + dy));

    onstimulus?.(
      { x: cX ?? (w * 0.5), y: cY ?? (h * 0.44), pressure: 0.2 },
      { x: dX, y: dY, pressure: 0.6 }
    );
  }

  function handleUpD(e: PointerEvent) {
    if (!isDraggingD) return;
    isDraggingD = false;

    try {
      (e.currentTarget as HTMLElement).releasePointerCapture(e.pointerId);
    } catch {}

    if (dragDistD < 6) {
      onexpanddockbar?.();
    }
  }

  // reset custom drag coordinates when expanding
  $effect(() => {
    if (!controllerActive) {
      cX = null;
      cY = null;
    }
  });

  $effect(() => {
    if (!dockbarActive) {
      dX = null;
      dY = null;
    }
  });
</script>

<div
  class="zen-droplets-layer"
  style="
    --accent: {currentTheme.accent};
    --accent-glow: {currentTheme.glow};
    --rim: {currentTheme.rim};
  "
>
  <!-- =========================================================================
       FORM 1: CONTROLLER RAINDROP
       upright, simple, realistic raindrop sitting peacefully in the stage center
       (pointed apex at top, rounded bulbous base at bottom)
       ========================================================================= -->
  {#if controllerActive}
    <div
      class="still-raindrop controller-raindrop"
      class:is-custom-pos={cX !== null && cY !== null}
      style={cX !== null && cY !== null ? `transform: translate3d(${cX}px, ${cY}px, 0) translate(-50%, -50%);` : ''}
      role="button"
      tabindex="0"
      aria-label="controller raindrop. click to restore controller, drag to nudge"
      onpointerdown={handleDownC}
      onpointermove={handleMoveC}
      onpointerup={handleUpC}
      onpointercancel={handleUpC}
    >
      <svg
        class="raindrop-svg"
        viewBox="0 0 36 48"
        fill="none"
        xmlns="http://www.w3.org/2000/svg"
      >
        <defs>
          <radialGradient
            id="controllerRaindropGrad"
            cx="35%"
            cy="36%"
            r="64%"
            fx="32%"
            fy="32%"
          >
            <stop offset="0%" stop-color="#ffffff" stop-opacity="0.96" />
            <stop offset="28%" stop-color="#ffffff" stop-opacity="0.52" />
            <stop offset="65%" stop-color="var(--accent-glow)" stop-opacity="0.68" />
            <stop offset="90%" stop-color="var(--accent)" stop-opacity="0.9" />
            <stop offset="100%" stop-color="var(--accent)" stop-opacity="1" />
          </radialGradient>

          <filter id="raindropShadow" x="-25%" y="-20%" width="150%" height="150%">
            <feDropShadow dx="0" dy="5" stdDeviation="6" flood-color="rgba(0,0,0,0.14)" />
            <feDropShadow dx="0" dy="1.5" stdDeviation="3" flood-color="var(--accent-glow)" />
          </filter>
        </defs>

        <!-- upright clean realistic raindrop path:
             pointed top apex at (18, 3), curving gently out down to rounded base at (18, 45) -->
        <path
          class="water-silhouette"
          d="M 18 3 C 21 7, 33 20, 33 30 C 33 39.5, 26.5 45, 18 45 C 9.5 45, 3 39.5, 3 30 C 3 20, 15 7, 18 3 Z"
          fill="url(#controllerRaindropGrad)"
          stroke="var(--rim)"
          stroke-width="1.15"
          filter="url(#raindropShadow)"
        />

        <!-- sunlight specular gloss crescent reflection along upper left curved flank -->
        <path
          class="water-specular"
          d="M 12 11 C 10 17, 9 24, 10 30 C 9 24, 11 17, 14 11 Z"
          fill="#ffffff"
          opacity="0.92"
        />
        <circle cx="13" cy="14" r="1.4" fill="#ffffff" opacity="0.95" />

        <!-- bottom caustic light meniscus pool -->
        <path
          d="M 11 41 C 14 43.2, 22 43.2, 25 41 C 21 42.2, 15 42.2, 11 41 Z"
          fill="#ffffff"
          opacity="0.48"
        />

        <!-- tiny subtle core monad centered in lower bulb -->
        <circle cx="18" cy="30" r="2.2" fill="currentColor" fill-opacity="0.25" color="var(--accent)" />
      </svg>

      <!-- micro hover cue -->
      <div class="raindrop-hover-cue">
        <span class="cue-arrow">⤓</span>
        <span class="cue-label">controller</span>
      </div>
    </div>
  {/if}

  <!-- =========================================================================
       FORM 2: DOCKBAR DEWDROP
       simple, clean, realistic spherical water bead sitting peacefully at bottom center
       ========================================================================= -->
  {#if dockbarActive}
    <div
      class="still-raindrop dockbar-dewdrop"
      class:is-custom-pos={dX !== null && dY !== null}
      style={dX !== null && dY !== null ? `transform: translate3d(${dX}px, ${dY}px, 0) translate(-50%, -50%);` : ''}
      role="button"
      tabindex="0"
      aria-label="dockbar dewdrop. click to restore dockbar, drag to nudge"
      onpointerdown={handleDownD}
      onpointermove={handleMoveD}
      onpointerup={handleUpD}
      onpointercancel={handleUpD}
    >
      <svg
        class="dewdrop-svg"
        viewBox="0 0 36 36"
        fill="none"
        xmlns="http://www.w3.org/2000/svg"
      >
        <defs>
          <radialGradient
            id="dockDewdropGrad"
            cx="34%"
            cy="32%"
            r="68%"
            fx="30%"
            fy="28%"
          >
            <stop offset="0%" stop-color="#ffffff" stop-opacity="0.96" />
            <stop offset="30%" stop-color="#ffffff" stop-opacity="0.5" />
            <stop offset="68%" stop-color="rgba(200, 220, 240, 0.45)" />
            <stop offset="92%" stop-color="rgba(160, 185, 210, 0.7)" />
            <stop offset="100%" stop-color="rgba(140, 170, 200, 0.85)" />
          </radialGradient>

          <filter id="dewdropShadow" x="-25%" y="-20%" width="150%" height="150%">
            <feDropShadow dx="0" dy="4" stdDeviation="5" flood-color="rgba(0,0,0,0.12)" />
            <feDropShadow dx="0" dy="1" stdDeviation="2" flood-color="rgba(180,210,240,0.3)" />
          </filter>
        </defs>

        <!-- clean spherical dewdrop water bead -->
        <circle
          cx="18"
          cy="18"
          r="13"
          fill="url(#dockDewdropGrad)"
          stroke="rgba(255, 255, 255, 0.82)"
          stroke-width="1.15"
          filter="url(#dewdropShadow)"
        />

        <!-- specular glint crescent -->
        <path
          d="M 11 11 C 13 8.5, 19 8.5, 22 10.5 C 18 9.5, 13 9.5, 11 11 Z"
          fill="#ffffff"
          opacity="0.92"
        />
        <circle cx="12" cy="13" r="1.3" fill="#ffffff" opacity="0.95" />

        <!-- subtle 4-dot micro matrix inside representing workbench dock -->
        <circle cx="15.5" cy="15.5" r="1.1" fill="#475569" fill-opacity="0.45" />
        <circle cx="20.5" cy="15.5" r="1.1" fill="#475569" fill-opacity="0.45" />
        <circle cx="15.5" cy="20.5" r="1.1" fill="#475569" fill-opacity="0.45" />
        <circle cx="20.5" cy="20.5" r="1.1" fill="#475569" fill-opacity="0.45" />
      </svg>

      <!-- micro hover cue -->
      <div class="raindrop-hover-cue">
        <span class="cue-arrow">⤓</span>
        <span class="cue-label">dockbar</span>
      </div>
    </div>
  {/if}
</div>

<style>
  .zen-droplets-layer {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 999;
  }

  /* still, peaceful raindrop container */
  .still-raindrop {
    position: absolute;
    pointer-events: auto;
    cursor: pointer;
    user-select: none;
    touch-action: none;
    outline: none;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    transition: filter 0.25s ease, transform 0.2s ease;
  }

  .still-raindrop:hover {
    filter: brightness(1.1) drop-shadow(0 0 10px var(--accent-glow));
    transform: scale(1.05);
  }

  .still-raindrop:active {
    transform: scale(0.96);
  }

  /* -------------------------------------------------------------------------
     controller raindrop: sits still right in the center of the stage
     ------------------------------------------------------------------------- */
  .controller-raindrop:not(.is-custom-pos) {
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
  }

  .controller-raindrop {
    width: 44px;
    height: 56px;
  }

  .raindrop-svg {
    width: 36px;
    height: 48px;
    overflow: visible;
  }

  /* -------------------------------------------------------------------------
     dockbar dewdrop: sits still at the bottom center where the dockbar rests
     ------------------------------------------------------------------------- */
  .dockbar-dewdrop:not(.is-custom-pos) {
    bottom: max(22px, env(safe-area-inset-bottom, 22px));
    left: 50%;
    transform: translateX(-50%);
  }

  .dockbar-dewdrop {
    width: 42px;
    height: 42px;
  }

  .dewdrop-svg {
    width: 34px;
    height: 34px;
    overflow: visible;
  }

  /* micro hover cue: quiet, minimal, strictly lowercase */
  .raindrop-hover-cue {
    position: absolute;
    top: calc(100% + 4px);
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    align-items: center;
    gap: 4px;
    padding: 2px 7px;
    background: rgba(24, 28, 32, 0.85);
    border: 1px solid rgba(255, 255, 255, 0.16);
    border-radius: 12px;
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
    color: #f1f5f9;
    font-size: 9px;
    font-weight: 500;
    letter-spacing: 0.04em;
    white-space: nowrap;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.2s ease, transform 0.2s ease;
  }

  .still-raindrop:hover .raindrop-hover-cue {
    opacity: 0.9;
    transform: translateX(-50%) translateY(2px);
  }

  .cue-arrow {
    font-size: 8px;
    color: var(--accent);
  }

  .cue-label {
    text-transform: lowercase;
  }
</style>
