# REDLINE — Automotive Empire

A cinematic, mobile-friendly incremental car empire game, built as a standalone web application.

**Play:** https://redline-car-empire.onrender.com

## Gameplay

- Rev the engine for cash. Consecutive taps increase the combo multiplier.
- Tune with intake, ECU, turbo and racing engine upgrades.
- Progress through eight fictional car tiers with escalating horsepower and income.
- Expand five passive-income businesses; receive up to six hours of capped offline earnings (30% of passive income).
- Enter animated quarter-mile races with win odds influenced by horsepower.
- Prestige at £1,000,000 for a permanent +50% income multiplier per prestige level.
- Change showroom paint, drag the 3D car to rotate it, and toggle automatic rotation.
- Save automatically in the browser using localStorage.

## Visual presentation

A detailed 3D Ferrari 458 Italia demonstration model is displayed using Three.js, physically based materials, dynamic lighting, shadows, environment reflections and a custom showroom. The **same sample model** is used for the fictional progression tiers; this is not yet a garage with eight distinct licensed vehicle models. Cinematic photographic fallbacks and dealership image cards are fetched from Unsplash.

The 3D scene requires WebGL and an internet connection to retrieve the Three.js modules, Draco decoder and model. The photo fallback is shown if rendering or the 3D asset fails to load. Performance is capped at 1.8 device-pixel ratio to support mobile GPUs.

**Model attribution:** Ferrari 458 Italia model by [vicent091036](https://sketchfab.com/vicent091036), distributed in the [official Three.js car materials demo](https://threejs.org/examples/webgl_materials_car.html). Engine and showroom functionality implemented independently. Do not assume the 3D asset can be redistributed outside of its original license; review the original terms before shipping a commercial title.

**Photography:** demonstration photos loaded from [Unsplash](https://unsplash.com/), served externally with photo identifiers. Images illustrate the mood and do **not** depict the exact fictional car tier listed in the game.

## Hosting

This repository is deployed as a static site on Render. Changes to the main branch trigger automatic builds.

- Build command: `echo Ready`
- Publish directory: `.`
- Entry point: `index.html`
- No backend, accounts, API keys or database are necessary for this version.

## Running locally

Open `index.html` using a local static file server (ES modules and external assets require a modern browser). For example:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Limitations / next steps

- Browser saves are per-device and can be lost when site data is cleared.
- Racing is simulated, not a real-time driving physics engine.
- The sample showroom car is shared between progression tiers.
- Car customization currently changes only paint; there are no individual vehicle body kits or interiors.
- No cloud account, leaderboard, real-time multiplayer or asset licensing pipeline yet.

For a production-quality photorealistic release, use licensed and optimized vehicle models with unique materials, animations and LODs, plus authenticated cloud saves.
