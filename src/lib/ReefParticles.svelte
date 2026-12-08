<script lang="ts">
  import { onMount } from 'svelte';

  interface Props {
    sliderValue: number;
    impulsePressure: number;
    topologyActive: boolean;
    onready: () => void;
    onerror: (message: string) => void;
  }

  let { sliderValue, impulsePressure, topologyActive, onready, onerror }: Props = $props();
  let canvas: HTMLCanvasElement;

  const vertexSource = `#version 300 es
    precision highp float;
    uniform vec2 resolution;
    uniform vec2 attractor;
    uniform float phase;
    uniform float strength;
    uniform float pixelRatio;
    out float energy;

    void main() {
      float id = float(gl_VertexID);
      vec2 seed = fract(vec2(id * 0.61803398875, id * 0.75487766625));
      vec2 base = seed * resolution;
      vec2 delta = attractor - base;
      float radius = max(1.0, length(delta));
      float influence = exp(-radius / (min(resolution.x, resolution.y) * 0.28));
      vec2 direction = delta / radius;
      vec2 tangent = vec2(-direction.y, direction.x);
      float radialPhase = phase * 1.4 + id * 0.13;
      float orbitPhase = phase + id * 0.07;
      vec2 displacement = influence * strength * (
        direction * (0.7 + 0.3 * sin(radialPhase)) + tangent * cos(orbitPhase) * 0.7
      );
      vec2 velocity = direction * (0.42 * cos(radialPhase)) - tangent * (0.7 * sin(orbitPhase));
      vec2 position = (base + displacement) / resolution;
      gl_Position = vec4(position.x * 2.0 - 1.0, 1.0 - position.y * 2.0, 0.0, 1.0);
      gl_PointSize = (1.3 + influence * 1.5) * pixelRatio;
      energy = influence * min(1.0, length(velocity));
    }
  `;

  const fragmentSource = `#version 300 es
    precision mediump float;
    in float energy;
    out vec4 color;

    void main() {
      float distanceFromCenter = length(gl_PointCoord - vec2(0.5));
      float opacity = (1.0 - smoothstep(0.2, 0.5, distanceFromCenter)) * (0.18 + energy * 0.38);
      vec3 pigment = mix(vec3(0.45, 0.85, 0.91), vec3(1.0, 0.8, 0.53), energy);
      color = vec4(pigment, opacity);
    }
  `;

  onMount(() => {
    const gl = canvas.getContext('webgl2', { alpha: true, premultipliedAlpha: false });
    if (!gl) {
      onerror('WebGL 2 is unavailable');
      return;
    }

    function compile(type: number, source: string) {
      if (!gl) return null;
      const shader = gl.createShader(type);
      if (!shader) {
        onerror('Could not create a reef shader');
        return null;
      }
      gl.shaderSource(shader, source);
      gl.compileShader(shader);
      if (!gl.getShaderParameter(shader, gl.COMPILE_STATUS)) {
        onerror(`Reef shader compilation failed: ${gl.getShaderInfoLog(shader)}`);
        gl.deleteShader(shader);
        return null;
      }
      return shader;
    }

    const vertex = compile(gl.VERTEX_SHADER, vertexSource);
    const fragment = compile(gl.FRAGMENT_SHADER, fragmentSource);
    if (!vertex || !fragment) {
      if (vertex) gl.deleteShader(vertex);
      if (fragment) gl.deleteShader(fragment);
      return;
    }
    const program = gl.createProgram();
    if (!program) {
      gl.deleteShader(vertex);
      gl.deleteShader(fragment);
      onerror('Could not create a reef shader program');
      return;
    }
    gl.attachShader(program, vertex);
    gl.attachShader(program, fragment);
    gl.linkProgram(program);
    gl.deleteShader(vertex);
    gl.deleteShader(fragment);
    if (!gl.getProgramParameter(program, gl.LINK_STATUS)) {
      onerror(`Reef shader linking failed: ${gl.getProgramInfoLog(program)}`);
      gl.deleteProgram(program);
      return;
    }

    const uniforms = {
      resolution: gl.getUniformLocation(program, 'resolution'),
      attractor: gl.getUniformLocation(program, 'attractor'),
      phase: gl.getUniformLocation(program, 'phase'),
      strength: gl.getUniformLocation(program, 'strength'),
      pixelRatio: gl.getUniformLocation(program, 'pixelRatio')
    };
    const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');
    let pointerX: number | null = null;
    let pointerY: number | null = null;
    let width = 0;
    let height = 0;
    let dpr = 1;
    let phase = 0;
    let previous = 0;
    let raf = 0;

    function resize() {
      if (!gl) return;
      width = canvas.clientWidth;
      height = canvas.clientHeight;
      dpr = Math.min(window.devicePixelRatio || 1, 2);
      canvas.width = Math.round(width * dpr);
      canvas.height = Math.round(height * dpr);
      gl.viewport(0, 0, canvas.width, canvas.height);
    }
    function move(event: PointerEvent) {
      if (topologyActive || reducedMotion.matches) return;
      pointerX = event.clientX;
      pointerY = event.clientY;
    }
    function lost(event: Event) {
      event.preventDefault();
      cancelAnimationFrame(raf);
      onerror('Reef shader graphics context was lost');
    }
    function draw(now: number) {
      if (!gl) return;
      const dt = previous ? Math.min((now - previous) / 1000, 0.05) : 0;
      previous = now;
      if (!topologyActive && !reducedMotion.matches) phase += dt * (0.4 + sliderValue);
      gl.clearColor(0, 0, 0, 0);
      gl.clear(gl.COLOR_BUFFER_BIT);
      if (width > 0 && height > 0) {
        gl.useProgram(program);
        gl.uniform2f(uniforms.resolution, width, height);
        gl.uniform2f(uniforms.attractor, pointerX ?? width / 2, pointerY ?? height / 2);
        gl.uniform1f(uniforms.phase, phase);
        gl.uniform1f(uniforms.strength, 12 + sliderValue * 32 + impulsePressure * 25);
        gl.uniform1f(uniforms.pixelRatio, dpr);
        gl.enable(gl.BLEND);
        gl.blendFunc(gl.SRC_ALPHA, gl.ONE_MINUS_SRC_ALPHA);
        gl.drawArrays(gl.POINTS, 0, 12000);
      }
      raf = requestAnimationFrame(draw);
    }

    const observer = new ResizeObserver(resize);
    observer.observe(canvas);
    resize();
    window.addEventListener('pointermove', move);
    canvas.addEventListener('webglcontextlost', lost);
    onready();
    raf = requestAnimationFrame(draw);
    return () => {
      cancelAnimationFrame(raf);
      observer.disconnect();
      window.removeEventListener('pointermove', move);
      canvas.removeEventListener('webglcontextlost', lost);
      gl.deleteProgram(program);
    };
  });
</script>

<canvas bind:this={canvas} aria-hidden="true"></canvas>

<style>
  canvas {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
  }
</style>
