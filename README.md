# Lily

An interactive 3D WebGL particle and line-art flower scene in a single HTML file that procedurally generates lilies, a wilting lily, a bud, leaves, stems, fine surface hairs, and connecting depth-offset threads, animated with shader flow ripples, subtle grain shimmer, and smooth pointer/time rotation.

## How It Works

### 1. Procedural Botanical Geometry (`frame`, `petalSurface`, `addPetal`, `addStamens`, `addLily`, `addLeaf`, `addBud`, `addStem`, `buildScene`)
- Builds a local orthonormal frame (`frame`) from a center and axis vector to place flowers, buds, leaves, and stems in 3D space.
- Evaluates curved, twisted, and ruffled petal surfaces (`petalSurface`) with edge/tip hair segments (`HAIR`), nectar/crimson/pink/pale/deep gradients, and dark spots (`addPetal`), plus seven stamen/pistil filaments with anthers/stigmas (`addStamens`).
- Assembles three main lilies (`addLily`), one drooping wilted lily (`wilt: true`), a ribbed bud (`addBud`), five leaves (`addLeaf`), curved stems (`addStem`), and up to `6,000` faint connecting line pairs (`CONN`) sampled across nearby vertical bins (`surfSamples`).

### 2. WebGL Shaders & Depth/Blend Passes (`VS`, `FS`, `frameLoop`)
- Packs point and line vertices (`position`, `color`, `vector`, `seed`, `flag`) into static WebGL buffers (`PTS`, `HAIR`, `CONN`) and renders them with a single vertex/fragment shader pair (`VS` / `FS`).
- Applies multi-frequency sinusoidal `flow` displacement, per-vertex grain shimmer, animated hair sway (`uHair`), and perspective division (`w = 6.0 - q.z`).
- Draws opaque points first (`gl.POINTS` with depth writing enabled), then blends semi-transparent connecting threads (`gl.LINES`, `uAlpha = 0.2`) and slightly depth-biased hairs (`uBias = 0.004`, `uAlpha = 0.7`) with depth writes disabled.

## Controls

- **Pointer movement**: Smoothly tilts and pans the view (`mouse.x` / `mouse.y`) combined with gentle time-based oscillation.
- **`Space`**: Pause / resume animation time `t`.

## Requirements

- Any modern web browser with WebGL support (runs directly from the standalone HTML file with no external dependencies).

## Usage

Open the HTML file directly in a browser, or serve it over a local static server.

## Aperçu

![Aperçu](Imgs/preview.png)
