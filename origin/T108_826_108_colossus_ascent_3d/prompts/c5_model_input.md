# COLOSSUS ASCENT — C5 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`, the valley, the training colossus, the walker, the shake economy, the kneeler with its bait window, stamina/sigils, the cameras, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the armored colossus.

### The Armored

A `16`-unit giant plated with `6` armor slabs, each slab taking `4` charged strikes. The plating opens strictly bottom-up: an upper slab's grab points activate only after the slab below it shatters and peels off, exposing fresh fur points beneath. The climb route is the demolition order.

The six slabs and what each unlocks, in the armored colossus's local frame:

| slab | position | HP | unlocks on shatter |
|---|---|---|---|
| `P1` left shin | `(−1.0, 1.4, 0.4)` | 4 | fur holds `F1` `(−1.0, 2.0, 0.3)`, `F2` `(−1.0, 2.8, 0.2)` |
| `P2` right shin | `(+1.0, 1.4, 0.4)` | 4 | fur holds `F3` `(+1.0, 2.0, 0.3)`, `F4` `(+1.0, 2.8, 0.2)` |
| `P3` left thigh | `(−1.1, 3.6, 0.3)` | 4 | fur holds `F5` `(−1.1, 4.4, 0.2)`, `F6` `(−1.1, 5.2, 0.1)` |
| `P4` right thigh | `(+1.1, 3.6, 0.3)` | 4 | fur holds `F7` `(+1.1, 4.4, 0.2)`, `F8` `(+1.1, 5.2, 0.1)` |
| `P5` belly | `(0.0, 6.4, 0.5)` | 4 | **hip platform** `HP2` `(0.0, 7.2, 0.5)` |
| `P6` chest | `(0.0, 8.6, 0.6)` | 4 | spine holds `G1`–`G3` `(0.0, 9.4, −0.3)` `(0.0, 10.6, −0.4)` `(0.0, 11.8, −0.3)` and **crown platform** `CR2` `(0.0, 12.8, −0.1)` |

`P1`/`P2` are reachable from the ground; `P3` needs `F1` or `F2`, `P4` needs `F3` or `F4`, `P5` needs any thigh hold, `P6` needs `HP2`. Three sigils: **chest** `(0.0, 9.1, 0.6)` behind `P6`, **back** `(0.0, 10.6, −0.6)` on the spine, **crown** `(0.0, 13.3, −0.1)`.

Visible geometry is the interactive truth: an intact slab visibly covers the fur beneath it and cannot be gripped; the moment it peels off, the fur it hid becomes visible and grippable in the same frame. A full-run stamina budget is part of the design — worked example: 24 slab strikes + 9 sigil strikes = 33 charged stabs at `8` each = `264`, 12 climb moves at `6` each = `72`, and about `60` s of hanging at `4`/s = `240`, for `576` total — plan on about five full stone-platform rests.

The standing rule holds on this colossus: **while attached, zero relative slip between the player and the mount point; the world may lurch, the sword in your hand may not drift.**

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
