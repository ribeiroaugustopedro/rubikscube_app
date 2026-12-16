# Rubik's Cube Trainer

An interactive Rubik's Cube trainer that runs entirely in the browser, from 2x2 to 5x5.

**Live demo:** https://ribeiroaugustopedro.github.io/rubikscube_app/

## Features

- **Learn**
  - Lessons grouped by level (Basic / Intermediate / Advanced) for each cube size; levels
    not written yet show a short "coming soon" description.
  - 3x3 basic layer method (7 steps) and an intermediate CFOP path: direct cross, intuitive F2L
    and a 4-look last layer (2-look OLL + 2-look PLL); 2x2 (3 steps); 4x4 and 5x5 reduction;
    notation for every size.
  - A "Scramble" page that generates random scrambles for 2x2 to 5x5 and can show them on the cube.
  - Every case has a top-view diagram and a 3D replay with play, pause, step, jump-to-move
    and speeds from 0.25x to 3x.
  - Repeated algorithms are shown once, with ×n.
- **Focus (X-ray):** shows which pieces an algorithm really changes, which leave and come back,
  and which never move. Tap any piece to follow it.
- **Algorithms:** a sheet of every algorithm for the selected cube, with a study mode that hides them.
- **Practice:** a free cube with official scrambles, undo and keyboard controls.
- **Speedrun**
  - official-notation scrambles;
  - a WCA-style timer (15 s inspection, +2, DNF) with per-size best times;
  - an optimal 2x2 solution, a Kociemba 3x3 solution and a step-by-step method solution, with replay.
- **Magu:** an original cartoon mascot inspired by Pedro's ragdoll cat. She sits in a loaf pose holding
  a mini cube that mirrors the real one. She taps it on every move, watches the timer during speedruns
  and celebrates when the cube is solved.
- **Personalization:** cube-size filter, light and dark themes, PT-BR and EN, a selectable base color,
  face letters, and the Magu mascot on or off.

## How it works

The whole app is one self-contained `index.html`: no build step, backend or account.

- **Engine:** an NxN cubie model (2x2 to 5x5), with a position and an integer rotation matrix per piece.
  It supports face, wide (`Rw`/`r`), slice (`M E S`) moves and whole-cube rotations (`x y z`).
- **Solvers:** an optimal cross solver (pruning table), a stage-by-stage beginner-method 3x3 solver,
  an optimal 2x2 IDA* solver and the Kociemba two-phase 3x3 solver (cubejs, loaded lazily).
  4x4 and 5x5 have no solver yet: the solution undoes the scramble.
- **Rendering and animation:** three.js meshes with rounded cubies mirror the logical state. Each turn
  rotates a pivot group with easing, then updates the logical state; all inputs go through one queue,
  so turns never overlap.
- **Mascot:** Magu is an inline SVG driven by CSS classes. She taps the cube on each move, rotates her
  mini cube on whole-cube turns and celebrates when the cube is solved.
- **Routing:** URL hash (`#<lesson-id>`, `#algoritmos`, `#treino`, `#speedrun`).
- **Storage:** progress, preferences and best times live in `localStorage` (per browser).

Dependencies load from public CDNs, so the site needs internet access.

## Development

Edit `index.html`, commit and push to `main`; GitHub Pages redeploys automatically.

## Credits

- [three.js](https://threejs.org) (MIT), for 3D rendering.
- [cubejs](https://github.com/ldez/cubejs) (MIT), for the Kociemba two-phase 3x3 solver.
- Fonts: Inter and JetBrains Mono (Google Fonts).
- Mascot: original artwork inspired by Pedro's cat, Magu.

## License

[MIT](LICENSE)
