<script lang="ts">
  import { onMount } from 'svelte';

  export type SteeredTheme =
    | 'platinum'
    | 'ivory'
    | 'coral'
    | 'sky'
    | 'sage'
    | 'terracotta'
    | 'frost'
    | 'slate'
    | 'porcelain';

  interface Props {
    theme?: SteeredTheme;
    sliderValue?: number;       // 0..1 (from left pill continuous fader: steers neural ode speed & flow)
    topologyActive?: boolean;   // from center pill latch: locks hysteresis memory & petal limit cycles
    harmonicStep?: number;      // 0, 1, 2 (from small pill: 3, 5, or 7 petal symmetry)
    impulsePressure?: number;   // 0..1 (from squircle momentary pad: fires petal potentials)
    resonanceLatched?: boolean; // from right pill latch: latches high harmonic resonance & audio drone
    compact?: boolean;
    dropletActive?: boolean;    // true when controller and dockbar are condensed into droplets
    droplet1X?: number;         // controller droplet spatial coordinate
    droplet1Y?: number;
    droplet1Pressure?: number;
    droplet2X?: number;         // dockbar droplet spatial coordinate
    droplet2Y?: number;
    droplet2Pressure?: number;
    dropletX?: number;
    dropletY?: number;
    dropletPressure?: number;
  }

  let {
    theme = 'sage',
    sliderValue = 0.35,
    topologyActive = false,
    harmonicStep = 1,
    impulsePressure = 0,
    resonanceLatched = false,
    compact = false,
    dropletActive = false,
    droplet1X = undefined,
    droplet1Y = undefined,
    droplet1Pressure = 0,
    droplet2X = undefined,
    droplet2Y = undefined,
    droplet2Pressure = 0,
    dropletX = 0,
    dropletY = 0,
    dropletPressure = 0
  }: Props = $props();

  let canvas: HTMLCanvasElement;
  let animId: number;

  // Web Audio Bio-Drone Engine
  let audioCtx: AudioContext | null = null;
  let masterGain: GainNode | null = null;
  let droneFilter: BiquadFilterNode | null = null;
  let oscPrimary: OscillatorNode | null = null;
  let oscHarmonic: OscillatorNode | null = null;
  let oscSub: OscillatorNode | null = null;
  let audioRunning = false;

  function initAudio() {
    if (audioRunning || typeof window === 'undefined') return;
    try {
      const AudioClass = window.AudioContext || (window as unknown as { webkitAudioContext: typeof AudioContext }).webkitAudioContext;
      if (!AudioClass) return;
      audioCtx = new AudioClass();
      const now = audioCtx.currentTime;

      masterGain = audioCtx.createGain();
      masterGain.gain.setValueAtTime(0.0001, now);
      masterGain.connect(audioCtx.destination);

      droneFilter = audioCtx.createBiquadFilter();
      droneFilter.type = 'lowpass';
      droneFilter.frequency.setValueAtTime(280, now);
      droneFilter.Q.setValueAtTime(3.0, now);
      droneFilter.connect(masterGain);

      const baseFreq = 55.0; // A1 warm bio-drone

      oscPrimary = audioCtx.createOscillator();
      oscPrimary.type = 'sine';
      oscPrimary.frequency.setValueAtTime(baseFreq, now);
      const g1 = audioCtx.createGain();
      g1.gain.setValueAtTime(0.32, now);
      oscPrimary.connect(g1);
      g1.connect(droneFilter);
      oscPrimary.start();

      oscHarmonic = audioCtx.createOscillator();
      oscHarmonic.type = 'triangle';
      oscHarmonic.frequency.setValueAtTime(baseFreq * 1.498, now);
      const g2 = audioCtx.createGain();
      g2.gain.setValueAtTime(0.18, now);
      oscHarmonic.connect(g2);
      g2.connect(droneFilter);
      oscHarmonic.start();

      oscSub = audioCtx.createOscillator();
      oscSub.type = 'sine';
      oscSub.frequency.setValueAtTime(baseFreq * 0.5, now);
      const gSub = audioCtx.createGain();
      gSub.gain.setValueAtTime(0.35, now);
      oscSub.connect(gSub);
      gSub.connect(droneFilter);
      oscSub.start();

      masterGain.gain.setTargetAtTime(0.18, now + 0.1, 1.2);
      audioRunning = true;
    } catch {
      // AudioContext unavailable or restricted
    }
  }

  function ensureAudio() {
    if (!audioRunning) initAudio();
    if (audioCtx && audioCtx.state === 'suspended') {
      audioCtx.resume();
    }
  }

  // Curated color themes matching all TeleBar hardware variants
  const colorThemes: Record<string, {
    inkPrimary: [number, number, number];
    inkSecondary: [number, number, number];
    inkPotential: [number, number, number];
    isocline: [number, number, number, number];
    gridCross: [number, number, number, number];
  }> = {
    sage: {
      inkPrimary: [44, 53, 49],
      inkSecondary: [110, 142, 134],
      inkPotential: [160, 192, 185],
      isocline: [110, 142, 134, 45],
      gridCross: [110, 142, 134, 75]
    },
    terracotta: {
      inkPrimary: [36, 26, 24],
      inkSecondary: [196, 77, 59],
      inkPotential: [224, 122, 95],
      isocline: [196, 77, 59, 50],
      gridCross: [196, 77, 59, 85]
    },
    coral: {
      inkPrimary: [48, 32, 32],
      inkSecondary: [224, 122, 95],
      inkPotential: [244, 162, 97],
      isocline: [224, 122, 95, 45],
      gridCross: [224, 122, 95, 75]
    },
    sky: {
      inkPrimary: [28, 40, 48],
      inkSecondary: [95, 130, 148],
      inkPotential: [56, 189, 248],
      isocline: [95, 130, 148, 45],
      gridCross: [95, 130, 148, 80]
    },
    frost: {
      inkPrimary: [32, 38, 44],
      inkSecondary: [143, 160, 181],
      inkPotential: [14, 165, 233],
      isocline: [143, 160, 181, 40],
      gridCross: [143, 160, 181, 75]
    },
    ivory: {
      inkPrimary: [45, 42, 38],
      inkSecondary: [180, 150, 110],
      inkPotential: [210, 180, 140],
      isocline: [180, 150, 110, 40],
      gridCross: [180, 150, 110, 70]
    },
    platinum: {
      inkPrimary: [28, 32, 36],
      inkSecondary: [196, 77, 59],
      inkPotential: [120, 135, 150],
      isocline: [120, 135, 150, 40],
      gridCross: [196, 77, 59, 80]
    },
    slate: {
      inkPrimary: [28, 40, 48],
      inkSecondary: [95, 130, 148],
      inkPotential: [150, 185, 202],
      isocline: [95, 130, 148, 45],
      gridCross: [95, 130, 148, 75]
    },
    porcelain: {
      inkPrimary: [42, 38, 38],
      inkSecondary: [160, 145, 145],
      inkPotential: [200, 185, 185],
      isocline: [160, 145, 145, 40],
      gridCross: [160, 145, 145, 70]
    }
  };

  onMount(() => {
    const ctx = canvas.getContext('2d');
    if (!ctx) return;

    let dpr = Math.min(window.devicePixelRatio || 2, 2);
    let w = 0;
    let h = 0;

    // Load M.C. Escher drawing hands lithographic field
    let escherLoaded = false;
    let escherImg = new Image();
    let escherCanvas = document.createElement('canvas');
    let escherCtx = escherCanvas.getContext('2d');
    let escherData: ImageData | null = null;

    escherImg.onload = () => {
      escherCanvas.width = escherImg.width;
      escherCanvas.height = escherImg.height;
      if (escherCtx) {
        escherCtx.drawImage(escherImg, 0, 0);
        escherData = escherCtx.getImageData(0, 0, escherImg.width, escherImg.height);
        escherLoaded = true;
      }
    };
    escherImg.src = '/mc_escher_hands.jpg';

    // 2D Spatial Petaloid Hysteresis Lattice
    const cellSize = 24;
    let gridCols = 0;
    let gridRows = 0;
    let hystState: Float32Array = new Float32Array(0);

    function initHysteresis() {
      gridCols = Math.ceil(w / cellSize) + 1;
      gridRows = Math.ceil(h / cellSize) + 1;
      hystState = new Float32Array(gridCols * gridRows);
    }

    function sampleHysteresis(x: number, y: number): number {
      if (gridCols === 0 || gridRows === 0) return 0;
      const gx = x / cellSize;
      const gy = y / cellSize;
      const c0 = Math.max(0, Math.min(gridCols - 2, Math.floor(gx)));
      const r0 = Math.max(0, Math.min(gridRows - 2, Math.floor(gy)));
      const c1 = c0 + 1;
      const r1 = r0 + 1;
      const fx = gx - c0;
      const fy = gy - r0;

      const idx00 = r0 * gridCols + c0;
      const idx10 = r0 * gridCols + c1;
      const idx01 = r1 * gridCols + c0;
      const idx11 = r1 * gridCols + c1;

      const top = hystState[idx00] * (1 - fx) + hystState[idx10] * fx;
      const btm = hystState[idx01] * (1 - fx) + hystState[idx11] * fx;
      return top * (1 - fy) + btm * fy;
    }

    // Continuous Neural ODE State (Liquid Time-Constant)
    let neuralX = 0.1;
    let neuralY = 0.0;
    const baseTau = 1.35;
    const coupling = 1.85;

    // Fluid agents & blooming petal potentials
    const numAgents = 680;
    interface Agent {
      x: number;
      y: number;
      trail: Array<{ x: number; y: number }>;
      speed: number;
      life: number;
      maxLife: number;
      weight: number;
      localHysteresis: number;
      petalAlignment: number;
    }

    interface PetalPotential {
      x: number;
      y: number;
      radius: number;
      maxRadius: number;
      speed: number;
      life: number;
      decay: number;
      intensity: number;
      petals: number;
      rotation: number;
      spin: number;
    }

    let agents: Agent[] = [];
    let potentials: PetalPotential[] = [];

    function resetAgent(a: Agent) {
      a.x = Math.random() * w;
      a.y = Math.random() * h;
      a.speed = 1.1 + Math.random() * 1.5;
      a.life = 160 + Math.random() * 260;
      a.maxLife = a.life;
      a.weight = 0.38 + Math.random() * 0.7;
      a.localHysteresis = 0;
      a.petalAlignment = 0;
      a.trail = [];
      for (let k = 0; k < 5; k++) {
        a.trail.push({ x: a.x, y: a.y });
      }
    }

    function initAgents() {
      agents = [];
      for (let i = 0; i < numAgents; i++) {
        const a: Agent = {
          x: 0,
          y: 0,
          trail: [],
          speed: 1,
          life: 200,
          maxLife: 200,
          weight: 0.5,
          localHysteresis: 0,
          petalAlignment: 0
        };
        resetAgent(a);
        agents.push(a);
      }
    }

    function spawnPetalPotential(x: number, y: number, intensity: number) {
      // Harmonic petal count: 0 -> 3 petals, 1 -> 5 petals, 2 -> 7 petals
      const petalCounts = [3, 5, 7];
      const count = petalCounts[harmonicStep] || 5;

      potentials.push({
        x,
        y,
        radius: 6,
        maxRadius: 180 * intensity + 90,
        speed: 4.0 + intensity * 2.0,
        life: 1.0,
        decay: 0.015,
        intensity,
        petals: count,
        rotation: Math.random() * Math.PI * 2,
        spin: (Math.random() > 0.5 ? 1 : -1) * 0.005
      });
    }

    // Direct canvas tactile pointer tracking
    let isInteracting = false;
    let pointerPos = { x: 0, y: 0 };
    let pointerIntensity = 0;
    let prevImpulse = 0;
    let prevD1Press = 0;
    let prevD2Press = 0;

    function handlePointerDown(e: PointerEvent) {
      ensureAudio();
      isInteracting = true;
      const rect = canvas.getBoundingClientRect();
      pointerPos.x = e.clientX - rect.left;
      pointerPos.y = e.clientY - rect.top;
      spawnPetalPotential(pointerPos.x, pointerPos.y, 1.0);
    }

    function handlePointerMove(e: PointerEvent) {
      const rect = canvas.getBoundingClientRect();
      pointerPos.x = e.clientX - rect.left;
      pointerPos.y = e.clientY - rect.top;
    }

    function handlePointerUp() {
      isInteracting = false;
    }

    canvas.addEventListener('pointerdown', handlePointerDown);
    window.addEventListener('pointermove', handlePointerMove);
    window.addEventListener('pointerup', handlePointerUp);

    function resize() {
      if (!canvas) return;
      const rect = canvas.getBoundingClientRect();
      w = rect.width;
      h = rect.height;
      canvas.width = w * dpr;
      canvas.height = h * dpr;
      ctx?.setTransform(1, 0, 0, 1, 0, 0);
      ctx?.scale(dpr, dpr);
      initHysteresis();
      if (agents.length === 0) initAgents();
    }

    resize();
    window.addEventListener('resize', resize);

    let flowZ = 0;

    // Render loop
    function render() {
      if (!ctx || !canvas) return;
      flowZ += 0.0016;

      const pal = colorThemes[theme] || colorThemes.sage;

      const effD1X = droplet1X ?? dropletX ?? (w * 0.5);
      const effD1Y = droplet1Y ?? dropletY ?? (h * 0.42);
      const effD1Press = droplet1Pressure || dropletPressure || 0;

      const effD2X = droplet2X ?? (w * 0.5);
      const effD2Y = droplet2Y ?? (h * 0.60);
      const effD2Press = droplet2Pressure || 0;

      // 1. TeleBar & Dual Droplets impulse integration
      if (impulsePressure > 0.05 && prevImpulse <= 0.05) {
        spawnPetalPotential(w * 0.5, h * 0.5, Math.min(1.0, impulsePressure * 1.5));
        ensureAudio();
      }
      prevImpulse = impulsePressure;

      if (dropletActive) {
        if (effD1Press > 0.05 && prevD1Press <= 0.05) {
          spawnPetalPotential(effD1X, effD1Y, Math.min(1.0, effD1Press * 1.5));
          ensureAudio();
        }
        if (effD2Press > 0.05 && prevD2Press <= 0.05) {
          spawnPetalPotential(effD2X, effD2Y, Math.min(1.0, effD2Press * 1.3));
          ensureAudio();
        }
      }
      prevD1Press = effD1Press;
      prevD2Press = effD2Press;

      // Pointer tactile intensity
      if (isInteracting) {
        pointerIntensity = Math.min(1.0, pointerIntensity + 0.09);
        if (Math.random() < 0.16) {
          spawnPetalPotential(pointerPos.x, pointerPos.y, pointerIntensity);
        }
      } else {
        pointerIntensity = Math.max(0.0, pointerIntensity - 0.035);
      }

      const activeDropletStim = dropletActive ? Math.max(effD1Press, effD2Press) : 0;
      const totalStimulus = Math.max(pointerIntensity, impulsePressure, activeDropletStim);

      // 2. Advance Continuous Neural ODE (Liquid Time-Constant)
      // Slider value accelerates neural plasticity and flow velocity
      const effTau = baseTau / (0.6 + sliderValue * 2.6 + totalStimulus * 1.8);
      const dt = 0.016;
      const dxdt = (-neuralX + Math.tanh(coupling * neuralY + totalStimulus * 1.4)) / effTau;
      const dydt = (-neuralY + Math.tanh(-coupling * neuralX)) / effTau;
      neuralX += dxdt * dt * 4.0;
      neuralY += dydt * dt * 4.0;

      // 3. Audio Drone Real-time Modulation
      if (audioRunning && droneFilter && oscPrimary && oscHarmonic && audioCtx) {
        const now = audioCtx.currentTime;
        const targetCutoff = 220 + sliderValue * 1400 + totalStimulus * 1800 + (resonanceLatched ? 600 : 0);
        droneFilter.frequency.setTargetAtTime(targetCutoff, now, 0.06);
        droneFilter.Q.setTargetAtTime(resonanceLatched ? 7.5 : 2.5 + totalStimulus * 3.0, now, 0.06);

        const drift = Math.sin(flowZ * 3.0) * 1.5 + (sliderValue - 0.5) * 6.0;
        oscPrimary.frequency.setTargetAtTime(55.0 + drift, now, 0.08);
        oscHarmonic.frequency.setTargetAtTime(55.0 * 1.498 + drift * 1.4, now, 0.08);
      }

      // 4. Update 2D Spatial Petaloid Hysteresis Lattice
      // If topologyActive is true, hysteresis retention is enhanced and threshold lowered
      const alphaUpper = topologyActive ? 0.20 : 0.28;
      const betaLower = topologyActive ? -0.15 : -0.22;
      const decayRate = topologyActive ? 0.998 : 0.994;

      const petalCounts = [3, 5, 7];
      const petalK = petalCounts[harmonicStep] || 5;

      for (let r = 0; r < gridRows; r++) {
        for (let c = 0; c < gridCols; c++) {
          const idx = r * gridCols + c;
          const cx = c * cellSize;
          const cy = r * cellSize;
          let drive = 0;

          // Pointer & Dual Droplet flux
          if (totalStimulus > 0.01) {
            if (dropletActive) {
              const d1Dist = Math.hypot(cx - effD1X, cy - effD1Y);
              if (d1Dist < 240) {
                const th = Math.atan2(cy - effD1Y, cx - effD1X);
                const petalMod = 0.72 + 0.38 * Math.pow(Math.abs(Math.cos((petalK / 2) * th)), 1.5);
                const effR = 210 * petalMod;
                if (d1Dist < effR) drive += (1.0 - d1Dist / effR) * (effD1Press || 0.4) * 1.5;
              }
              const d2Dist = Math.hypot(cx - effD2X, cy - effD2Y);
              if (d2Dist < 190) {
                drive += (1.0 - d2Dist / 190) * (effD2Press || 0.3) * 1.2;
              }
            } else {
              const tx = isInteracting ? pointerPos.x : w * 0.5;
              const ty = isInteracting ? pointerPos.y : h * 0.5;
              const dx = cx - tx;
              const dy = cy - ty;
              const d = Math.hypot(dx, dy);
              if (d < 240) {
                const th = Math.atan2(dy, dx);
                const petalMod = 0.72 + 0.38 * Math.pow(Math.abs(Math.cos((petalK / 2) * th)), 1.5);
                const effR = 210 * petalMod;
                if (d < effR) drive += (1.0 - d / effR) * totalStimulus * 1.6;
              }
            }
          }

          // Petal wavefront flux
          for (const pot of potentials) {
            const dx = cx - pot.x;
            const dy = cy - pot.y;
            const d = Math.hypot(dx, dy);
            const th = Math.atan2(dy, dx) - pot.rotation;
            const lobe = Math.pow(Math.abs(Math.cos((pot.petals / 2) * th)), 1.5);
            const petR = pot.radius * (0.68 + 0.38 * lobe);
            const ringDist = Math.abs(d - petR);
            if (ringDist < 24) drive += (1.0 - ringDist / 24) * pot.life * 0.9;
          }

          // Hysteresis Schmitt-trigger
          let s = hystState[idx];
          if (drive > alphaUpper) {
            s = Math.min(1.0, s + (1.0 - s) * 0.22);
          } else if (drive < betaLower) {
            s = Math.max(-1.0, s + (-1.0 - s) * 0.22);
          } else {
            s *= decayRate;
          }
          hystState[idx] = s;
        }
      }

      // 5. Paper Trail Fade
      // Clear with ultra-low alpha to leave silky continuous filaments
      ctx.fillStyle = 'rgba(242, 244, 239, 0.08)';
      ctx.fillRect(0, 0, w, h);

      // 6. Draw Subtle Registration Grid
      ctx.lineWidth = 0.55;
      ctx.strokeStyle = `rgba(${pal.gridCross[0]}, ${pal.gridCross[1]}, ${pal.gridCross[2]}, ${pal.gridCross[3] / 255})`;
      const step = 4;
      const cSize = 2.5;
      for (let r = 2; r < gridRows - 2; r += step) {
        for (let c = 2; c < gridCols - 2; c += step) {
          const x = c * cellSize;
          const y = r * cellSize;
          ctx.beginPath();
          ctx.moveTo(x - cSize, y);
          ctx.lineTo(x + cSize, y);
          ctx.moveTo(x, y - cSize);
          ctx.lineTo(x, y + cSize);
          ctx.stroke();
        }
      }

      // 7. Draw Abstract Petal Vein Isoclines (Topology / Memory domains)
      ctx.lineWidth = 0.5;
      for (let r = 1; r < gridRows - 2; r += 2) {
        for (let c = 1; c < gridCols - 2; c += 2) {
          const idx = r * gridCols + c;
          const hVal = hystState[idx];
          if (hVal > 0.1) {
            const alpha = Math.min(0.35, hVal * 0.45);
            ctx.strokeStyle = `rgba(${pal.inkSecondary[0]}, ${pal.inkSecondary[1]}, ${pal.inkSecondary[2]}, ${alpha})`;
            const cx = c * cellSize;
            const cy = r * cellSize;
            const rLen = hVal * 12.0;

            const eps = 12.0;
            const hR = sampleHysteresis(cx + eps, cy);
            const hD = sampleHysteresis(cx, cy + eps);
            const angle = Math.atan2(hD - hVal, hR - hVal) + Math.PI / 2;

            ctx.beginPath();
            ctx.moveTo(cx - Math.cos(angle) * rLen, cy - Math.sin(angle) * rLen);
            ctx.lineTo(cx + Math.cos(angle) * rLen, cy + Math.sin(angle) * rLen);
            ctx.stroke();
          }
        }
      }

      // 8. Update & Draw Blooming Petal Potentials
      for (let i = potentials.length - 1; i >= 0; i--) {
        const pot = potentials[i];
        pot.radius += pot.speed;
        pot.life -= pot.decay;
        pot.rotation += pot.spin;

        if (pot.life > 0) {
          ctx.save();
          ctx.translate(pot.x, pot.y);

          const pAlpha = pot.life * 0.85 * pot.intensity;
          const steps = 64;

          // Outer petal contour
          ctx.beginPath();
          for (let s = 0; s <= steps; s++) {
            const a = (Math.PI * 2 / steps) * s;
            const th = a - pot.rotation;
            const lobe = Math.pow(Math.abs(Math.cos((pot.petals / 2) * th)), 1.5);
            const rPet = pot.radius * (0.68 + 0.38 * lobe);
            const px = Math.cos(a) * rPet;
            const py = Math.sin(a) * rPet;
            if (s === 0) ctx.moveTo(px, py);
            else ctx.lineTo(px, py);
          }
          ctx.closePath();
          ctx.lineWidth = 1.0 * pot.life;
          ctx.strokeStyle = `rgba(${pal.inkSecondary[0]}, ${pal.inkSecondary[1]}, ${pal.inkSecondary[2]}, ${pAlpha})`;
          ctx.stroke();

          // Inner corolla echo
          const echoR = pot.radius * 0.7;
          if (echoR > 6) {
            ctx.beginPath();
            for (let s = 0; s <= steps; s++) {
              const a = (Math.PI * 2 / steps) * s;
              const th = a - pot.rotation;
              const lobe = Math.pow(Math.abs(Math.cos((pot.petals / 2) * th)), 1.5);
              const rPet = echoR * (0.68 + 0.38 * lobe);
              const px = Math.cos(a) * rPet;
              const py = Math.sin(a) * rPet;
              if (s === 0) ctx.moveTo(px, py);
              else ctx.lineTo(px, py);
            }
            ctx.closePath();
            ctx.lineWidth = 0.55 * pot.life;
            ctx.strokeStyle = `rgba(${pal.inkPotential[0]}, ${pal.inkPotential[1]}, ${pal.inkPotential[2]}, ${pAlpha * 0.6})`;
            ctx.stroke();
          }

          // Radial veins
          ctx.lineWidth = 0.5 * pot.life;
          ctx.strokeStyle = `rgba(${pal.inkSecondary[0]}, ${pal.inkSecondary[1]}, ${pal.inkSecondary[2]}, ${pAlpha * 0.5})`;
          for (let k = 0; k < pot.petals; k++) {
            const a = pot.rotation + (Math.PI * 2 / pot.petals) * k;
            const rOuter = pot.radius * 1.06;
            const rInner = rOuter * 0.28;
            ctx.beginPath();
            ctx.moveTo(Math.cos(a) * rInner, Math.sin(a) * rInner);
            ctx.lineTo(Math.cos(a) * rOuter, Math.sin(a) * rOuter);
            ctx.stroke();
          }

          ctx.restore();
        }

        if (pot.life <= 0 || pot.radius >= pot.maxRadius) {
          potentials.splice(i, 1);
        }
      }

      // 8b. Draw Couder Faraday wavefield vibrations under skating droplets
      if (dropletActive) {
        ctx.lineWidth = 1.0;
        // Controller droplet vibration rings
        const rVib1 = 28 + Math.sin(flowZ * 14.0) * 4.0;
        ctx.beginPath();
        ctx.arc(effD1X, effD1Y, rVib1, 0, Math.PI * 2);
        ctx.strokeStyle = `rgba(${pal.inkPotential[0]}, ${pal.inkPotential[1]}, ${pal.inkPotential[2]}, 0.42)`;
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(effD1X, effD1Y, rVib1 * 1.5, 0, Math.PI * 2);
        ctx.strokeStyle = `rgba(${pal.inkPotential[0]}, ${pal.inkPotential[1]}, ${pal.inkPotential[2]}, 0.20)`;
        ctx.stroke();

        // Dockbar droplet vibration rings
        const rVib2 = 24 + Math.cos(flowZ * 16.0) * 3.5;
        ctx.beginPath();
        ctx.arc(effD2X, effD2Y, rVib2, 0, Math.PI * 2);
        ctx.strokeStyle = `rgba(${pal.inkSecondary[0]}, ${pal.inkSecondary[1]}, ${pal.inkSecondary[2]}, 0.38)`;
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(effD2X, effD2Y, rVib2 * 1.45, 0, Math.PI * 2);
        ctx.strokeStyle = `rgba(${pal.inkSecondary[0]}, ${pal.inkSecondary[1]}, ${pal.inkSecondary[2]}, 0.18)`;
        ctx.stroke();
      }

      // 9. Update & Draw High-Resolution Petaloid Filaments
      for (const a of agents) {
        a.trail.shift();
        a.trail.push({ x: a.x, y: a.y });

        // Continuous Neural ODE flow field
        const normX = (a.x / w - 0.5) * 3.0;
        const normY = (a.y / h - 0.5) * 3.0;
        let vx = (neuralY - normY) * 0.38;
        let vy = -(neuralX - normX) * 0.38;

        // Fluid turbulence
        const angle = (Math.sin(a.x * 0.003 + flowZ) + Math.cos(a.y * 0.003 + flowZ * 1.2)) * Math.PI * 2.0;
        vx += Math.cos(angle) * 0.95;
        vy += Math.sin(angle) * 0.95;

        // Optical attraction to M.C. Escher drawing hands
        if (escherLoaded && escherData) {
          const eW = escherData.width;
          const eH = escherData.height;
          const imgAspect = eW / eH;
          const screenAspect = w / h;
          let targetW, targetH, offX, offY;

          if (screenAspect > imgAspect) {
            targetH = h * 0.85;
            targetW = targetH * imgAspect;
          } else {
            targetW = w * 0.85;
            targetH = targetW / imgAspect;
          }
          offX = (w - targetW) * 0.5;
          offY = (h - targetH) * 0.5;

          const ix = Math.floor(((a.x - offX) / targetW) * eW);
          const iy = Math.floor(((a.y - offY) / targetH) * eH);

          if (ix >= 0 && ix < eW && iy >= 0 && iy < eH) {
            const idx = (iy * eW + ix) * 4;
            const darkness = 1.0 - (escherData.data[idx] + escherData.data[idx + 1] + escherData.data[idx + 2]) / (3 * 255);
            vx += (darkness - 0.36) * 1.6;
            vy += (darkness - 0.36) * 1.6;
          }
        }

        // Hysteresis domain wall circulation (Hamiltonian phase loop)
        const eps = 12.0;
        const hC = sampleHysteresis(a.x, a.y);
        const hR = sampleHysteresis(a.x + eps, a.y);
        const hD = sampleHysteresis(a.x, a.y + eps);
        const gradX = (hR - hC) / eps;
        const gradY = (hD - hC) / eps;
        vx += -gradY * 3.6;
        vy += gradX * 3.6;
        a.localHysteresis = Math.max(0, hC);

        // Petaloid harmonic steering around touch / dock / skating droplets
        if (totalStimulus > 0.01) {
          if (dropletActive) {
            const dx1 = a.x - effD1X;
            const dy1 = a.y - effD1Y;
            const dist1 = Math.hypot(dx1, dy1);
            if (dist1 < 240 && dist1 > 1) {
              const th1 = Math.atan2(dy1, dx1);
              const petalHarmonic = Math.cos((petalK / 2) * th1);
              const force1 = (1.0 - dist1 / 240) * (effD1Press || 0.4) * 3.8;
              vx += (-dy1 / dist1) * force1 * (0.8 + petalHarmonic * 0.4);
              vy += (dx1 / dist1) * force1 * (0.8 + petalHarmonic * 0.4);
            }
            const dx2 = a.x - effD2X;
            const dy2 = a.y - effD2Y;
            const dist2 = Math.hypot(dx2, dy2);
            if (dist2 < 200 && dist2 > 1) {
              const force2 = (1.0 - dist2 / 200) * (effD2Press || 0.3) * 3.2;
              vx += (-dy2 / dist2) * force2 * 0.9;
              vy += (dx2 / dist2) * force2 * 0.9;
            }
          } else {
            const tx = isInteracting ? pointerPos.x : w * 0.5;
            const ty = isInteracting ? pointerPos.y : h * 0.5;
            const dx = a.x - tx;
            const dy = a.y - ty;
            const dist = Math.hypot(dx, dy);
            if (dist < 260 && dist > 1) {
              const th = Math.atan2(dy, dx);
              const petalHarmonic = Math.cos((petalK / 2) * th);
              const force = (1.0 - dist / 260) * totalStimulus * 4.2;
              const tangForce = (-dy / dist) * force * (0.8 + petalHarmonic * 0.4);
              const radForce = (dx / dist) * force * (0.2 + petalHarmonic * 0.3);
              vx += tangForce + radForce;
              vy += (dx / dist) * force * (0.8 + petalHarmonic * 0.4) + (dy / dist) * force * (0.2 + petalHarmonic * 0.3);
              a.petalAlignment = Math.min(1.0, a.petalAlignment + 0.2);
            }
          }
        }

        // Potential wavefront push
        for (const pot of potentials) {
          const dx = a.x - pot.x;
          const dy = a.y - pot.y;
          const dist = Math.hypot(dx, dy);
          const th = Math.atan2(dy, dx) - pot.rotation;
          const lobe = Math.pow(Math.abs(Math.cos((pot.petals / 2) * th)), 1.5);
          const petR = pot.radius * (0.68 + 0.38 * lobe);
          if (Math.abs(dist - petR) < 22) {
            const nx = dx / (dist || 1);
            const ny = dy / (dist || 1);
            vx += nx * 2.4 * pot.life;
            vy += ny * 2.4 * pot.life;
            a.petalAlignment = Math.min(1.0, a.petalAlignment + pot.life * 0.5);
          }
        }

        // Advance position with liquid time-constant
        const stepSpeed = a.speed * (0.8 + sliderValue * 1.6);
        a.x += vx * stepSpeed;
        a.y += vy * stepSpeed;
        a.life -= 1;
        a.petalAlignment *= 0.98;

        if (a.life <= 0 || a.x < -20 || a.x > w + 20 || a.y < -20 || a.y > h + 20) {
          resetAgent(a);
        }

        // Render smooth Catmull-Rom spline trail
        const lifeRatio = a.life / a.maxLife;
        const excitation = Math.max(a.localHysteresis, a.petalAlignment);
        const baseAlpha = lifeRatio * 0.65;

        let r, g, b, alpha;
        if (excitation > 0.08) {
          const t = Math.min(1.0, excitation * 1.5);
          r = Math.round(pal.inkPrimary[0] + (pal.inkSecondary[0] - pal.inkPrimary[0]) * t);
          g = Math.round(pal.inkPrimary[1] + (pal.inkSecondary[1] - pal.inkPrimary[1]) * t);
          b = Math.round(pal.inkPrimary[2] + (pal.inkSecondary[2] - pal.inkPrimary[2]) * t);
          alpha = Math.min(0.9, baseAlpha * (1 + t * 0.5));
        } else {
          r = pal.inkPrimary[0];
          g = pal.inkPrimary[1];
          b = pal.inkPrimary[2];
          alpha = baseAlpha * 0.85;
        }

        ctx.beginPath();
        const p0 = a.trail[0];
        const p1 = a.trail[1] || p0;
        const p2 = a.trail[2] || p1;
        const p3 = a.trail[3] || p2;
        ctx.moveTo(p0.x, p0.y);
        ctx.bezierCurveTo(p1.x, p1.y, p2.x, p2.y, p3.x, p3.y);
        ctx.lineWidth = a.weight * (1.0 + excitation * 0.5);
        ctx.strokeStyle = `rgba(${r}, ${g}, ${b}, ${alpha})`;
        ctx.stroke();
      }

      animId = requestAnimationFrame(render);
    }

    render();

    return () => {
      cancelAnimationFrame(animId);
      window.removeEventListener('resize', resize);
      canvas.removeEventListener('pointerdown', handlePointerDown);
      window.removeEventListener('pointermove', handlePointerMove);
      window.removeEventListener('pointerup', handlePointerUp);
      if (audioCtx && audioCtx.state !== 'closed') {
        audioCtx.close();
      }
    };
  });
</script>

<div class="steered-viewport" class:compact>
  <canvas bind:this={canvas} class="steered-canvas"></canvas>
</div>

<style>
  .steered-viewport {
    position: relative;
    width: 100%;
    height: 100%;
    overflow: hidden;
    background: transparent;
    border: none;
    box-shadow: none;
    box-sizing: border-box;
    cursor: crosshair;
  }

  .steered-canvas {
    width: 100%;
    height: 100%;
    display: block;
    pointer-events: auto;
  }
</style>
