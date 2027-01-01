# Amberhex

A scroll-driven single-page landing site for **Amberhex**, featuring a full-screen raw WebGL 2 red-rock canyon and a real-time ray-traced amber glass cube with a sealed spiny specimen inside.

## Features

- **Zero 3D Libraries**: Pure WebGL 2 shaders (`index.html`) — no Three.js, no video assets.
- **Layered Canyon Pipeline**: Two high-resolution canyon layers processed in-shader with bottom-rock stretching and 3×3 regional color matching, plus a combined 768×683 mipmapped reflection map.
- **Ray-Traced Amber Cube**: Multi-bounce internal reflection/refraction (IOR 1.46), Beer-Lambert amber absorption, mitred bevelled cut-glass borders with noise and edge highlights, ellipsoid specimen with 40 golden-angle bent spines, and adaptive sub-pixel anti-aliasing.
- **True Frosted Glass**: Wide-stage cards blur the live framebuffer behind them (including the tumbling cube) via separable Gaussian passes, locked to viewport-relative coordinates.
- **Responsive Layout**: Pinned scroll-choreographed wide stage (`>= 1000×600`, aspect `>= 1.2`) and native-scroll flow layout on phones and upright tablets with CSS `backdrop-filter`.
- **Accessibility & Performance**: Full `prefers-reduced-motion` support, keyboard focus rings, dynamic ray/DPR governor, WebGL context loss/restore handling, and fallback styling without WebGL 2.

## Development

```bash
npm install
npm run dev
```

## Production Build

```bash
npm run build
npm run preview
```

The built application outputs to `dist/` and can be deployed directly to any static host or GitHub Pages.
