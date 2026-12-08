<script lang="ts">
  import { untrack } from 'svelte';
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
    grab(bC, e);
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
    track(bC, e);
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
    if (finishPress(bC, e)) return;
    if (dragDistC < 6) {
      onexpandcontroller?.();
    } else {
      finishDrag(bC, e);
    }
  }

  // dockbar dewdrop pointer interactions
  function handleDownD(e: PointerEvent) {
    grab(bD, e);
    isDraggingD = true;
    dragDistD = 0;
    dragStartDX = e.clientX;
    dragStartDY = e.clientY;

    if (dX === null || dY === null) {
      if (typeof window !== 'undefined') {
        dX = window.innerWidth * 0.5;
        dY = floorY(window.innerHeight, 18);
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
    track(bD, e);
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

    if (finishPress(bD, e)) return;
    if (dragDistD < 6) {
      onexpanddockbar?.();
    } else {
      finishDrag(bD, e);
    }
  }

  // Droplet physics: flings carry release velocity, gravity pulls to the floor,
  // impacts squash the body like a liquid bead and splash into the swarm.
  interface Body {
    vx: number; vy: number; free: boolean; lt: number; lx: number; ly: number; sq: number; sv: number;
    under: boolean; t: number; rip: number; emerged: boolean; dive: number;
    pinned: boolean; press: number; longPressed: boolean; sx: number; sy: number;
    wt: number; tx: number; gait: number; phase: number; bob: number; lean: number;
    wake: number; wakeNow: boolean; other: number | null;
  }
  const newBody = (): Body => ({
    vx: 0, vy: 0, free: false, lt: 0, lx: 0, ly: 0, sq: 0, sv: 0,
    under: false, t: 0, rip: 0, emerged: false, dive: 0,
    pinned: false, press: 0, longPressed: false, sx: 0, sy: 0,
    wt: 0, tx: 0, gait: 0, phase: 0, bob: 0, lean: 0,
    wake: 0, wakeNow: false, other: null
  });
  const bC = newBody();
  const bD = newBody();
  let sqC = $state(0);
  let sqD = $state(0);
  let diveC = $state(0);
  let diveD = $state(0);
  let bobC = $state(0);
  let bobD = $state(0);
  let leanC = $state(0);
  let leanD = $state(0);
  let pinC = $state(false);
  let pinD = $state(false);
  let bridge = $state<{ path: string; k: number } | null>(null);

  // Hard impacts sink into the backdrop, ripple outward, then hop back out.
  const DIVE_SPEED = 1100;
  const RIPPLE_MARKS = [0, 0.55, 1.0, 1.4];
  const SINK = 0.5;
  const EMERGE_AT = 1.4;
  const SURFACE_AT = 1.85;
  let ripples = $state<{ id: number; x: number; y: number; born: number; wake: boolean }[]>([]);
  let rippleId = 0;

  function addRipple(x: number, y: number, wake = false) {
    ripples.push({ id: rippleId++, x, y, born: performance.now(), wake });
  }

  // Surface locomotion once a droplet rests: [top speed px/s, gait frequency rad/s].
  const GAITS: [number, number][] = [[70, 9], [150, 0], [95, 3.5]]; // walk, skate, swim
  const LONG_PRESS_MS = 520;
  const CONTACT_R = 46;
  const BRIDGE_R = 130;
  let bumpAt = 0;

  // Leave room beneath the surface for the largest ripple and its glow.
  function floorY(height: number, bodyOffset: number) {
    return Math.max(32, height - 96 - bodyOffset);
  }

  function setPin(b: Body, on: boolean) {
    b.pinned = on;
    if (b === bC) pinC = on;
    else pinD = on;
    if (on) {
      b.vx = 0;
      b.vy = 0;
      b.free = false;
    }
  }

  const GRAVITY = 2600;
  const BOUNCE = 0.42;
  const MAX_SPEED = 2600;

  function grab(b: Body, e: PointerEvent) {
    b.free = false;
    b.under = false;
    b.dive = 0;
    b.vx = 0;
    b.vy = 0;
    b.lt = performance.now();
    b.lx = e.clientX;
    b.ly = e.clientY;
    b.sx = e.clientX;
    b.sy = e.clientY;
    b.longPressed = false;
    clearTimeout(b.press);
    // holding still toggles the pin: catch a droplet in place, or let a pinned one go
    b.press = window.setTimeout(() => {
      if (Math.hypot(b.lx - b.sx, b.ly - b.sy) < 6) {
        b.longPressed = true;
        setPin(b, !b.pinned);
        navigator.vibrate?.(10);
      }
    }, LONG_PRESS_MS);
  }

  // Returns true when the press was a long-press, which handles its own release.
  function finishPress(b: Body, e: PointerEvent) {
    clearTimeout(b.press);
    if (!b.longPressed) return false;
    b.longPressed = false;
    if (!b.pinned) release(b);
    return true;
  }

  // Dragging lifts a pinned droplet; shift on release pins it at the new spot.
  function finishDrag(b: Body, e: PointerEvent) {
    setPin(b, e.shiftKey);
    if (!b.pinned) release(b);
  }

  function track(b: Body, e: PointerEvent) {
    const t = performance.now();
    const dt = (t - b.lt) / 1000;
    if (dt > 0.001) {
      b.vx = 0.6 * b.vx + 0.4 * ((e.clientX - b.lx) / dt);
      b.vy = 0.6 * b.vy + 0.4 * ((e.clientY - b.ly) / dt);
    }
    b.lt = t;
    b.lx = e.clientX;
    b.ly = e.clientY;
  }

  function release(b: Body) {
    // a held pause before release means "set down", not "throw"
    if (performance.now() - b.lt > 90) {
      b.vx = 0;
      b.vy = 0;
    }
    b.vx = Math.max(-MAX_SPEED, Math.min(MAX_SPEED, b.vx));
    b.vy = Math.max(-MAX_SPEED, Math.min(MAX_SPEED, b.vy));
    b.free = true;
  }

  // Returns the new position and the impact speed (0 when nothing was hit).
  function step(b: Body, x: number, y: number, floor: number, w: number, dt: number) {
    const pad = 32;
    let impact = 0;
    let stretchTarget = 0;

    if (b.free || b.pinned || b.under) {
      b.bob = 0;
      b.lean = 0;
    }

    if (b.free) {
      b.vy += GRAVITY * dt;
      b.vx *= Math.exp(-0.4 * dt);
      x += b.vx * dt;
      y += b.vy * dt;

      if (x < pad) { x = pad; b.vx = Math.abs(b.vx) * 0.5; }
      if (x > w - pad) { x = w - pad; b.vx = -Math.abs(b.vx) * 0.5; }
      if (y < pad) { y = pad; b.vy = Math.abs(b.vy) * 0.5; }

      if (y >= floor) {
        y = floor;
        impact = b.vy;
        if (impact > DIVE_SPEED) {
          b.under = true;
          b.t = 0;
          b.rip = 0;
          b.emerged = false;
          b.vx = 0;
          b.vy = 0;
          b.free = false;
          b.sq = -0.3;
          b.sv = 0;
          return { x, y, impact, dived: true };
        }
        if (impact > 60) {
          b.sq = -Math.min(0.45, impact / 2500);
          b.sv = 0;
        }
        b.vy = -b.vy * BOUNCE;
        b.vx *= Math.exp(-6 * dt);
        if (Math.abs(b.vy) < 90 && Math.abs(b.vx) < 12) {
          b.vx = 0;
          b.vy = 0;
          b.free = false;
        }
      } else {
        stretchTarget = Math.max(0, Math.min(0.2, b.vy / 4000));
      }
    } else if (!b.pinned && !b.under && y >= floor - 1) {
      y = floor;
      const r = walk(b, x, w, dt);
      x = r.x;
      stretchTarget = r.sq;
    }

    // damped spring gives the wobble after impact
    b.sv += (-170 * (b.sq - stretchTarget) - 11 * b.sv) * dt;
    b.sq += b.sv * dt;
    return { x, y, impact, dived: false };
  }

  // Resting droplets wander the surface: step, skate or swim toward a target, sometimes toward the other droplet.
  function walk(b: Body, x: number, w: number, dt: number) {
    const pad = 32;
    b.wt -= dt;
    if (b.wt <= 0) {
      if (Math.random() < 0.3) {
        b.tx = x;
        b.wt = 1 + Math.random() * 2;
      } else {
        const friend = b.other !== null && Math.abs(b.other - x) < 420 && Math.random() < 0.4;
        b.tx = friend
          ? (b.other as number) - Math.sign((b.other as number) - x || 1) * (CONTACT_R + 6)
          : x + (Math.random() * 2 - 1) * 320;
        b.tx = Math.max(pad, Math.min(w - pad, b.tx));
        b.gait = Math.floor(Math.random() * 3);
        b.wt = 2.5 + Math.random() * 3;
      }
    }
    const [vmax, freq] = GAITS[b.gait];
    const dir = b.tx - x;
    const want = Math.abs(dir) < 6 ? 0 : Math.sign(dir) * Math.min(vmax, Math.abs(dir) * 2);
    b.vx += (want - b.vx) * Math.min(1, 3 * dt);
    x = Math.max(pad, Math.min(w - pad, x + b.vx * dt));
    b.phase += dt * freq;

    const moving = Math.min(1, Math.abs(b.vx) / 40);
    let sq = 0;
    if (b.gait === 0) {
      const hop = Math.abs(Math.sin(b.phase));
      b.bob = -hop * 5 * moving;
      b.lean = b.vx * 0.03;
      sq = -(1 - hop) * 0.08 * moving;
    } else if (b.gait === 1) {
      b.bob = 0;
      b.lean = Math.max(-10, Math.min(10, b.vx * 0.07));
      sq = 0.06 * moving;
    } else {
      b.bob = Math.sin(b.phase) * 5;
      b.lean = Math.sin(b.phase) * 4 + b.vx * 0.02;
      sq = Math.sin(b.phase * 2) * 0.05;
    }
    if (b.gait !== 0 && moving > 0.5) {
      b.wake -= dt;
      if (b.wake <= 0) {
        b.wake = 0.55;
        b.wakeNow = true;
      }
    }
    return { x, sq };
  }

  // Droplets bump, push each other aside and stretch a liquid bridge when close.
  function interact(controllerFloor: number, dockFloor: number) {
    if (cX === null || cY === null || dX === null || dY === null) return;
    if (bC.under || bD.under) return;
    const dx = dX - cX;
    const dy = dY - cY;
    const d = Math.hypot(dx, dy) || 0.01;
    const nx = dx / d;
    const ny = dy / d;
    const mC = !isDraggingC && !bC.pinned;
    const mD = !isDraggingD && !bD.pinned;

    if (d >= CONTACT_R) return;

    const o = CONTACT_R - d;
    const shareC = mC && mD ? 0.5 : 1;
    const shareD = shareC;
    if (mC) { cX -= nx * o * shareC; cY -= ny * o * shareC; }
    if (mD) { dX += nx * o * shareD; dY += ny * o * shareD; }
    if (mC && cY < controllerFloor - 1) bC.free = true;
    if (mD && dY < dockFloor - 1) bD.free = true;

    const rel = (bD.vx - bC.vx) * nx + (bD.vy - bC.vy) * ny;
    if (rel < 0) {
      const j = -rel * 0.9;
      if (mC) { bC.vx -= nx * j * shareC; bC.vy -= ny * j * shareC; }
      if (mD) { bD.vx += nx * j * shareD; bD.vy += ny * j * shareD; }
      const now = performance.now();
      if (-rel > 80 && now - bumpAt > 350) {
        bumpAt = now;
        bC.sv += 4;
        bD.sv += 4;
        addRipple((cX + dX) / 2, (cY + dY) / 2 + 20, true);
        splash(true, true, -rel);
      }
    }
  }

  function updateBridge(now: number, reducedMotion: boolean) {
    bridge = null;
    if (!controllerActive || !dockbarActive || cX === null || cY === null || dX === null || dY === null || bC.under || bD.under) return;
    const x1 = cX;
    const y1 = cY + bobC;
    const x2 = dX;
    const y2 = dY + bobD;
    const dx = x2 - x1;
    const dy = y2 - y1;
    const distance = Math.hypot(dx, dy);
    if (distance >= BRIDGE_R || distance < 0.01) return;
    const nx = -dy / distance;
    const ny = dx / distance;
    const bend = Math.min(16, distance * 0.11);
    const wave = reducedMotion ? 0 : Math.sin(now / 1200);
    const first = bend * (0.6 + 0.4 * wave);
    const second = bend * (0.35 - 0.4 * wave);
    bridge = {
      path: `M ${x1} ${y1} C ${x1 + dx / 3 + nx * first} ${y1 + dy / 3 + ny * first}, ${x1 + 2 * dx / 3 + nx * second} ${y1 + 2 * dy / 3 + ny * second}, ${x2} ${y2}`,
      k: 1 - distance / BRIDGE_R
    };
  }

  // Advances the sink / ripple / re-emerge sequence. Returns how many ripples to spawn.
  function underStep(b: Body, dt: number) {
    if (!b.under) return 0;
    b.t += dt;
    let spawn = 0;
    while (b.rip < RIPPLE_MARKS.length && b.t >= RIPPLE_MARKS[b.rip]) {
      b.rip++;
      spawn++;
    }
    if (b.t < SINK) b.dive = b.t / SINK;
    else if (b.t < EMERGE_AT) b.dive = 1;
    else b.dive = Math.max(0, 1 - (b.t - EMERGE_AT) / (SURFACE_AT - EMERGE_AT));

    if (b.t >= EMERGE_AT && !b.emerged) {
      b.emerged = true;
      b.vy = -700;
      b.free = true;
    }
    if (b.t >= SURFACE_AT) {
      b.under = false;
      b.dive = 0;
    }
    return spawn;
  }

  function splash(hitC: boolean, hitD: boolean, speed: number) {
    const w = typeof window !== 'undefined' ? window.innerWidth : 1200;
    const h = typeof window !== 'undefined' ? window.innerHeight : 800;
    const p = Math.min(1, speed / 1400);
    onstimulus?.(
      { x: cX ?? w * 0.5, y: cY ?? h * 0.44, pressure: hitC ? p : 0.2 },
      { x: dX ?? w * 0.5, y: dY ?? h - 70, pressure: hitD ? p : 0.2 }
    );
  }

  $effect(() => {
    if (!controllerActive && !dockbarActive) return;
    let raf = 0;
    let last = performance.now();
    let previousHeight = window.innerHeight;
    const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');
    const tick = (now: number) => {
      const dt = Math.min(0.033, (now - last) / 1000);
      last = now;
      const w = window.innerWidth;
      const h = window.innerHeight;
      const controllerFloor = floorY(h, 24);
      const dockFloor = floorY(h, 18);
      let hitC = 0;
      let hitD = 0;

      bC.other = dX;
      bD.other = cX;
      if (cX !== null && cY !== null && !isDraggingC) {
        if (!bC.free && !bC.pinned && !bC.under && Math.abs(cY - floorY(previousHeight, 24)) < 1) {
          cY = controllerFloor;
        }
        const r = step(bC, cX, cY, controllerFloor, w, dt);
        cX = r.x;
        cY = r.y;
        hitC = r.impact;
        sqC = bC.sq;
        if (r.dived) addRipple(cX, cY + 24);
        for (let i = underStep(bC, dt); i > 0; i--) if (!r.dived || i > 1) addRipple(cX, cY + 24);
        diveC = bC.dive;
        bobC = bC.bob;
        leanC = bC.lean;
        if (bC.wakeNow) { bC.wakeNow = false; addRipple(cX, cY + 24, true); }
      }
      if (dX !== null && dY !== null && !isDraggingD) {
        if (!bD.free && !bD.pinned && !bD.under && Math.abs(dY - floorY(previousHeight, 18)) < 1) {
          dY = dockFloor;
        }
        const r = step(bD, dX, dY, dockFloor, w, dt);
        dX = r.x;
        dY = r.y;
        hitD = r.impact;
        sqD = bD.sq;
        if (r.dived) addRipple(dX, dY + 18);
        for (let i = underStep(bD, dt); i > 0; i--) if (!r.dived || i > 1) addRipple(dX, dY + 18);
        diveD = bD.dive;
        bobD = bD.bob;
        leanD = bD.lean;
        if (bD.wakeNow) { bD.wakeNow = false; addRipple(dX, dY + 18, true); }
      }
      interact(controllerFloor, dockFloor);
      updateBridge(now, reducedMotion.matches);
      previousHeight = h;
      const now2 = performance.now();
      if (ripples.length && now2 - ripples[0].born > 1900) {
        ripples = ripples.filter((r) => now2 - r.born < 1900);
      }
      const speed = Math.max(hitC, hitD);
      if (speed > 350) splash(hitC > 350, hitD > 350, speed);

      raf = requestAnimationFrame(tick);
    };
    raf = requestAnimationFrame(tick);
    return () => cancelAnimationFrame(raf);
  });

  // reset custom drag coordinates when expanding
  // The controller droplet starts caught at the stage center; the dewdrop starts on the floor and wanders.
  $effect(() => {
    if (!controllerActive) {
      cX = null;
      cY = null;
      Object.assign(bC, newBody());
      sqC = 0;
      diveC = 0;
      bobC = 0;
      leanC = 0;
      pinC = false;
    } else if (untrack(() => cX) === null) {
      cX = window.innerWidth * 0.5;
      cY = window.innerHeight * 0.5;
      setPin(bC, true);
    }
  });

  $effect(() => {
    if (!dockbarActive) {
      dX = null;
      dY = null;
      Object.assign(bD, newBody());
      sqD = 0;
      diveD = 0;
      bobD = 0;
      leanD = 0;
      pinD = false;
    } else if (untrack(() => dX) === null) {
      dX = window.innerWidth * 0.5;
      dY = floorY(window.innerHeight, 18);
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
  {#if controllerActive && dockbarActive && bridge}
    <svg class="bridge" aria-hidden="true">
      <path d={bridge.path} fill="none"
        stroke="var(--accent-glow)" stroke-width={3 + 16 * bridge.k} stroke-linecap="round" opacity={0.25 + 0.6 * bridge.k} />
      <path d={bridge.path} fill="none"
        stroke="var(--rim)" stroke-width={1 + 4 * bridge.k} stroke-linecap="round" opacity={0.3 + 0.5 * bridge.k} />
    </svg>
  {/if}

  {#each ripples as r (r.id)}
    <span class="ripple" class:wake={r.wake} style="left: {r.x}px; top: {r.y}px;" aria-hidden="true"></span>
  {/each}

  <!-- =========================================================================
       FORM 1: CONTROLLER RAINDROP
       upright, simple, realistic raindrop sitting peacefully in the stage center
       (pointed apex at top, rounded bulbous base at bottom)
       ========================================================================= -->
  {#if controllerActive}
    <div
      class="still-raindrop controller-raindrop"
      class:is-custom-pos={cX !== null && cY !== null}
      class:submerged={diveC > 0.3}
      class:pinned={pinC}
      style={cX !== null && cY !== null ? `transform: translate3d(${cX}px, ${cY + bobC}px, 0) translate(-50%, -50%) rotate(${leanC}deg) scale(${(1 - sqC * 0.6) * (1 - 0.55 * diveC)}, ${(1 + sqC) * (1 - 0.55 * diveC)}); opacity: ${1 - 0.92 * diveC}; filter: blur(${diveC * 2.5}px);` : ''}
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

      </svg>

      <!-- micro hover cue -->
      <div class="raindrop-hover-cue">
        <span class="cue-arrow">⤓</span>
        <span class="cue-label">{pinC ? 'pinned · hold to release' : 'controller · hold to pin'}</span>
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
      class:submerged={diveD > 0.3}
      class:pinned={pinD}
      style={dX !== null && dY !== null ? `transform: translate3d(${dX}px, ${dY + bobD}px, 0) translate(-50%, -50%) rotate(${leanD}deg) scale(${(1 - sqD * 0.6) * (1 - 0.55 * diveD)}, ${(1 + sqD) * (1 - 0.55 * diveD)}); opacity: ${1 - 0.92 * diveD}; filter: blur(${diveD * 2.5}px);` : ''}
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
        <span class="cue-label">{pinD ? 'pinned · hold to release' : 'dockbar · hold to pin'}</span>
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

  /* Positioned by the physics loop every frame, so no transform easing; squash anchors at the base. */
  .still-raindrop.is-custom-pos {
    transition: filter 0.25s ease;
    transform-origin: 50% 100%;
    cursor: grab;
  }

  .still-raindrop.submerged {
    pointer-events: none;
  }

  /* Flat ellipse reads as a ripple spreading across a surface receding from the viewer. */
  .ripple {
    position: absolute;
    width: 260px;
    height: 100px;
    border: 1.2px solid var(--rim);
    border-radius: 50%;
    box-shadow: 0 0 14px var(--accent-glow), inset 0 0 12px var(--accent-glow);
    pointer-events: none;
    transform: translate(-50%, -50%) scale(0.05);
    opacity: 0;
    animation: ripple-out 1.8s cubic-bezier(0.2, 0.6, 0.3, 1) forwards;
  }
  .ripple::after {
    content: '';
    position: absolute;
    inset: 14%;
    border: 1px solid var(--rim);
    border-radius: 50%;
    opacity: 0.6;
  }
  @keyframes ripple-out {
    0% { transform: translate(-50%, -50%) scale(0.05); opacity: 0.85; }
    100% { transform: translate(-50%, -50%) scale(1.3); opacity: 0; }
  }

  .ripple.wake {
    width: 90px;
    height: 34px;
    animation-duration: 1.1s;
  }

  .bridge {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    filter: blur(0.8px);
  }

  /* dashed ring marks a droplet that is caught in place */
  .still-raindrop.pinned::before {
    content: '';
    position: absolute;
    inset: -8px;
    border: 1px dashed var(--rim);
    border-radius: 50%;
    opacity: 0.85;
    pointer-events: none;
    animation: pin-pulse 2.4s ease-in-out infinite;
  }
  @keyframes pin-pulse {
    0%, 100% { transform: scale(1); opacity: 0.85; }
    50% { transform: scale(1.08); opacity: 0.4; }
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
    bottom: 93px;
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
