# WebGL Flow Simulation

Interactive WebGL fluid simulation with a Canvas 2D character grid overlay. Two themes included.

**Live demo:** https://yazelin.github.io/webgl-flow-simulation/

## Themes

| Dark | Light |
|------|-------|
| Black background | Off-white background |
| `mix-blend-mode: screen` | `filter: invert(1)` + `mix-blend-mode: multiply` |
| Neon fluid streaks | Ink-on-paper fluid |
| Blue-white characters | Dark-navy characters |

## How it works

Three canvas layers stacked on top of each other:

```
Layer 3 — WebGL (Navier-Stokes fluid simulation)
Layer 2 — Canvas 2D (CHINGTECH character grid)
Layer 1 — Solid background color
```

### Fluid simulation (WebGL)

Based on [PavelDoGreat/WebGL-Fluid-Simulation](https://github.com/PavelDoGreat/WebGL-Fluid-Simulation) (MIT License).

Implements an incompressible Navier-Stokes solver on the GPU:
- Curl / vorticity confinement
- Divergence + Jacobi pressure iterations
- Velocity & dye advection

### Character grid (Canvas 2D)

Cells of size 22×22px, each holding one character from `CHINGTECH`.  
On mouse move: nearby cells activate and alpha rises to ~0.75.  
Each frame: alpha decays by `dt × 0.62`.

## Credits

Fluid simulation: [Pavel Dobryakov](https://github.com/PavelDoGreat/WebGL-Fluid-Simulation) — MIT License
