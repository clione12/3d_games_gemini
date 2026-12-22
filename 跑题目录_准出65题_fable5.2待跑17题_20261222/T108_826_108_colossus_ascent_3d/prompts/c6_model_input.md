# COLOSSUS ASCENT — C6 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`, the valley, the training colossus, the walker, the shake economy, the kneeler, the armored colossus with its plate order, stamina/sigils, the cameras, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the sand swimmer.

### The Swimmer

A `20`-unit serpentine colossus circles beneath a dune lake on a fixed `30`-second circuit. Its back — an archipelago of five stone platforms and three sigils along the spine — surfaces for only `8` seconds each cycle.

The cycle is a fixed phase table keyed to the circuit clock `t ∈ [0, 30)`:

| phase | window | spine state |
|---|---|---|
| surfacing | `t ∈ [0, 1)` | rising, still unboardable |
| **surfaced** | `t ∈ [1, 9)` | **boardable — the 8-second window** |
| tell | `t ∈ [7, 9)` | still boardable, but the spine visibly sinks — the two-second warning |
| submerging | `t ∈ [9, 10)` | anyone still attached is thrown clear for `15` HP |
| submerged | `t ∈ [10, 30)` | nothing boardable; the colossus is a moving swell under the sand |

The five spine platforms and three sigils, in the swimmer's local frame along its spine axis (`z` runs head to tail):

| id | kind | local position |
|---|---|---|
| `D1`–`D5` | spine platform | `(0.0, 0.9, +4.0)` `(0.0, 1.1, +2.0)` `(0.0, 1.2, 0.0)` `(0.0, 1.1, −2.0)` `(0.0, 0.9, −4.0)` |
| sigil `head` | sigil | `(0.0, 1.4, +5.2)` |
| sigil `mid` | sigil | `(0.0, 1.6, 0.0)` |
| sigil `tail` | sigil | `(0.0, 1.4, −5.2)` |

Adjacent platforms are one climb move apart; each sigil is reachable from its nearest platform. Board within the window or take `15` HP falling into the sand and wait for the next surfacing. Shattering all three strands it on the shore.

Visible geometry is the interactive truth: only the visibly surfaced spine is boardable — a platform still under the sand cannot be gripped even if its position is known.

The standing rule holds on this colossus: **while attached, zero relative slip between the player and the mount point; the world may lurch, the sword in your hand may not drift.**

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
