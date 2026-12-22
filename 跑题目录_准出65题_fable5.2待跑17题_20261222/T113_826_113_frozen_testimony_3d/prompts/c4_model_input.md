# FROZEN TESTIMONY — C4 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`, the manor and all eighteen testimonies, the 6×3 board with submission, collapse, and contradiction marker, the journal, cameras, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the corridor mirrors.

### Mirror Silhouettes

A tall mirror stands in each corridor. Within `2` units of a mirror, `Q` cycles a "time view" — the mirror replays that slot's **corridor** as a frozen silhouette tableau. Five fixed scenes:

- 19:00 — the butler crossing with a tray, making for the kitchen.
- 19:20 — the doctor heading for the study stairs.
- 19:40 — the lady walking toward the drawing room.
- 20:00 — the gardener carrying a pail toward the kitchen.
- 20:20 — the guest stepping toward the garden door.

Each scene shows that person **moving toward the room they occupy in that slot** — the tableau names both the walker and the door they are making for, so it corroborates one cell of the board. The mirrors never contradict the testimonies; they are a second, slower route to facts the eighteen testimonies already settle, which is why removing one later costs no solvability. Every viewed scene logs a "seen heading for" entry in the journal — naming the person, the slot, and the room — usable by the contradiction marker like any testimony. Beyond `2` units from a mirror the time view does not open. The world itself stays frozen throughout — the mirror is a window onto fixed moments, and its surface keeps a faint sheen.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
