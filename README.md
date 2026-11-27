# Ring Sort 3D

A color-sorting ring puzzle game. Real Three.js scene (torus geometry, physical
materials, shadow-mapped lighting) — not a CSS/2D approximation.

## Run it

No build step, no dependencies to install — it's a single self-contained
`index.html` (Three.js r149 is inlined directly into the file).

```
python3 -m http.server 8744
```

Then open `http://localhost:8744`.

## How it plays

- Rods start with rings of mixed colors stacked on them, plus a couple of
  empty rods as workspace.
- Tap a rod to lift its top ring, tap another rod to place it — or drag the
  ring directly to a new rod.
- A move is only legal onto an empty rod, or one whose top ring already
  matches the color you're moving.
- Clear a rod down to a single color and a gold star appears on it.
- Sort every color onto its own rod to win the level. Levels add more colors
  (up to 8) as you progress.

## Structure

Everything lives in `index.html`:
- Pure game-logic functions (scramble/legalMove/isSolved/etc.) are
  engine-agnostic — they operate on plain arrays, no Three.js dependency.
- The rendering layer builds the scene, meshes, camera, lighting, and
  raycasting-based input on top of that state.
- Each rod has an invisible hit-cylinder (sized to the ring stack, not the
  full rod) used for click/tap/drag detection — this was a deliberate fix
  for front-row pegs occluding raycasts meant for the back row in a
  multi-row layout.

## Notes

This was prototyped inside the `helium-war/game-service` repo's session
scratchpad and moved here once it was working, since it's a standalone game
client with no relationship to that backend service.
