# Rubik's Cube Trainer

An interactive Rubik's Cube trainer that runs entirely in the browser.

**Live demo:** https://ribeiroaugustopedro.github.io/rubikscube_app/

## Features

- Lessons for the 3x3 beginner method (7 steps), an intermediate 4-look last layer
  (2-look OLL + 2-look PLL, 16 algorithms) and the 2x2 (3 steps).
- A 3D cube that plays every algorithm, with play, pause, step and speed controls.
- Diagrams of every case.
- An algorithm sheet with a study mode that hides the algorithms.
- An X-ray **Focus** mode that shows which pieces an algorithm changes, which leave and come back,
  and which never move; tap a piece to follow it.
- A **Speedrun** tab with:
  - official-notation scrambles;
  - a WCA-style timer with 15 s inspection, +2 and DNF;
  - an optimal 2x2 solution, a Kociemba 3x3 solution and a step-by-step beginner-method solution, with replay.
- A cube-size filter (2x2 to 5x5), light and dark themes, PT-BR and EN, and a selectable base color.

## How it works

The whole app is one self-contained `index.html`: no build step, backend or account.

- **Engine:** an NxN cubie model (position + integer rotation matrix per piece) supporting face,
  wide, slice moves and whole-cube rotations.
- **Solvers:** an optimal cross solver (pruning table), a stage-by-stage beginner-method 3x3 solver,
  an optimal 2x2 IDA* solver and the Kociemba two-phase 3x3 solver (cubejs, loaded lazily).
- **Rendering:** three.js meshes mirror the logical state; each move animates on a pivot group.
- **Routing:** URL hash (`#<lesson-id>`, `#algoritmos`, `#treino`, `#speedrun`).
- **Storage:** progress, preferences and best times live in `localStorage` (per browser).

Dependencies load from public CDNs, so the site needs internet access.

## Development

Edit `index.html`, commit and push to `main`; GitHub Pages redeploys automatically.

## Credits

- [three.js](https://threejs.org) (MIT), for 3D rendering.
- [cubejs](https://github.com/ldez/cubejs) (MIT), for the Kociemba two-phase 3x3 solver.
- Fonts: Inter and JetBrains Mono (Google Fonts).

## License

[MIT](LICENSE)
