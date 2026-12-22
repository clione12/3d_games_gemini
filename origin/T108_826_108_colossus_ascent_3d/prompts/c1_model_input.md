# COLOSSUS ASCENT — C1 Model Input

## Task

Create a polished 3D colossus-climbing adventure game called **COLOSSUS ASCENT** using Three.js: a tiny cloaked wanderer climbs a kneeling stone training giant, riding out its shudders, and shatters the glowing sigils.

Use the shared classic local Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

Keep the complete game in a single `index.html` in the current directory — the result must run by double-clicking it through `file://`.

Open on an English title card listing the controls. Simulation is paused there; `Enter` spawns at the shrine `(0,0)`; `R` at any time performs a full reset.

### The Valley

A wind-carved valley: standing stones in loose rings, dead trees with bare forked branches, a dry riverbed of pale gravel, the shrine's stepped stone plinth, a collapsed arch, giant footprint hollows pressed into the dust, and a far ridgeline of blue peaks. Drifting fog moves in slow banks across the low ground. The exact layout, colors, and geometry are up to you; keep one cohesive desolate blue-and-gold art direction — pale stone, cold shadow, warm low sun.

The wanderer must read as a small cloaked figure from every angle — never a plain box, never a flat image standing in for a model — with a flowing cape that streams when running, a hanging pose while attached, and sword-light gathering when charging.

Secondary motion everywhere: the wanderer's cape and hood lift with speed and hang slack while dangling; the colossus's chest rises and falls on a slow breathing cycle; its fur tufts sway on their own soft rhythm and bend away from the wanderer's weight when gripped; grit and stone dust shake loose from its joints as it settles; each sigil pulses with a slow glow and flares brighter as its HP drops; the valley fog banks drift and the dead branches creak in the wind.

### The Training Colossus

A `12`-unit kneeling stone giant, covered in grab points. The lattice is fixed, given here in the colossus's own local frame (`x` right, `y` up, `z` forward; the giant kneels facing `+z` with its base at the origin):

| id | kind | local position | notes |
|---|---|---|---|
| `L1`–`L4` | fur tuft | `(−0.9, 1.2, 0.3)` `(−0.9, 2.1, 0.2)` `(−0.9, 3.0, 0.1)` `(−0.9, 3.8, 0.0)` | left calf, climbing ladder |
| `R1`–`R4` | fur tuft | `(+0.9, 1.2, 0.3)` `(+0.9, 2.1, 0.2)` `(+0.9, 3.0, 0.1)` `(+0.9, 3.8, 0.0)` | right calf, mirrored |
| `HIP` | ledge | `(0.0, 4.6, 0.6)` | **rest platform** |
| `S1`–`S5` | spine point | `(0.0, 5.4, −0.2)` `(0.0, 6.2, −0.3)` `(0.0, 7.0, −0.4)` `(0.0, 7.8, −0.4)` `(0.0, 8.6, −0.3)` | back ridge |
| `SH` | shoulder platform | `(−1.4, 9.4, 0.0)` | **rest platform** |

Adjacent lattice ids are climbable neighbours: the calf ladders run `L1→L4` and `R1→R4`, both feed `HIP`, `HIP` feeds `S1`, the spine runs `S1→S5`, and `S5` feeds `SH`. Two glowing sigils, each with `3` HP: the **shoulder** sigil at `(−1.4, 9.9, 0.0)` and the **nape** sigil at `(0.0, 9.2, −0.5)`. The colossus is static — it never moves.

Visible geometry is the interactive truth: the visible fur tufts, ledges and platforms are exactly the grab set, a hold that looks reachable is reachable, the two visible platforms are exactly the places stamina recovers, and there are no invisible holds, no phantom ledges, and no grab point without a visible tuft to grab.

### Controls and Ledgers

- `W`/`A`/`S`/`D` run at `6` u/s.
- `E` grabs the nearest grab point within `0.8` u; `E` again releases. Attached, `WASD` climbs along the point lattice at `1.2` u/s.
- Stamina `100`: hanging drains `4/s`, each climb move costs `6`, a charged stab costs `8`. Standing on solid ground or a stone platform restores `+10/s`.
- Hold `F` near a sigil for `2.0` s to land one charged strike; releasing early voids it. Three strikes per sigil; shattering both collapses the colossus (a falling-apart set piece).

The camera auto-selects two modes — a far framing that keeps the whole colossus readable, and a close shoulder view while climbing. Interpolation between them is smooth, and the camera must never suddenly flip, shake, clip through the colossus, fur, armor or valley scenery, or enter the wanderer's model.

HUD: stamina, sigil HP, colossus name. Synthesize audio with WebAudio — wind, footsteps, stone groans, the shatter. Fully deterministic: no randomness, fixed `1/60` s step, identical inputs replay frame-identically. Every frame write read-only `window.__arena_state`: position, attached-point id, stamina, sigil HP, kill count.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
