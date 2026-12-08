<script lang="ts">
  import { onMount } from 'svelte';
  import TeleBar, { type ThemeVariant, type ControlState } from './lib/TeleBar.svelte';
  import SteeredSystem from './lib/SteeredSystem.svelte';
  import LiquidDroplet from './lib/LiquidDroplet.svelte';
  import OceanSketch, { type Vessel } from './lib/OceanSketch.svelte';
  import ReefBackdrop from './lib/ReefBackdrop.svelte';
  import ReefParticles from './lib/ReefParticles.svelte';

  // 7 Formware specifications matching the reference screenshot
  interface FormwareItem {
    id: string;
    theme: ThemeVariant;
    hasDarkAccentCap: boolean;
    state: ControlState;
  }

  const items: FormwareItem[] = $state([
    {
      id: 'strip-1',
      theme: 'platinum',
      hasDarkAccentCap: true,
      state: { sliderValue: 0.35, centerActive: false, smallStep: 1, rectPressure: 0, rightActive: false, leftActive: false }
    },
    {
      id: 'strip-2',
      theme: 'ivory',
      hasDarkAccentCap: false,
      state: { sliderValue: 0.5, centerActive: false, smallStep: 0, rectPressure: 0, rightActive: false, leftActive: false }
    },
    {
      id: 'strip-3',
      theme: 'coral',
      hasDarkAccentCap: false,
      state: { sliderValue: 0.65, centerActive: true, smallStep: 2, rectPressure: 0, rightActive: false, leftActive: false }
    },
    {
      id: 'strip-4',
      theme: 'sky',
      hasDarkAccentCap: false,
      state: { sliderValue: 0.2, centerActive: false, smallStep: 1, rectPressure: 0, rightActive: false, leftActive: false }
    },
    {
      id: 'strip-5',
      theme: 'sage',
      hasDarkAccentCap: false,
      state: { sliderValue: 0.4, centerActive: false, smallStep: 0, rectPressure: 0, rightActive: false, leftActive: false }
    },
    {
      id: 'strip-6',
      theme: 'terracotta',
      hasDarkAccentCap: false,
      state: { sliderValue: 0.75, centerActive: true, smallStep: 2, rectPressure: 0, rightActive: true, leftActive: false }
    },
    {
      id: 'strip-7',
      theme: 'frost',
      hasDarkAccentCap: false,
      state: { sliderValue: 0.3, centerActive: false, smallStep: 1, rectPressure: 0, rightActive: false, leftActive: false }
    }
  ]);

  // View Layout Modes:
  // - 'solo': Decoupled single dock system workbench (test individual dock in isolation)
  // - 'array': All 7 strips standing side-by-side (scaled to fit window, matching screenshot)
  // - 'carousel': Glide / swipe through individual strips with fluid magnetic centering
  // - 'cascade': Dustin Yellin 3D laminated glass temporal cascade
  // - 'monolith': Concentric 3D optical glass block
  type ViewMode = 'solo' | 'array' | 'carousel' | 'cascade' | 'monolith';
  type Orientation = 'vertical' | 'horizontal';

  let viewMode = $state<ViewMode>('array');
  let orientation = $state<Orientation>('vertical');
  let decomposed = $state<boolean>(false);
  let showSteeredSystem = $state<boolean>(true);

  // Backdrop representation: the same controller state drawn as a vibrational
  // swarm, as ink-wash water, or as a crossfade between the two.
  type Backdrop = 'vibration' | 'blend' | 'water' | 'reef';
  const backdropTargets: Record<Backdrop, number> = { vibration: 0, blend: 0.5, water: 1, reef: 1 };
  const backdropOrder: Backdrop[] = ['vibration', 'blend', 'water', 'reef'];
  let backdrop = $state<Backdrop>('vibration');
  let backdropMix = $state<number>(0);
  let reefError = $state(false);
  let reefShaderError = $state('');

  // Experience interface the remote is addressing. 'dry' carries only the vibration pattern.
  const vessels: Vessel[] = ['open', 'tank', 'tub', 'suit', 'dry'];
  let vessel = $state<Vessel>('open');

  $effect(() => {
    const target = backdropTargets[backdrop];
    let raf = 0;
    const step = () => {
      const delta = target - backdropMix;
      if (Math.abs(delta) < 0.005) {
        backdropMix = target;
        return;
      }
      backdropMix += delta * 0.08;
      raf = requestAnimationFrame(step);
    };
    raf = requestAnimationFrame(step);
    return () => cancelAnimationFrame(raf);
  });

  function cycleBackdrop() {
    backdrop = backdropOrder[(backdropOrder.indexOf(backdrop) + 1) % backdropOrder.length];
  }

  function selectVessel(next: Vessel) {
    vessel = next;
    if (backdrop === 'vibration') backdrop = 'water';
  }

  function cycleVessel() {
    selectVessel(vessels[(vessels.indexOf(vessel) + 1) % vessels.length]);
  }

  // Decoupled Droplet Modes: Controller and Dockbar can independently condense into quiet raindrops
  let isControllerMinimized = $state<boolean>(false);
  let isDockbarMinimized = $state<boolean>(false);
  let droplet1X = $state<number | undefined>(undefined);
  let droplet1Y = $state<number | undefined>(undefined);
  let droplet1Pressure = $state<number>(0);

  let droplet2X = $state<number | undefined>(undefined);
  let droplet2Y = $state<number | undefined>(undefined);
  let droplet2Pressure = $state<number>(0);

  function toggleControllerMin() {
    isControllerMinimized = !isControllerMinimized;
  }

  function toggleDockbarMin() {
    isDockbarMinimized = !isDockbarMinimized;
  }

  function restoreAllForms() {
    isControllerMinimized = false;
    isDockbarMinimized = false;
  }

  function handleDropletStimulus(
    d1: { x: number; y: number; pressure: number },
    d2: { x: number; y: number; pressure: number }
  ) {
    droplet1X = d1.x;
    droplet1Y = d1.y;
    droplet1Pressure = d1.pressure;
    droplet2X = d2.x;
    droplet2Y = d2.y;
    droplet2Pressure = d2.pressure;
  }

  onMount(() => {
    if (typeof window !== 'undefined') {
      const params = new URLSearchParams(window.location.search);
      const bg = params.get('bg') as Backdrop | null;
      const validBg = bg !== null && backdropOrder.includes(bg);
      if (bg && validBg) {
        backdrop = bg;
        backdropMix = backdropTargets[bg];
      }
      const vs = params.get('vessel') as Vessel | null;
      if (vs && vessels.includes(vs)) {
        vessel = vs;
        if (!validBg && vs !== 'open') {
          backdrop = 'water';
          backdropMix = backdropTargets.water;
        }
      }
      if (params.get('dark') === 'false') env = 'studio';
      const vw = params.get('view') as ViewMode | null;
      if (vw && ['solo', 'array', 'carousel', 'cascade', 'monolith'].includes(vw)) viewMode = vw;
      if (params.get('zen') === 'true') {
        isControllerMinimized = true;
        isDockbarMinimized = true;
      } else if (params.get('droplet') === 'true' || params.get('mode') === 'droplet') {
        isControllerMinimized = true;
      } else if (params.get('dock') === 'droplet') {
        isDockbarMinimized = true;
      }
    }
  });

  let env = $state<'studio' | 'neutral' | 'subdued' | 'dark'>('dark');
  let dockExpanded = $state<boolean>(false);
  let materialMode = $state<'soft-matte' | 'laminated'>('soft-matte');
  // 'fill' fits the remote to the viewport; numbers are fixed multipliers.
  let userScale = $state<number | 'fill'>('fill');

  // Dynamic Viewport tracking for mobile auto-fit
  let windowWidth = $state<number>(typeof window !== 'undefined' ? window.innerWidth : 1200);
  let windowHeight = $state<number>(typeof window !== 'undefined' ? window.innerHeight : 800);

  // Responsive Fit Scale:
  // Dynamically computes optimal scale so the 598px hardware chassis and its controls
  // fit flawlessly on any mobile phone screen (horizontal or vertical) without cutting off.
  let responsiveScale = $derived.by(() => {
    const isMobile = windowWidth < 768;
    const availW = Math.max(260, windowWidth - (isMobile ? 24 : 56));
    const availH = Math.max(300, windowHeight - (isMobile ? 86 : 130));
    const fitLimit = (orientation === 'horizontal' ? availW : availH) / 604;

    if (userScale === 'fill') {
      const cap = orientation === 'horizontal' && viewMode === 'array' ? 1.2 : 2;
      const depthRoom = viewMode === 'cascade' || viewMode === 'monolith' ? 0.88 : 1;
      return Math.max(0.44, Math.min(cap, fitLimit * depthRoom));
    }
    if (fitLimit < 0.85) {
      return Math.max(0.44, userScale * (fitLimit / 0.85));
    }
    return Math.min(1.6, userScale);
  });

  // Active strip index for Carousel mode and steered output
  let activeIndex = $state<number>(3); // Sky by default
  let activeItem = $derived(items[activeIndex]);

  // Component selected for inspection / solo testing
  // Same accents as LiquidDroplet so the dock glyph matches the droplet body.
  const dropAccents: Record<string, string> = {
    platinum: '#c44d3b', ivory: '#b4966e', coral: '#f4a261', sky: '#38bdf8',
    sage: '#6e8e86', terracotta: '#e07a5f', frost: '#0ea5e9'
  };
  let dropAccent = $derived(dropAccents[activeItem.theme] ?? '#38bdf8');
  let selectedComponent = $state<string | null>(null);

  // Depth separation for 3D modes
  let depthSpread = $state<number>(1);

  // 3D Parallax Tilt
  let tiltX = $state<number>(0);
  let tiltY = $state<number>(0);

  function handlePointerMove(e: PointerEvent) {
    if (viewMode === 'array' || viewMode === 'carousel') return;
    const { innerWidth, innerHeight } = window;
    const xRatio = (e.clientX / innerWidth) - 0.5;
    const yRatio = (e.clientY / innerHeight) - 0.5;
    tiltX = -yRatio * 18;
    tiltY = xRatio * 22;
  }

  function handlePointerLeave() {
    tiltX = 0;
    tiltY = 0;
  }

  // Carousel Glide Navigation
  function glidePrev() {
    if (activeIndex > 0) activeIndex--;
  }

  function glideNext() {
    if (activeIndex < items.length - 1) activeIndex++;
  }

  // Wheel / Trackpad horizontal swipe handler in carousel mode
  let wheelTimeout: number;
  function handleWheel(e: WheelEvent) {
    if (viewMode !== 'carousel') return;
    if (Math.abs(e.deltaX) > 25 || Math.abs(e.deltaY) > 25) {
      clearTimeout(wheelTimeout);
      wheelTimeout = window.setTimeout(() => {
        if (e.deltaX > 20 || e.deltaY > 20) glideNext();
        else if (e.deltaX < -20 || e.deltaY < -20) glidePrev();
      }, 40);
    }
  }

  // Mobile Touch Swipe Handling
  let touchStartX = 0;
  let touchStartY = 0;
  let touchStartTime = 0;

  function handleTouchStart(e: TouchEvent) {
    if (e.touches.length === 1) {
      touchStartX = e.touches[0].clientX;
      touchStartY = e.touches[0].clientY;
      touchStartTime = Date.now();
    }
  }

  let lastTapTime = 0;

  function handleTouchEnd(e: TouchEvent) {
    if (e.changedTouches.length === 1) {
      const deltaX = e.changedTouches[0].clientX - touchStartX;
      const deltaY = e.changedTouches[0].clientY - touchStartY;
      const deltaTime = Date.now() - touchStartTime;

      // Double-tap gesture: seamless toggle between dock and droplet on mobile
      if (Math.hypot(deltaX, deltaY) < 16 && deltaTime < 280) {
        const now = Date.now();
        if (now - lastTapTime < 340) {
          if (isControllerMinimized || isDockbarMinimized) {
            restoreAllForms();
          } else {
            isControllerMinimized = true;
          }
          lastTapTime = 0;
          return;
        }
        lastTapTime = now;
      }

      // Detect deliberate horizontal swipe
      if (Math.abs(deltaX) > 42 && Math.abs(deltaX) > Math.abs(deltaY) * 1.3 && deltaTime < 500) {
        if (viewMode === 'carousel' || viewMode === 'solo') {
          if (deltaX < 0) {
            glideNext();
          } else {
            glidePrev();
          }
        }
      }
    }
  }

  // Keyboard navigation
  function handleKeydown(e: KeyboardEvent) {
    if (e.key === 'ArrowLeft' || e.key === 'ArrowUp') {
      e.preventDefault();
      glidePrev();
    } else if (e.key === 'ArrowRight' || e.key === 'ArrowDown') {
      e.preventDefault();
      glideNext();
    } else if (e.key === 'c' || e.key === 'C' || e.key === 'd' || e.key === 'D') {
      e.preventDefault();
      toggleControllerMin();
    } else if (e.key === 'z' || e.key === 'Z' || e.key === 'b' || e.key === 'B') {
      e.preventDefault();
      toggleDockbarMin();
    } else if (e.key === 'e' || e.key === 'E') {
      e.preventDefault();
      dockExpanded = !dockExpanded;
    } else if (e.key === 'k' || e.key === 'K') {
      e.preventDefault();
      env = env === 'dark' ? 'studio' : 'dark';
    } else if (e.key === 'w' || e.key === 'W') {
      e.preventDefault();
      cycleBackdrop();
    } else if (e.key === 'v' || e.key === 'V') {
      e.preventDefault();
      cycleVessel();
    } else if (e.key === 'Escape' && (isControllerMinimized || isDockbarMinimized)) {
      e.preventDefault();
      restoreAllForms();
    }
  }
