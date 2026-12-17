# 3D Terrain Generation with Perlin Noise

An endless flight over a 3D landscape generated from Perlin noise.

**Live demo:** https://itzsomnath.github.io/3D-Terrain-Perlin-Noise/

## Overview

A grid of points is lifted into hills and valleys by Perlin noise and drawn as a 3D mesh. Moving the noise offset every frame makes the terrain scroll towards the camera, like flying low over an endless landscape.

## Features

- Procedural terrain from 2D Perlin noise
- Wireframe mesh drawn with `TRIANGLE_STRIP`
- Continuous fly-over animation
- WebGL rendering in p5.js

## How it works

A 70 × 50 grid (20 px cells) stores a height for every point: `map(noise(xoff, yoff), 0, 1, -100, 100)`. Each frame the starting `yoff` moves by 0.1, the grid is tilted 60° with `rotateX(PI / 3)`, and each row is drawn as a triangle strip.

## Built with

- JavaScript
- [p5.js](https://p5js.org/) (WEBGL mode)
- HTML
- CSS

## Run it locally

1. Clone or download this repository.
2. Open `index.html` in a modern browser.

Or serve the folder, then open http://localhost:8000:

```bash
python3 -m http.server 8000
```

## Project structure

```text
3D-Terrain-Perlin-Noise/
├── index.html
├── style.css
├── sketch.js
└── README.md
```

## Credits

- Based on Coding Challenge #11 “3D Terrain Generation with Perlin Noise” by Daniel Shiffman — The Coding Train.

## Author

**Somnath Low**

- Portfolio: https://somnathlow.vercel.app
- GitHub: [@itzSomnath](https://github.com/itzSomnath)
