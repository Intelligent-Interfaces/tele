<script lang="ts">
  import { onMount } from 'svelte';

  interface Props {
    sliderValue: number;
    harmonicStep: number;
    impulsePressure: number;
    topologyActive: boolean;
    onload: () => void;
    onerror: () => void;
  }

  let { sliderValue, harmonicStep, impulsePressure, topologyActive, onload, onerror }: Props = $props();
  let canvas: HTMLCanvasElement;
  let lastImpulse = 0;
  let impulse = 0;

  $effect(() => {
    if (impulsePressure > 0.25 && lastImpulse <= 0.25) impulse = 1;
    lastImpulse = impulsePressure;
  });

  onMount(() => {
    const ctx = canvas.getContext('2d');
    const sample = document.createElement('canvas');
    const sampleCtx = sample.getContext('2d', { willReadFrequently: true });
    if (!ctx || !sampleCtx) {
      onerror();
      return;
    }

    const image = new Image();
    const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');
    let raf = 0;
    let phase = 0;
    let previous = 0;
    let lastFrame = 0;
    let width = 0;
    let height = 0;
    let sourceX = 0;
    let sourceY = 0;
    let sourceWidth = 0;
    let sourceHeight = 0;
    let points: { x: number; y: number; color: string; radius: number; offset: number; angle: number; edge: number }[] = [];

    function resize() {
      if (!ctx || !sampleCtx) return;
      width = canvas.clientWidth;
      height = canvas.clientHeight;
      if (!width || !height) return;
      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      canvas.width = Math.round(width * dpr);
      canvas.height = Math.round(height * dpr);
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

      const scale = Math.max(width * 1.11 / image.naturalWidth, height / image.naturalHeight);
      sourceWidth = width / scale;
      sourceHeight = height / scale;
      sourceX = (image.naturalWidth - sourceWidth) / 2;
      sourceY = (image.naturalHeight - sourceHeight) / 2;
      sample.width = 72;
      sample.height = Math.max(1, Math.min(96, Math.round(72 * height / width)));
      sampleCtx.drawImage(image, sourceX, sourceY, sourceWidth, sourceHeight, 0, 0, sample.width, sample.height);
      const pixels = sampleCtx.getImageData(0, 0, sample.width, sample.height).data;
      const luminance = (x: number, y: number) => {
        const i = (Math.max(0, Math.min(sample.height - 1, y)) * sample.width +
          Math.max(0, Math.min(sample.width - 1, x))) * 4;
        return (pixels[i] * 0.299 + pixels[i + 1] * 0.587 + pixels[i + 2] * 0.114) / 255;
      };
      const cellWidth = width / sample.width;
      const cellHeight = height / sample.height;
      points = [];
      for (let y = 0; y < sample.height; y++) {
        for (let x = 0; x < sample.width; x++) {
          const i = (y * sample.width + x) * 4;
          const seed = (x * 37 + y * 61) % 97;
          const gx = luminance(x + 1, y) - luminance(x - 1, y);
          const gy = luminance(x, y + 1) - luminance(x, y - 1);
          const edge = Math.min(1, Math.hypot(gx, gy) * 2);
          points.push({
            x: (x + 0.5 + ((seed % 7) - 3) * 0.06) * cellWidth,
            y: (y + 0.5 + ((seed % 11) - 5) * 0.04) * cellHeight,
            color: `rgb(${pixels[i]}, ${pixels[i + 1]}, ${pixels[i + 2]})`,
            radius: Math.min(cellWidth, cellHeight) * (0.4 + (seed % 7) * 0.045),
            offset: seed * 0.13,
            angle: Math.atan2(gx, -gy),
            edge
          });
        }
      }
      lastFrame = 0;
    }

    function waveOffset(y: number) {
      const amplitude = Math.min(width * 0.055, 9 + sliderValue * 25 + impulse * 16);
      const position = y / height * Math.PI * 2;
      return amplitude / 1.35 * (
        Math.sin(position * (1.3 + harmonicStep * 0.3) + phase * 2) +
        0.35 * Math.sin(position * 3.2 - phase * 1.3)
      );
    }

    function draw(now: number) {
      if (!ctx) return;
      if (lastFrame && now - lastFrame < 1000 / 30) {
        raf = requestAnimationFrame(draw);
        return;
      }
      lastFrame = now;
      const dt = previous ? Math.min((now - previous) / 1000, 0.05) : 0;
      previous = now;
      if (!topologyActive && !reducedMotion.matches) {
        phase += dt * (0.25 + sliderValue * 0.55);
        impulse *= Math.exp(-dt * 1.2);
      }
      ctx.clearRect(0, 0, width, height);
      if (sourceWidth && sourceHeight) {
        const bandHeight = 8;
        for (let y = 0; y < height; y += bandHeight) {
          const band = Math.min(bandHeight, height - y);
          const offset = waveOffset(y + band / 2);
          ctx.drawImage(image, sourceX - offset * sourceWidth / width,
            sourceY + y * sourceHeight / height, sourceWidth, band * sourceHeight / height,
            0, y, width, band + 0.5);
        }
      }
      ctx.fillStyle = 'rgba(5, 16, 22, 0.24)';
      ctx.fillRect(0, 0, width, height);

      ctx.globalAlpha = 0.78;
      for (const point of points) {
        const drift = Math.sin(phase + point.offset + point.y / height * (harmonicStep + 1));
        const spread = 2 + sliderValue * 8 + impulse * 12;
        const rx = point.radius * (1 + point.edge * 0.6 + impulse * 0.3);
        const ry = point.radius * (0.8 + (1 - point.edge) * 0.2);
        const swell = 0.3 * Math.sin(phase * 2 + point.offset);
        const ripple = 0.3 * Math.cos(phase * 1.6 + point.offset);
        const handle = 0.5523;
        ctx.fillStyle = point.color;
        ctx.save();
        ctx.translate(point.x + waveOffset(point.y) + Math.cos(point.angle) * drift * spread,
          point.y + Math.sin(point.angle) * drift * spread);
        ctx.rotate(point.angle);
        ctx.beginPath();
        ctx.moveTo(-rx, 0);
        ctx.bezierCurveTo(-rx * (1 + swell), -ry * handle, -rx * handle, -ry * (1 + ripple), 0, -ry);
        ctx.bezierCurveTo(rx * handle, -ry * (1 - ripple), rx * (1 + swell), -ry * handle, rx, 0);
        ctx.bezierCurveTo(rx * (1 - swell), ry * handle, rx * handle, ry * (1 + ripple), 0, ry);
        ctx.bezierCurveTo(-rx * handle, ry * (1 - ripple), -rx * (1 - swell), ry * handle, -rx, 0);
        ctx.closePath();
        ctx.fill();
        ctx.restore();
      }
      ctx.globalAlpha = 1;
      raf = requestAnimationFrame(draw);
    }

    image.onload = () => {
      resize();
      onload();
      raf = requestAnimationFrame(draw);
    };
    image.onerror = () => onerror();
    image.src = `${import.meta.env.BASE_URL}reef.png`;
    const observer = new ResizeObserver(() => {
      if (image.complete && image.naturalWidth) resize();
    });
    observer.observe(canvas);
    return () => {
      observer.disconnect();
      cancelAnimationFrame(raf);
      image.onload = null;
      image.onerror = null;
    };
  });
</script>

<canvas bind:this={canvas} aria-hidden="true"></canvas>

<style>
  canvas {
    display: block;
    width: 100%;
    height: 100%;
  }
</style>