</script>

<svelte:window
  bind:innerWidth={windowWidth}
  bind:innerHeight={windowHeight}
  onpointermove={handlePointerMove}
  onpointerleave={handlePointerLeave}
  onkeydown={handleKeydown}
/>

<main
  class="viewport env-{env} orient-{orientation}"
  class:zen-mode={isControllerMinimized && isDockbarMinimized}
  onwheel={handleWheel}
  ontouchstart={handleTouchStart}
  ontouchend={handleTouchEnd}
>
  <!-- Non-disruptive Ambient Resonant Steered Canvas Background -->
  {#if backdrop === 'reef'}
    <div class="ambient-ocean-backdrop" style:opacity={backdropMix} aria-hidden="true">
      <ReefBackdrop
        sliderValue={activeItem.state.sliderValue}
        harmonicStep={activeItem.state.smallStep}
        impulsePressure={activeItem.state.rectPressure}
        topologyActive={activeItem.state.centerActive}
        onerror={() => (reefError = true)}
        onload={() => (reefError = false)}
      />
      <ReefParticles
        sliderValue={activeItem.state.sliderValue}
        impulsePressure={activeItem.state.rectPressure}
        topologyActive={activeItem.state.centerActive}
        onready={() => (reefShaderError = '')}
        onerror={(message) => (reefShaderError = message)}
      />
    </div>
  {:else if backdropMix > 0.01}
    <div class="ambient-ocean-backdrop" style:opacity={backdropMix} aria-hidden="true">
      <OceanSketch
        {vessel}
        dark={env === 'dark'}
        sliderValue={activeItem.state.sliderValue}
        harmonicStep={activeItem.state.smallStep}
        impulsePressure={activeItem.state.rectPressure}
        resonanceLatched={activeItem.state.rightActive}
        topologyActive={activeItem.state.centerActive}
      />
    </div>
  {/if}
  {#if backdrop === 'reef'}
    {#if reefError}
      <div class="reef-error" role="status">Reef image unavailable. Try another backdrop.</div>
    {:else if reefShaderError}
      <div class="reef-error" role="status">Reef particles unavailable: {reefShaderError}. The reef remains visible.</div>
    {/if}
  {/if}
  {#if showSteeredSystem && backdropMix < 0.99}
    <div class="ambient-steered-backdrop" style:opacity={0.85 * (1 - backdropMix)} aria-hidden="true">
      <SteeredSystem
        theme={activeItem.theme}
        sliderValue={activeItem.state.sliderValue}
        topologyActive={activeItem.state.centerActive}
        harmonicStep={activeItem.state.smallStep}
        impulsePressure={activeItem.state.rectPressure}
        resonanceLatched={activeItem.state.rightActive}
        dropletActive={isControllerMinimized || isDockbarMinimized}
        {droplet1X}
        {droplet1Y}
        {droplet1Pressure}
        {droplet2X}
        {droplet2Y}
        {droplet2Pressure}
      />
    </div>
  {/if}

  <!-- Viewport Stage -->
  <div class="canvas-stage" class:is-minimized={isControllerMinimized}>
    <!-- =====================================================================
         MODE 0: SOLO DECOUPLED DOCK (Workbench for testing a single dock system)
         ===================================================================== -->
    {#if viewMode === 'solo'}
      <div
        class="solo-dock-stage orient-{orientation}"
        style:--bar-scale={responsiveScale}
      >
        <div class="solo-dock-wrapper">
          <TeleBar
            theme={activeItem.theme}
            material={materialMode}
            orientation={orientation}
            scale={responsiveScale * 1.02}
            hasDarkAccentCap={activeItem.hasDarkAccentCap}
            {decomposed}
            activeComponent={selectedComponent}
            bind:sliderValue={activeItem.state.sliderValue}
            bind:centerActive={activeItem.state.centerActive}
            bind:smallStep={activeItem.state.smallStep}
            bind:rectPressure={activeItem.state.rectPressure}
            bind:rightActive={activeItem.state.rightActive}
            onselectcomponent={(comp) => {
              selectedComponent = comp;
            }}
          />
        </div>
      </div>

    <!-- =====================================================================
         MODE 1: ARRAY VIEW (All 7 Formware strips standing side-by-side)
         ===================================================================== -->
    {:else if viewMode === 'array'}
      <div
        class="formware-array orient-{orientation}"
        style:--bar-scale={responsiveScale}
      >
        {#each items as item, idx (item.id)}
          <div
            class="array-strip-slot"
            class:is-active={idx === activeIndex}
            onclick={(e) => {
              activeIndex = idx;
              // Clicks on the shell open solo; clicks on a control just operate it.
              if (!(e.target as HTMLElement).closest('.hardware-control')) viewMode = 'solo';
            }}
            ondblclick={() => { activeIndex = idx; viewMode = 'solo'; }}
            onkeydown={(e) => { if (e.key === 'Enter' || e.key === ' ') { activeIndex = idx; viewMode = 'solo'; } }}
            title="Select"
            role="button"
            tabindex="0"
          >
            <TeleBar
              theme={item.theme}
              material={materialMode}
              orientation={orientation}
              scale={responsiveScale}
              hasDarkAccentCap={item.hasDarkAccentCap}
              {decomposed}
              activeComponent={idx === activeIndex ? selectedComponent : null}
              bind:sliderValue={item.state.sliderValue}
              bind:centerActive={item.state.centerActive}
              bind:smallStep={item.state.smallStep}
              bind:rectPressure={item.state.rectPressure}
              bind:rightActive={item.state.rightActive}
              onselectcomponent={(comp) => {
                activeIndex = idx;
                selectedComponent = comp;
              }}
            />
          </div>
        {/each}
      </div>

    <!-- =====================================================================
         MODE 2: CAROUSEL / GLIDE VIEW (Smooth horizontal swipe through strips)
         ===================================================================== -->
    {:else if viewMode === 'carousel'}
      <div
        class="formware-carousel orient-{orientation}"
        style:--bar-scale={responsiveScale}
        style:--active-index={activeIndex}
      >
        <div class="carousel-track">
          {#each items as item, idx (item.id)}
            {@const offset = idx - activeIndex}
            <div
              class="carousel-slide"
              class:current={offset === 0}
              class:adjacent={Math.abs(offset) === 1}
              style:--slide-offset={offset}
              style:--abs-offset={Math.abs(offset)}
            >
              <TeleBar
                theme={item.theme}
                material={materialMode}
                orientation={orientation}
                scale={responsiveScale * (offset === 0 ? 1.02 : 0.92)}
                glass={false}
                opacity={1}
                hasDarkAccentCap={item.hasDarkAccentCap}
                {decomposed}
                activeComponent={offset === 0 ? selectedComponent : null}
                bind:sliderValue={item.state.sliderValue}
                bind:centerActive={item.state.centerActive}
                bind:smallStep={item.state.smallStep}
                bind:rectPressure={item.state.rectPressure}
                bind:rightActive={item.state.rightActive}
                onselectcomponent={(comp) => {
                  activeIndex = idx;
                  selectedComponent = comp;
                }}
              />
            </div>
          {/each}
        </div>
      </div>

    <!-- =====================================================================
         MODE 3 & 4: 3D DUSTIN YELLIN TEMPORAL CASCADE & MONOLITH STACK
         ===================================================================== -->
    {:else}
      <div
        class="temporal-stage mode-{viewMode} orient-{orientation}"
        class:is-decomposed={decomposed}
        style:--bar-scale={responsiveScale}
        style:--depth-mult={depthSpread}
        style:--tilt-x="{tiltX}deg"
        style:--tilt-y="{tiltY}deg"
      >
        {#each items as item, idx (item.id)}
          <div
            class="glass-layer"
            class:dock-focused={idx === activeIndex}
            style:--layer-index={idx}
            style:--z-depth={idx === activeIndex ? '48px' : `calc(${idx * -32}px * var(--depth-mult, 1))`}
            style:--time-y="calc({idx * -12}px * var(--depth-mult, 1))"
            style:--time-x="calc({idx * 6}px * var(--depth-mult, 1))"
          >
            <div class="glass-sheet-housing">
              <TeleBar
                theme={item.theme}
                material={materialMode}
                orientation={orientation}
                glass={false}
                opacity={1}
                hasDarkAccentCap={item.hasDarkAccentCap}
                scale={responsiveScale}
                {decomposed}
                activeComponent={idx === activeIndex ? selectedComponent : null}
                bind:sliderValue={item.state.sliderValue}
                bind:centerActive={item.state.centerActive}
                bind:smallStep={item.state.smallStep}
                bind:rectPressure={item.state.rectPressure}
                bind:rightActive={item.state.rightActive}
                onselectcomponent={(comp) => {
                  activeIndex = idx;
                  selectedComponent = comp;
                }}
              />
            </div>
          </div>
        {/each}
      </div>
    {/if}
  </div>

  <!-- Living Liquid Droplet Entities (Decoupled: Upright Raindrop & Spherical Dewdrop Sitting Still) -->
  <LiquidDroplet
    theme={activeItem.theme}
    controllerActive={isControllerMinimized}
    dockbarActive={isDockbarMinimized}
    onexpandcontroller={() => (isControllerMinimized = false)}
    onexpanddockbar={() => (isDockbarMinimized = false)}
    onstimulus={handleDropletStimulus}
  />

  <!-- Ultra-subtle minimal dock (Pure geometric forms, zero text clutter) -->
  <nav class="subtle-dock" class:is-minimized={isDockbarMinimized} style:--drop-accent={dropAccent} aria-label="workbench">
    <!-- Environment switcher dots -->
    <div class="dock-cluster" aria-label="Lighting">
      <button
        type="button"
        class="dock-dot dot-studio"
        class:selected={env === 'studio'}
        onclick={() => (env = 'studio')}
        title="Studio"
        aria-label="Studio"
      ></button>
      <button
        type="button"
        class="dock-dot dot-neutral"
        class:selected={env === 'neutral'}
        onclick={() => (env = 'neutral')}
        title="Neutral"
        aria-label="Neutral"
      ></button>
      <button
        type="button"
        class="dock-dot dot-subdued"
        class:selected={env === 'subdued'}
        onclick={() => (env = 'subdued')}
        title="Subdued"
        aria-label="Subdued"
      ></button>
      <button
        type="button"
        class="dock-dot dot-dark"
        class:selected={env === 'dark'}
        onclick={() => (env = 'dark')}
        title="Dark [k]"
        aria-label="Dark"
      ></button>
    </div>

    <div class="dock-extra" class:open={dockExpanded}>
    <div class="dock-divider"></div>

    <!-- Scale geometric toggles (Auto-fit friendly) -->
    <div class="dock-cluster" aria-label="Scale">
      <button
        type="button"
        class="scale-pill"
        class:selected={userScale === 'fill'}
        onclick={() => (userScale = 'fill')}
        title="Fill"
        aria-label="Fill"
      >
        <span class="scale-bar bar-4"></span>
      </button>
      <button
        type="button"
        class="scale-pill"
        class:selected={userScale === 0.72}
        onclick={() => (userScale = 0.72)}
        title="Fit"
        aria-label="Fit"
      >
        <span class="scale-bar bar-1"></span>
      </button>
      <button
        type="button"
        class="scale-pill"
        class:selected={userScale === 0.85}
        onclick={() => (userScale = 0.85)}
        title="Default"
        aria-label="Default"
      >
        <span class="scale-bar bar-2"></span>
      </button>
      <button
        type="button"
        class="scale-pill"
        class:selected={userScale === 1.0}
        onclick={() => (userScale = 1.0)}
        title="1:1"
        aria-label="1:1"
      >
        <span class="scale-bar bar-3"></span>
      </button>
    </div>

    <div class="dock-divider"></div>

    <!-- View & Stacking Mode Toggles (Pure geometric glyphs) -->
    <div class="dock-cluster" aria-label="Modes">
      <!-- Mode 0: Solo Decoupled Dock (Single Unit Workbench) -->
      <button
        type="button"
        class="layout-glyph-btn"
        class:selected={viewMode === 'solo'}
        onclick={() => (viewMode = 'solo')}
        title="Solo"
        aria-label="Solo"
      >
        <div class="glyph-solo">
          <span class="solo-bar"></span>
        </div>
      </button>

      <!-- Mode 1: Array view (All 7 strips side-by-side as in screenshot) -->
      <button
        type="button"
        class="layout-glyph-btn"
        class:selected={viewMode === 'array'}
        onclick={() => (viewMode = 'array')}
        title="Array"
        aria-label="Array"
      >
        <div class="glyph-array">
          <span></span><span></span><span></span><span></span><span></span>
        </div>
      </button>

      <!-- Mode 2: Glide Carousel (Swipe / glide through formware) -->
      <button
        type="button"
        class="layout-glyph-btn"
        class:selected={viewMode === 'carousel'}
        onclick={() => (viewMode = 'carousel')}
        title="Carousel"
        aria-label="Carousel"
      >
        <div class="glyph-carousel">
          <span class="c-prev"></span>
          <span class="c-curr"></span>
          <span class="c-next"></span>
        </div>
      </button>

      <!-- Mode 3: Time Cascade (Dustin Yellin 3D Temporal Cascade) -->
      <button
        type="button"
        class="layout-glyph-btn"
        class:selected={viewMode === 'cascade'}
        onclick={() => (viewMode = 'cascade')}
        title="Cascade"
        aria-label="Cascade"
      >
        <div class="glyph-cascade">
          <span class="step-1"></span>
          <span class="step-2"></span>
          <span class="step-3"></span>
        </div>
      </button>

      <!-- Mode 4: Monolith Stack (Concentric optical glass block) -->
      <button
        type="button"
        class="layout-glyph-btn"
        class:selected={viewMode === 'monolith'}
        onclick={() => (viewMode = 'monolith')}
        title="Monolith"
        aria-label="Monolith"
      >
        <div class="glyph-monolith">
          <div class="block-rim"></div>
          <div class="block-core"></div>
        </div>
      </button>
    </div>
    </div>

    <div class="dock-divider"></div>

    <!-- Backdrop representation: vibrational swarm <-> water. Collapsed, one button cycles. -->
    <div class="dock-cluster" aria-label="Backdrop">
      {#each backdropOrder as b}
        <button
          type="button"
          class="action-glyph-btn"
          class:active={backdrop === b}
          class:collapsed-hidden={!dockExpanded && backdrop !== b}
          onclick={() => (dockExpanded ? (backdrop = b) : cycleBackdrop())}
          title="{b} [w]"
          aria-label={b}
        >
          <svg viewBox="0 0 16 16" width="14" height="14" fill="none" stroke="currentColor" stroke-width="1.3" stroke-linecap="round">
            {#if b === 'vibration'}
              <circle cx="8" cy="8" r="1.2" fill="currentColor" stroke="none" />
              <circle cx="8" cy="8" r="3.6" stroke-dasharray="1.2 2" />
              <circle cx="8" cy="8" r="6" stroke-dasharray="1 3" />
            {:else if b === 'water'}
              <path d="M2 5.5C4 3.5 6 7.5 8 5.5C10 3.5 12 7.5 14 5.5" />
              <path d="M2 10.5C4 8.5 6 12.5 8 10.5C10 8.5 12 12.5 14 10.5" />
            {:else if b === 'blend'}
              <path d="M2 8C4 6 6 10 8 8" />
              <circle cx="11.5" cy="8" r="1" fill="currentColor" stroke="none" />
              <circle cx="14" cy="8" r="0.7" fill="currentColor" stroke="none" />
            {:else}
              <path d="M8 13V4M8 9L5 6M8 8l3-3M4 13h8" stroke-linejoin="round" />
            {/if}
          </svg>
        </button>
      {/each}
    </div>

    <!-- Interface the remote addresses: open water, tank, tub, wetsuit, or dry -->
    <div class="dock-cluster" aria-label="Interface">
      {#each vessels as v}
        <button
          type="button"
          class="action-glyph-btn"
          class:active={vessel === v}
          class:collapsed-hidden={!dockExpanded && vessel !== v}
          onclick={() => (dockExpanded ? selectVessel(v) : cycleVessel())}
          title="{v} [v]"
          aria-label={v}
        >
          <svg viewBox="0 0 16 16" width="14" height="14" fill="none" stroke="currentColor" stroke-width="1.3" stroke-linejoin="round" stroke-linecap="round">
            {#if v === 'open'}
              <path d="M1.5 9C3.5 7 5.5 11 7.5 9C9.5 7 11.5 11 14.5 8.5" />
            {:else if v === 'tank'}
              <rect x="2.5" y="4" width="11" height="8" />
            {:else if v === 'tub'}
              <path d="M2 5H14V8C14 11 12 12.5 9.5 12.5H6.5C4 12.5 2 11 2 8Z" />
            {:else if v === 'suit'}
              <path d="M6 3L2.5 5L3.5 7.5L5 6.8V13H11V6.8L12.5 7.5L13.5 5L10 3C9 4 7 4 6 3Z" />
            {:else}
              <circle cx="8" cy="8" r="2" />
              <circle cx="8" cy="8" r="5" stroke-dasharray="1 2.4" />
            {/if}
          </svg>
        </button>
      {/each}
    </div>

    <div class="dock-extra" class:open={dockExpanded}>
    <div class="dock-divider"></div>

    <!-- ROTATABILITY / ORIENTATION TOGGLE (Horizontal <-> Vertical Morph) -->
    <button
      type="button"
      class="action-glyph-btn"
      class:active={orientation === 'vertical'}
      onclick={() => (orientation = orientation === 'vertical' ? 'horizontal' : 'vertical')}
      title="Rotate"
      aria-label="Rotate"
    >
      <div class="glyph-rotate" class:is-vert={orientation === 'vertical'}>
        <span class="pill-axis"></span>
      </div>
    </button>

    <!-- DECOMPOSABILITY / COMPONENT EXPLODED VIEW TOGGLE -->
    <button
      type="button"
      class="action-glyph-btn"
      class:active={decomposed}
      onclick={() => (decomposed = !decomposed)}
      title="Decompose"
      aria-label="Decompose"
    >
      <div class="glyph-decompose" class:is-exploded={decomposed}>
        <span class="core-dot"></span>
        <span class="orbit-petal top"></span>
        <span class="orbit-petal right"></span>
        <span class="orbit-petal bot"></span>
        <span class="orbit-petal left"></span>
      </div>
    </button>

    <!-- STEERED SYSTEM AMBIENT MONITOR TOGGLE -->
    <button
      type="button"
      class="action-glyph-btn"
      class:active={showSteeredSystem}
      onclick={() => (showSteeredSystem = !showSteeredSystem)}
      title="Waves"
      aria-label="Waves"
    >
      <div class="glyph-wave">
        <svg viewBox="0 0 16 16" width="14" height="14" fill="none">
          <path
            d="M2 8C4 4 6 12 8 8C10 4 12 12 14 8"
            stroke="currentColor"
            stroke-width="1.4"
            stroke-linecap="round"
          />
        </svg>
      </div>
    </button>

    <!-- MATERIAL MODE TOGGLE (Soft Matte / Monochromatic Plastic <-> Laminated Resin) -->
    <button
      type="button"
      class="action-glyph-btn"
      class:active={materialMode === 'soft-matte'}
      onclick={() => (materialMode = materialMode === 'soft-matte' ? 'laminated' : 'soft-matte')}
      title={materialMode === 'soft-matte' ? 'soft plastic' : 'laminated resin'}
      aria-label="material"
    >
      <div class="glyph-material" class:is-matte={materialMode === 'soft-matte'}>
        <span class="mat-base"></span>
        <span class="mat-emboss"></span>
      </div>
    </button>
    </div>

    <div class="dock-divider"></div>

    <!-- DROPLET TRANSFORMATION TOGGLE (Decoupled: Minimize Controller into quiet raindrop) -->
    <button
      type="button"
      class="action-glyph-btn droplet-toggle-btn"
      class:active={isControllerMinimized}
      onclick={toggleControllerMin}
      title={isControllerMinimized ? 'restore controller [c]' : 'minimize controller [c]'}
      aria-label={isControllerMinimized ? 'restore controller' : 'minimize controller'}
    >
      <div class="glyph-droplet" class:is-droplet={isControllerMinimized}>
        <svg viewBox="0 0 16 16" width="14" height="14" fill="currentColor">
          <path d="M8 2.2C8 2.2 4 7.2 4 10.4C4 12.6 5.8 14.4 8 14.4C10.2 14.4 12 12.6 12 10.4C12 7.2 8 2.2 8 2.2Z" />
        </svg>
      </div>
    </button>

    <!-- DOCKBAR TUCK / ZEN MINIMIZE (Decoupled: Minimize Dockbar into quiet dewdrop) -->
    <button
      type="button"
      class="action-glyph-btn dock-tuck-btn"
      class:active={isDockbarMinimized}
      onclick={toggleDockbarMin}
      title={isDockbarMinimized ? 'restore dockbar [z]' : 'minimize dockbar [z]'}
      aria-label={isDockbarMinimized ? 'restore dockbar' : 'minimize dockbar'}
    >
      <div class="glyph-tuck">
        <svg viewBox="0 0 16 16" width="13" height="13" fill="none">
          <path d="M4 6.5L8 10.5L12 6.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" />
        </svg>
      </div>
    </button>

    <!-- Strip Carousel Indicators & Navigation (in Carousel mode) -->
    {#if viewMode === 'carousel' || viewMode === 'cascade' || viewMode === 'monolith'}
      <div class="dock-divider"></div>
      <div class="dock-cluster carousel-dock-nav" aria-label="Strips">
        <button
          type="button"
          class="dock-chevron-btn"
          class:disabled={activeIndex === 0}
          onclick={glidePrev}
          title="Previous"
          aria-label="Previous"
        >
          <span class="chevron-left"></span>
        </button>

        <div class="strip-pips">
          {#each items as item, idx}
            <button
              type="button"
              class="pip-dot pip-{item.theme}"
              class:selected={idx === activeIndex}
              onclick={() => (activeIndex = idx)}
              title="Strip {idx + 1}"
              aria-label="Strip {idx + 1}"
            ></button>
          {/each}
        </div>

        <button
          type="button"
          class="dock-chevron-btn"
          class:disabled={activeIndex === items.length - 1}
          onclick={glideNext}
          title="Next"
          aria-label="Next"
        >
          <span class="chevron-right"></span>
        </button>
      </div>
    {/if}

    <button
      type="button"
      class="action-glyph-btn"
      class:active={dockExpanded}
      onclick={() => (dockExpanded = !dockExpanded)}
      title={dockExpanded ? 'fewer controls [e]' : 'more controls [e]'}
      aria-label={dockExpanded ? 'fewer controls' : 'more controls'}
      aria-expanded={dockExpanded}
    >
      <svg viewBox="0 0 16 16" width="14" height="14" fill="currentColor">
        <circle cx="3.5" cy="8" r="1.2" /><circle cx="8" cy="8" r="1.2" /><circle cx="12.5" cy="8" r="1.2" />
      </svg>
    </button>
  </nav>
</main>

<style>
  /* =========================================================================
   * VIEWPORT SHELL (100% VISIBLE, ZERO OVERFLOW OR PAGE BREAKING)
   * ========================================================================= */
  .viewport {
    width: 100vw;
    height: 100vh;
    height: 100dvh;
    max-height: 100vh;
    max-height: 100dvh;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    box-sizing: border-box;
    position: relative;
    transition: background-color 0.4s ease;
    user-select: none;
    -webkit-user-select: none;
  }

  .env-studio { background-color: #ffffff; }
  .env-neutral { background-color: #f7f6f4; }
  .env-subdued { background-color: #e5e8e8; }
  .env-dark { background-color: #0d1416; }

  .dock-extra {
    display: none;
    align-items: center;
    gap: 10px;
    flex-shrink: 0;
  }
  .dock-extra.open { display: flex; }
  .collapsed-hidden { display: none !important; }

  .bar-4 { width: 20px; }

  /* Dark: invert the ink-on-paper layers and dock; keep the colored remote untouched. */
  .env-dark .ambient-steered-backdrop { filter: invert(1) hue-rotate(180deg); }
  .env-dark .subtle-dock { filter: invert(1); }
  .env-dark .subtle-dock .dock-dot,
  .env-dark .subtle-dock .pip-dot { filter: invert(1); }
  .env-dark .dot-dark.selected { border-color: rgba(255, 255, 255, 0.7); }

  /* Non-disruptive Ambient Resonant Backdrop */
  .ambient-steered-backdrop {
    position: fixed;
    inset: 0;
    width: 100vw;
    width: 100%;
    height: 100vh;
    height: 100dvh;
    pointer-events: auto;
    opacity: 0.85;
    z-index: 1;
    overflow: hidden;
  }

  .ambient-ocean-backdrop {
    position: fixed;
    inset: 0;
    width: 100%;
    height: 100dvh;
    pointer-events: none;
    z-index: 1;
    overflow: hidden;
  }

  .reef-error {
    position: fixed;
    top: 16px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 110;
    width: max-content;
    max-width: calc(100vw - 32px);
    box-sizing: border-box;
    padding: 10px 14px;
    border-radius: 8px;
    background: #17272b;
    color: #fff;
    font-size: 13px;
  }

  .ambient-steered-backdrop :global(.steered-viewport) {
    width: 100%;
    height: 100%;
    border: none;
    background: transparent;
    box-shadow: none;
    border-radius: 0;
  }

  /* Canvas Stage */
  .canvas-stage {
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
    width: 100%;
    height: 100%;
    max-height: calc(100vh - 110px);
    max-height: calc(100dvh - 110px);
    z-index: 2;
    perspective: 1400px;
    box-sizing: border-box;
    padding: 8px;
    pointer-events: none;
    transition: opacity 0.5s cubic-bezier(0.16, 1, 0.3, 1),
                filter 0.5s cubic-bezier(0.16, 1, 0.3, 1),
                transform 0.5s cubic-bezier(0.16, 1, 0.3, 1),
                visibility 0.5s ease;
  }

  /* Liquid Droplet Mode: Controller condenses and dissolves into minimal raindrop sitting peacefully */
  .canvas-stage.is-minimized {
    opacity: 0 !important;
    filter: blur(12px) !important;
    transform: scale(0.92) !important;
    pointer-events: none !important;
    visibility: hidden !important;
  }

  /* =========================================================================
   * MODE 0: SOLO DECOUPLED DOCK (Isolated Workbench for Testing Individual System)
   * ========================================================================= */
  .solo-dock-stage {
    position: relative;
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    pointer-events: none;
  }

  .solo-dock-wrapper {
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: transform 0.4s cubic-bezier(0.16, 1, 0.3, 1);
    pointer-events: auto;
  }

  /* =========================================================================
   * MODE 1: ARRAY VIEW (All 7 Formware strips side-by-side as in screenshot)
   * ========================================================================= */
  .formware-array {
    display: flex;
    align-items: center;
    justify-content: center;
    transition: gap 0.4s cubic-bezier(0.16, 1, 0.3, 1),
                transform 0.4s cubic-bezier(0.16, 1, 0.3, 1);
  }

  .formware-array.orient-vertical {
    flex-direction: row;
    /* Exactly matching the horizontal spacing in the screenshot: ~20px gap */
    gap: calc(20px * var(--bar-scale, 1));
    min-height: calc(624px * var(--bar-scale, 1));
    padding: 20px;
    box-sizing: border-box;
    overflow: visible;
  }

  .formware-array.orient-horizontal {
    flex-direction: column;
    gap: calc(20px * var(--bar-scale, 1));
    min-width: calc(624px * var(--bar-scale, 1));
    padding: 20px;
    box-sizing: border-box;
    overflow: visible;
  }

  .array-strip-slot {
    cursor: pointer;
    pointer-events: auto;
    transition: transform 0.25s cubic-bezier(0.16, 1, 0.3, 1),
                filter 0.25s ease;
  }

  .array-strip-slot:hover {
    transform: translateY(-4px);
  }

  .array-strip-slot.is-active {
    transform: translateY(-2px);
  }

  /* =========================================================================
   * MODE 2: CAROUSEL / GLIDE VIEW (Smooth horizontal swipe through strips)
   * ========================================================================= */
  .formware-carousel {
    position: relative;
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: visible;
  }

  .carousel-track {
    position: relative;
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .carousel-slide {
    position: absolute;
    cursor: pointer;
    pointer-events: auto;
    transform-style: preserve-3d;
    transition: transform 0.5s cubic-bezier(0.16, 1, 0.3, 1),
                opacity 0.4s ease,
                filter 0.4s ease;
  }

  /* Glide spatial offsets */
  .formware-carousel.orient-vertical .carousel-slide {
    transform:
      translateX(calc(var(--slide-offset) * 92px * var(--bar-scale, 1)))
      translateZ(calc(var(--abs-offset, 0) * -65px))
      scale(calc(1 - var(--abs-offset, 0) * 0.06));
    z-index: calc(10 - var(--abs-offset, 0));
  }

  .formware-carousel.orient-horizontal .carousel-slide {
    transform:
      translateX(calc(var(--slide-offset) * 160px * var(--bar-scale, 1)))
      translateZ(calc(var(--abs-offset, 0) * -75px))
      scale(calc(1 - var(--abs-offset, 0) * 0.06));
    z-index: calc(10 - var(--abs-offset, 0));
  }

  .carousel-slide.current {
    transform: translateX(0) translateZ(0) scale(1) !important;
    z-index: 20;
    cursor: default;
  }

  /* Carousel Navigation in Dock */
  .carousel-dock-nav {
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .dock-chevron-btn {
    all: unset;
    cursor: pointer;
    width: 20px;
    height: 20px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    background: rgba(0, 0, 0, 0.04);
    box-sizing: border-box;
    transition: background 0.15s ease, opacity 0.15s ease, transform 0.15s ease;
  }

  .dock-chevron-btn:hover:not(.disabled) {
    background: rgba(0, 0, 0, 0.09);
    transform: scale(1.12);
  }

  .dock-chevron-btn.disabled {
    opacity: 0.22;
    cursor: default;
  }

  .dock-chevron-btn .chevron-left,
  .dock-chevron-btn .chevron-right {
    width: 5px;
    height: 5px;
    border-top: 1.5px solid rgba(0, 0, 0, 0.65);
    border-left: 1.5px solid rgba(0, 0, 0, 0.65);
  }

  .dock-chevron-btn .chevron-left {
    transform: rotate(-45deg) translate(0.5px, 0.5px);
  }

  .dock-chevron-btn .chevron-right {
    transform: rotate(135deg) translate(0.5px, 0.5px);
  }

  /* =========================================================================
   * MODE 3 & 4: 3D DUSTIN YELLIN TEMPORAL CASCADE & MONOLITH
   * ========================================================================= */
  .temporal-stage {
    position: relative;
    transform-style: preserve-3d;
    transition: transform 0.45s cubic-bezier(0.16, 1, 0.3, 1);
    transform: rotateX(var(--tilt-x, 0deg)) rotateY(var(--tilt-y, 0deg));
  }

  .temporal-stage.orient-vertical {
    width: calc(56px * var(--bar-scale, 1));
    min-height: calc(624px * var(--bar-scale, 1));
    overflow: visible;
  }

  .temporal-stage.orient-horizontal {
    min-width: calc(624px * var(--bar-scale, 1));
    height: calc(56px * var(--bar-scale, 1));
    overflow: visible;
  }

  .glass-layer {
    position: absolute;
    top: 0;
    left: 0;
    transform-style: preserve-3d;
    cursor: pointer;
    transition: transform 0.5s cubic-bezier(0.16, 1, 0.3, 1),
                opacity 0.4s ease;
  }

  .mode-cascade .glass-layer {
    transform: translate3d(var(--time-x, 0px), var(--time-y, 0px), var(--z-depth, 0px));
    filter: drop-shadow(0 6px 16px rgba(0, 0, 0, 0.1));
  }

  .mode-monolith .glass-layer {
    transform: translateZ(calc(var(--z-depth, 0px) * 0.7));
    filter: drop-shadow(0 4px 12px rgba(0, 0, 0, 0.08));
  }

  .glass-sheet-housing {
    position: relative;
    transform-style: preserve-3d;
  }

  /* =========================================================================
   * MINIMAL FLOATING DOCK CONTROLS (Responsive Mobile-Friendly Pill)
   * ========================================================================= */
  .subtle-dock {
    position: fixed;
    bottom: max(16px, env(safe-area-inset-bottom, 16px));
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 7px 16px;
    max-width: calc(100vw - 24px);
    overflow-x: auto;
    overflow-y: hidden;
    -webkit-overflow-scrolling: touch;
    scrollbar-width: none;
    box-sizing: border-box;
    background: transparent;
    border: none;
    box-shadow: none;
    backdrop-filter: none;
    -webkit-backdrop-filter: none;
    z-index: 100;
    transition: opacity 0.5s cubic-bezier(0.16, 1, 0.3, 1),
                filter 0.5s cubic-bezier(0.16, 1, 0.3, 1),
                transform 0.5s cubic-bezier(0.16, 1, 0.3, 1),
                visibility 0.5s ease;
  }
  .subtle-dock::-webkit-scrollbar {
    display: none;
  }

  /* Dockbar condenses into quiet dewdrop sitting at bottom */
  .subtle-dock.is-minimized {
    opacity: 0 !important;
    filter: blur(12px) !important;
    transform: translateX(-50%) translateY(20px) scale(0.92) !important;
    pointer-events: none !important;
    visibility: hidden !important;
  }

  .dock-cluster {
    display: flex;
    align-items: center;
    gap: 8px;
    flex-shrink: 0;
  }

  .dock-divider {
    width: 1px;
    height: 16px;
    background: rgba(0, 0, 0, 0.08);
    flex-shrink: 0;
  }

  /* Dot environment switchers */
  .dock-dot {
    all: unset;
    cursor: pointer;
    width: 14px;
    height: 14px;
    border-radius: 50%;
    box-sizing: border-box;
    flex-shrink: 0;
    touch-action: manipulation;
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
  .dot-dark {
    background-color: #0d1416;
    box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.25);
  }

  .dock-dot:hover { transform: scale(1.15); }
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
    flex-shrink: 0;
    touch-action: manipulation;
    transition: background 0.15s ease, transform 0.15s ease;
  }

  .scale-pill:hover { background: rgba(0, 0, 0, 0.08); }
  .scale-pill.selected { background: rgba(0, 0, 0, 0.14); }

  .scale-bar {
    display: block;
    background: rgba(0, 0, 0, 0.5);
    border-radius: 1px;
    height: 3px;
  }
  .bar-1 { width: 8px; }
  .bar-2 { width: 12px; }
  .bar-3 { width: 16px; }

  /* Layout Glyph Buttons */
  .layout-glyph-btn,
  .action-glyph-btn {
    all: unset;
    cursor: pointer;
    width: 26px;
    height: 22px;
    border-radius: 6px;
    background: rgba(0, 0, 0, 0.03);
    display: flex;
    align-items: center;
    justify-content: center;
    box-sizing: border-box;
    flex-shrink: 0;
    touch-action: manipulation;
    transition: background 0.15s ease, transform 0.12s ease, color 0.15s ease;
    color: rgba(0, 0, 0, 0.6);
  }

  .layout-glyph-btn:hover,
  .action-glyph-btn:hover {
    background: rgba(0, 0, 0, 0.07);
    color: rgba(0, 0, 0, 0.85);
  }

  .layout-glyph-btn.selected,
  .action-glyph-btn.active {
    background: rgba(0, 0, 0, 0.12);
    color: rgba(0, 0, 0, 0.95);
  }

  /* Glyph: Solo single bar */
  .glyph-solo {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 14px;
    height: 12px;
  }
  .glyph-solo .solo-bar {
    width: 3.5px;
    height: 12px;
    background: currentColor;
    border-radius: 1.5px;
  }

  /* Glyph: Array of 5 vertical bars */
  .glyph-array {
    display: flex;
    align-items: center;
    justify-content: space-between;
    width: 14px;
    height: 12px;
  }
  .glyph-array span {
    width: 1.5px;
    height: 100%;
    background: currentColor;
    border-radius: 0.5px;
  }

  /* Glyph: Carousel gliding */
  .glyph-carousel {
    display: flex;
    align-items: center;
    justify-content: space-between;
    width: 15px;
    height: 12px;
  }
  .glyph-carousel .c-prev,
  .glyph-carousel .c-next {
    width: 2px;
    height: 8px;
    background: currentColor;
    opacity: 0.4;
    border-radius: 1px;
  }
  .glyph-carousel .c-curr {
    width: 3.5px;
    height: 12px;
    background: currentColor;
    border-radius: 1.5px;
  }

  /* Glyph: Cascading stepped frames */
  .glyph-cascade {
    position: relative;
    width: 14px;
    height: 14px;
  }
  .glyph-cascade span {
    position: absolute;
    height: 2px;
    width: 9px;
    background: currentColor;
    border-radius: 1px;
  }
  .glyph-cascade .step-1 { top: 1px; left: 0; opacity: 0.9; }
  .glyph-cascade .step-2 { top: 6px; left: 3px; opacity: 0.6; }
  .glyph-cascade .step-3 { top: 11px; left: 5px; opacity: 0.35; }

  /* Glyph: Monolith block */
  .glyph-monolith {
    position: relative;
    width: 14px;
    height: 14px;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .glyph-monolith .block-rim {
    position: absolute;
    width: 13px;
    height: 13px;
    border: 1px solid currentColor;
    border-radius: 3px;
    opacity: 0.7;
  }
  .glyph-monolith .block-core {
    position: absolute;
    width: 7px;
    height: 7px;
    background: currentColor;
    border-radius: 1.5px;
    opacity: 0.7;
  }

  /* Action Glyph: Rotation */
  .glyph-rotate {
    width: 14px;
    height: 14px;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: transform 0.35s cubic-bezier(0.16, 1, 0.3, 1);
  }
  .glyph-rotate.is-vert { transform: rotate(90deg); }
  .glyph-rotate .pill-axis {
    width: 13px;
    height: 4px;
    border-radius: 2px;
    border: 1.2px solid currentColor;
    box-sizing: border-box;
  }

  /* Action Glyph: Decompose */
  .glyph-decompose {
    position: relative;
    width: 14px;
    height: 14px;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .glyph-decompose .core-dot {
    width: 4px;
    height: 4px;
    border-radius: 50%;
    background: currentColor;
  }
  .glyph-decompose .orbit-petal {
    position: absolute;
    width: 2px;
    height: 2px;
    background: currentColor;
    border-radius: 50%;
    transition: transform 0.3s cubic-bezier(0.16, 1, 0.3, 1);
  }
  .glyph-decompose .orbit-petal.top { top: 2px; }
  .glyph-decompose .orbit-petal.right { right: 2px; }
  .glyph-decompose .orbit-petal.bot { bottom: 2px; }
  .glyph-decompose .orbit-petal.left { left: 2px; }
  .glyph-decompose.is-exploded .orbit-petal.top { transform: translateY(-2px); }
  .glyph-decompose.is-exploded .orbit-petal.right { transform: translateX(2px); }
  .glyph-decompose.is-exploded .orbit-petal.bot { transform: translateY(2px); }
  .glyph-decompose.is-exploded .orbit-petal.left { transform: translateX(-2px); }

  /* Wave monitor */
  .glyph-wave {
    width: 14px;
    height: 14px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  /* Material Mode Glyph */
  .glyph-material {
    position: relative;
    width: 14px;
    height: 14px;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .glyph-material .mat-base {
    width: 12px;
    height: 12px;
    border-radius: 3px;
    border: 1.2px solid currentColor;
    box-sizing: border-box;
    transition: all 0.25s ease;
  }
  .glyph-material .mat-emboss {
    position: absolute;
    width: 6px;
    height: 6px;
    border-radius: 1.5px;
    background: currentColor;
    opacity: 0.4;
    transition: all 0.25s ease;
  }
  .glyph-material.is-matte .mat-base {
    background: currentColor;
    opacity: 0.25;
  }
  .glyph-material.is-matte .mat-emboss {
    opacity: 0.9;
  }

  /* Droplet transformation button */
  .glyph-droplet {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 15px;
    height: 15px;
    color: currentColor;
    transition: transform 0.25s cubic-bezier(0.16, 1, 0.3, 1), filter 0.25s ease, color 0.2s ease;
  }
  .glyph-droplet svg {
    filter: drop-shadow(0 1px 1px rgba(0, 0, 0, 0.15));
  }
  .glyph-droplet.is-droplet {
    transform: scale(1.15);
    color: var(--drop-accent, #38bdf8);
    filter: drop-shadow(0 0 6px var(--drop-accent, #38bdf8));
  }
  /* The dock is inverted in dark mode; invert the glyph back to its true color. */
  .env-dark .glyph-droplet.is-droplet {
    filter: invert(1) drop-shadow(0 0 6px var(--drop-accent, #38bdf8));
  }

  /* Dockbar tuck button */
  .glyph-tuck {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 14px;
    height: 14px;
    color: currentColor;
    opacity: 0.65;
    transition: opacity 0.2s ease, transform 0.2s ease;
  }
  .action-glyph-btn:hover .glyph-tuck {
    opacity: 1;
    transform: translateY(1.5px);
  }
  .action-glyph-btn.active .glyph-tuck {
    opacity: 1;
    color: #0284c7;
    transform: rotate(180deg);
  }

  /* Strip selector pip dots in Carousel mode */
  .strip-pips {
    gap: 5px;
  }
  .pip-dot {
    all: unset;
    cursor: pointer;
    width: 8px;
    height: 8px;
    border-radius: 50%;
    border: 1px solid rgba(0, 0, 0, 0.15);
    transition: transform 0.2s ease, border-color 0.2s ease;
  }
  .pip-dot.selected {
    transform: scale(1.3);
    border-color: rgba(0, 0, 0, 0.6);
  }
  .pip-platinum { background: #dbd8d8; }
  .pip-ivory { background: #edeae7; }
  .pip-coral { background: #eeb6b6; }
  .pip-sky { background: #c4e2e4; }
  .pip-sage { background: #dee5dd; }
  .pip-terracotta { background: #f0a07b; }
  .pip-frost { background: #e3eef0; }

  /* =========================================================================
   * MOBILE & TABLET RESPONSIVE CONTROL TUNING
   * ========================================================================= */
  @media (max-width: 768px) {
    .canvas-stage {
      max-height: calc(100dvh - 84px);
      padding: 4px;
    }

    .subtle-dock {
      bottom: max(12px, env(safe-area-inset-bottom, 12px));
      max-width: calc(100vw - 16px);
      padding: 6px 12px;
      gap: 7px;
      box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
    }

    .dock-cluster {
      gap: 6px;
    }

    .dock-divider {
      height: 14px;
      margin: 0 1px;
    }

    .layout-glyph-btn,
    .action-glyph-btn {
      width: 25px;
      height: 23px;
    }

    .scale-pill {
      width: 23px;
      height: 17px;
    }

    .formware-array {
      max-width: 100vw;
      overflow-x: auto;
      overflow-y: visible;
      padding: 24px 20px;
      -webkit-overflow-scrolling: touch;
      scrollbar-width: none;
    }
    .formware-array::-webkit-scrollbar {
      display: none;
    }
  }

  @media (max-width: 480px) {
    .subtle-dock {
      bottom: max(10px, env(safe-area-inset-bottom, 10px));
      padding: 5px 10px;
      gap: 5.5px;
    }

    .dock-cluster {
      gap: 4px;
    }

    .dock-dot {
      width: 12px;
      height: 12px;
    }

    .scale-pill {
      width: 20px;
      height: 16px;
    }
    .bar-1 { width: 6px; }
    .bar-2 { width: 9px; }
    .bar-3 { width: 12px; }

    .layout-glyph-btn,
    .action-glyph-btn {
      width: 23px;
      height: 22px;
    }

    .carousel-dock-nav {
      gap: 5px;
    }

    .strip-pips {
      gap: 3.5px;
    }

    .pip-dot {
      width: 7px;
      height: 7px;
    }
  }
</style>
