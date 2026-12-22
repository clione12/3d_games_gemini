# COLOSSUS ASCENT — C4 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`, the valley, the training colossus and walker, the shake economy with warning glow, stamina/sigils/agitation, the cameras, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the kneeler and its bait window.

### The Kneeler

A `14`-unit hammering colossus. Stand on the ground directly in front of it for `2` s and it commits to a stomp: `1.5` s wind-up, then it kneels for `4` s, then rises. While kneeling, its forearm becomes a ramp and the **shoulder sigils are reachable only in the kneel window**; standing, they are gated off. Being inside the `3`-unit impact zone when the hammer lands costs `25` HP. The play is bait-and-board: draw the stomp, sprint up the arm.

The lattice, in the kneeler's local frame (`x` right, `y` up, `z` forward, base at origin):

| id | kind | local position | availability |
|---|---|---|---|
| `A1`–`A3` | forearm hold | `(1.1, 1.6, 2.4)` `(1.3, 2.9, 1.7)` `(1.5, 4.1, 1.0)` | **kneel window only** |
| `SHL` | shoulder platform | `(−1.6, 6.2, 0.2)` | **rest platform**, kneel window only |
| `SHR` | shoulder platform | `(+1.6, 6.2, 0.2)` | **rest platform**, kneel window only |
| `N1`–`N3` | nape hold | `(0.0, 7.0, −0.5)` `(0.0, 7.9, −0.6)` `(0.0, 8.8, −0.5)` | always |
| `CR` | crown ledge | `(0.0, 9.6, −0.2)` | **rest platform**, always |

Neighbours: `A1→A2→A3` feeds both `SHL` and `SHR`; either shoulder feeds `N1`; `N1→N3` feeds `CR`. Three sigils: **left shoulder** `(−1.6, 6.7, 0.2)` and **right shoulder** `(+1.6, 6.7, 0.2)` — both gated to the kneel window — and **crown** `(0.0, 10.1, −0.2)`, always open.

The stomp cycle is a fixed state machine, not a timer: `bait 2.0 s` on the ground in front → `wind-up 1.5 s` → `kneel 4.0 s` → `rise 1.2 s` → ready again. Leaving the bait zone during the 2 s cancels it.

Visible geometry is the interactive truth on this colossus too: gated holds are visibly inert while the giant stands (dark, no rim light) and visibly live during the kneel, so what looks grabbable is grabbable and nothing is grabbable without looking it.

The standing rule holds on this colossus: **while attached, zero relative slip between the player and the mount point; the world may lurch, the sword in your hand may not drift.**

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
