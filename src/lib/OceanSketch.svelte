<script lang="ts">
  import { onMount } from 'svelte';

  export type Vessel = 'open' | 'tank' | 'tub' | 'suit' | 'dry';

  interface Props {
    vessel?: Vessel;
    sliderValue?: number;      // 0..1 swell amplitude (same fader that steers the swarm)
    harmonicStep?: number;     // 0, 1, 2 -> 3, 5, 7 wave lobes
    impulsePressure?: number;  // 0..1 ripple source
    resonanceLatched?: boolean; // adds a second, slower swell
    topologyActive?: boolean;  // holds the sketch still, like the latched swarm memory
    dark?: boolean;
  }

  let {
    vessel = 'open',
    dark = false,
    sliderValue = 0.35,
    harmonicStep = 1,
    impulsePressure = 0,
    resonanceLatched = false,
    topologyActive = false
  }: Props = $props();

  let canvas: HTMLCanvasElement;
  let raf = 0;

  // Deterministic value noise so strokes wobble like a hand, not like static.
  function hash(n: number) {
    const s = Math.sin(n * 127.1 + 311.7) * 43758.5453;
    return s - Math.floor(s);
  }
  function noise(x: number) {
    const i = Math.floor(x);
    const f = x - i;
    const u = f * f * (3 - 2 * f);
    return hash(i) * (1 - u) + hash(i + 1) * u - 0.5;
  }

  const INK_LIGHT = '36, 62, 70';
  const WASH_LIGHT = '92, 140, 150';
  const INK_DARK = '196, 222, 228';
  const WASH_DARK = '70, 120, 132';
  let INK = $derived(dark ? INK_DARK : INK_LIGHT);
  let WASH = $derived(dark ? WASH_DARK : WASH_LIGHT);

  let ripples: { born: number; strength: number }[] = [];
  let lastImpulse = 0;
  let phase = 0;
  let lastT = 0;

  $effect(() => {
    // New ripple on each rising edge of the squircle pad.
    if (impulsePressure > 0.25 && lastImpulse <= 0.25) {
      ripples.push({ born: performance.now(), strength: impulsePressure });
      if (ripples.length > 6) ripples.shift();
    }
    lastImpulse = impulsePressure;
  });

  function surfaceY(x: number, w: number, base: number, t: number, row: number, amp: number, lobes: number) {
    const k = (x / w) * Math.PI * 2 * lobes;
    const swell = Math.sin(k + t * 0.9 + row * 0.7) * amp;
    const second = resonanceLatched ? Math.sin(k * 0.5 - t * 0.5 + row) * amp * 0.7 : 0;
    const hand = noise(x * 0.012 + row * 9.3 + t * 0.15) * amp * 0.5;
    return base + swell + second + hand;
  }

  function strokeLine(
    ctx: CanvasRenderingContext2D,
    pts: [number, number][],
    width: number,
    alpha: number
  ) {
    ctx.beginPath();
    pts.forEach(([x, y], i) => (i ? ctx.lineTo(x, y) : ctx.moveTo(x, y)));
    ctx.lineWidth = width;
    ctx.strokeStyle = `rgba(${INK}, ${alpha})`;
    ctx.lineCap = 'round';
    ctx.lineJoin = 'round';
    ctx.stroke();
  }

  // Region the water lives in, per vessel. Returns a path clip and the bounds.
  function vesselPath(ctx: CanvasRenderingContext2D, w: number, h: number) {
    const cx = w / 2;
    const cy = h / 2;
    const s = Math.min(w, h);
    ctx.beginPath();
    if (vessel === 'tank') {
      const bw = Math.min(w * 0.78, s * 1.25);
      const bh = s * 0.55;
      ctx.rect(cx - bw / 2, cy - bh / 2, bw, bh);
      return { x: cx - bw / 2, y: cy - bh / 2, w: bw, h: bh };
    }
    if (vessel === 'tub') {
      const bw = Math.min(w * 0.8, s * 1.3);
      const bh = s * 0.4;
      const r = bh * 0.9;
      const x = cx - bw / 2;
      const y = cy - bh / 2;
      ctx.moveTo(x, y);
      ctx.lineTo(x + bw, y);
      ctx.lineTo(x + bw, y + bh - r);
      ctx.quadraticCurveTo(x + bw, y + bh, x + bw - r, y + bh);
      ctx.lineTo(x + r, y + bh);
      ctx.quadraticCurveTo(x, y + bh, x, y + bh - r);
      ctx.closePath();
      return { x, y, w: bw, h: bh };
    }
    if (vessel === 'suit') {
      const bw = s * 0.34;
      const bh = s * 0.8;
      const x = cx - bw / 2;
      const y = cy - bh / 2;
      // Torso with arms: a soft garment silhouette
      ctx.moveTo(x + bw * 0.3, y);
      ctx.quadraticCurveTo(cx, y + bh * 0.04, x + bw * 0.7, y);
      ctx.lineTo(x + bw * 1.55, y + bh * 0.16);
      ctx.lineTo(x + bw * 1.4, y + bh * 0.3);
      ctx.lineTo(x + bw * 1.02, y + bh * 0.24);
      ctx.lineTo(x + bw * 0.96, y + bh);
      ctx.lineTo(x + bw * 0.04, y + bh);
      ctx.lineTo(x - bw * 0.02, y + bh * 0.24);
      ctx.lineTo(x - bw * 0.4, y + bh * 0.3);
      ctx.lineTo(x - bw * 0.55, y + bh * 0.16);
      ctx.closePath();
      return { x: x - bw * 0.55, y, w: bw * 2.1, h: bh };
    }
    ctx.rect(0, 0, w, h);
    return { x: 0, y: 0, w, h };
  }

  function draw(now: number) {
    const ctx = canvas.getContext('2d');
    if (!ctx) return;
    const dpr = window.devicePixelRatio || 1;
    const w = canvas.clientWidth;
    const h = canvas.clientHeight;
    if (canvas.width !== Math.round(w * dpr) || canvas.height !== Math.round(h * dpr)) {
      canvas.width = Math.round(w * dpr);
      canvas.height = Math.round(h * dpr);
    }
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    ctx.clearRect(0, 0, w, h);

    const dt = lastT ? Math.min(0.05, (now - lastT) / 1000) : 0;
    lastT = now;
    if (!topologyActive) phase += dt * (0.5 + sliderValue * 1.4);

    const amp = 5 + sliderValue * 30;
    const lobes = [3, 5, 7][harmonicStep] ?? 5;
    const t = phase;

    if (vessel === 'dry') {
      drawDry(ctx, w, h, t, amp, now);
      return;
    }

    const vesselSketch = vessel !== 'open';
    const box = vesselPath(ctx, w, h);

    ctx.save();
    if (vesselSketch) ctx.clip();

    // Ink wash: translucent pools under the line work
    const washCount = 5;
    for (let i = 0; i < washCount; i++) {
      const wx = box.x + box.w * (0.12 + 0.76 * hash(i + 1)) + Math.sin(t * 0.3 + i) * 18;
      const wy = box.y + box.h * (0.3 + 0.6 * hash(i + 11)) + Math.cos(t * 0.25 + i) * 10;
      const r = Math.max(box.w, box.h) * (0.2 + 0.18 * hash(i + 21));
      const g = ctx.createRadialGradient(wx, wy, 0, wx, wy, r);
      g.addColorStop(0, `rgba(${WASH}, ${0.16 + 0.1 * sliderValue})`);
      g.addColorStop(1, `rgba(${WASH}, 0)`);
      ctx.fillStyle = g;
      ctx.fillRect(box.x, box.y, box.w, box.h);
    }

    // Hand-drawn wave rows. Suit rotates the rows so folds run down the body.
    const rows = vessel === 'suit' ? 14 : 12;
    const vertical = vessel === 'suit';
    const length = vertical ? box.h : box.w;
    const span = vertical ? box.w : box.h;
    for (let r = 0; r < rows; r++) {
      const base = (span * (r + 0.5)) / rows;
      const pts: [number, number][] = [];
      const step = 6;
      for (let d = 0; d <= length; d += step) {
        const y = surfaceY(d, length, base, t, r, amp * (0.4 + 0.6 * (r / rows)), lobes);
        pts.push(vertical ? [box.x + y, box.y + d] : [box.x + d, box.y + y]);
      }
      const depth = r / rows;
      strokeLine(ctx, pts, 1.4 - depth * 0.6, 0.5 - depth * 0.28);
      // Second, offset pass gives the pencil double-line look
      strokeLine(
        ctx,
        pts.map(([x, y]) => [x + noise(y * 0.05 + r) * 2.4, y + 2.2 + noise(x * 0.05 + r) * 2]),
        0.7,
        0.22 - depth * 0.1
      );
    }

    // Ripples from the pad: loose, uneven rings
    const cx = box.x + box.w / 2;
    const cy = box.y + box.h / 2;
    ripples = ripples.filter((rp) => now - rp.born < 4200);
    for (const rp of ripples) {
      const age = (now - rp.born) / 4200;
      const radius = age * Math.max(box.w, box.h) * 0.6;
      for (let ring = 0; ring < 3; ring++) {
        const pts: [number, number][] = [];
        for (let a = 0; a <= Math.PI * 2 + 0.1; a += 0.12) {
          const rr = radius - ring * 14 + noise(a * 2 + ring * 4 + rp.born * 0.001) * 6;
          pts.push([cx + Math.cos(a) * rr, cy + Math.sin(a) * rr * 0.62]);
        }
        if (radius - ring * 14 > 0) strokeLine(ctx, pts, 1.1, (1 - age) * 0.5 * rp.strength);
      }
    }
    ctx.restore();

    // Vessel outline, drawn twice with a small wobble like a sketched edge
    if (vesselSketch) {
      for (let pass = 0; pass < 2; pass++) {
        ctx.save();
        ctx.translate(pass * 1.6, pass * -1.2);
        vesselPath(ctx, w, h);
        ctx.lineWidth = pass ? 0.8 : 1.6;
        ctx.strokeStyle = `rgba(${INK}, ${pass ? 0.3 : 0.55})`;
        ctx.stroke();
        ctx.restore();
      }
    }
  }

  // Dry: no water. Only the vibration pattern, as faint concentric tremor rings.
  function drawDry(ctx: CanvasRenderingContext2D, w: number, h: number, t: number, amp: number, now: number) {
    const cx = w / 2;
    const cy = h / 2;
    const rings = 9;
    for (let i = 1; i <= rings; i++) {
      const base = (Math.min(w, h) * 0.5 * i) / rings;
      const pts: [number, number][] = [];
      for (let a = 0; a <= Math.PI * 2 + 0.1; a += 0.1) {
        const tremor = Math.sin(a * (3 + harmonicStep * 2) + t * 1.2 - i * 0.5) * amp * 0.25;
        const hand = noise(a * 2 + i * 7 + t * 0.2) * 3;
        pts.push([cx + Math.cos(a) * (base + tremor + hand), cy + Math.sin(a) * (base + tremor + hand)]);
      }
      strokeLine(ctx, pts, 1.1, 0.42 - (i / rings) * 0.26);
    }
    ripples = ripples.filter((rp) => now - rp.born < 3000);
  }

  function loop(now: number) {
    draw(now);
    raf = requestAnimationFrame(loop);
  }

  onMount(() => {
    raf = requestAnimationFrame(loop);
    return () => cancelAnimationFrame(raf);
  });
</script>

<canvas bind:this={canvas} class="ocean-sketch" aria-hidden="true"></canvas>

<style>
  .ocean-sketch {
    display: block;
    width: 100%;
    height: 100%;
    pointer-events: none;
  }
</style>
