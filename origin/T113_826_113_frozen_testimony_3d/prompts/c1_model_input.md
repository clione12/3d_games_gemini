# FROZEN TESTIMONY — C1 Model Input

## Task

Create a polished 3D deduction game called **FROZEN TESTIMONY** using Three.js: a country manor where time has stopped — six people stand frozen mid-gesture — and you walk the frozen rooms gathering physical testimony.

Use the shared classic local Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

Keep the complete game in a single `index.html` in the current directory — the result must run by double-clicking it through `file://`.

Open on an English title card showing the game name and controls. Simulation is paused there; `Enter` enters the hall; `R` at any time performs a full reset to the title card.

### The Frozen Manor

Six rooms: hall (west, ground), drawing room (west, ground), kitchen (east, ground), garden conservatory (outside), piano room (west, upper), study (east, upper).

Furnish each room richly: a chandelier over the hall stair, a grand piano with a raised lid, an ink desk with a blotter and candlestick, a tea tray by the drawing-room hearth, a bread oven and a flour-dusted kitchen block, greenhouse benches with potted ferns, and tall corridor mirrors in carved frames. Every prop must read as a recognizable 3D object from any angle — a real piano with legs, lid and keyboard, a real chandelier with arms and candles — **never plain boxes and never flat images standing in for models**. The exact layout, colors, and geometry are up to you; keep one cohesive, cold-moonlight art direction — snow-blue window light, warm candle pools, dark waxed wood.

Six people — the butler, the lady, the doctor, the maid, the guest, and the gardener — each stands frozen in a distinct pose at their 20:20 position. Each must read as a person from every angle — head, torso in period dress, arms caught mid-gesture, legs — never a plain box and never a billboard. Only the people are frozen: candle flames still flicker on a fixed sine of the clock, snow still drifts past the windows on fixed paths, dust motes turn in the window light, and the mirrors still gleam.

Visible geometry is exactly the interactive truth: a piece of evidence glows only within the `3`-unit radius that is actually examinable, the furniture blocks you exactly where it appears, and there are no invisible walls and no phantom examine zones.

### Investigating

`W`/`A`/`S`/`D` walk at `2.5` units/s; evidence glows within `3` units; `E` examines it into your journal (`J`). Six pieces of testimony are examinable, each stating one fixed fact:

1. One sheet of music on the piano stand at 19:00 — **only the lady** was in the piano room at 19:00.
2. The diary ink in the study was still wet at 19:20 and the same cigar scent hung there at 19:40 — the **doctor** was in the study at 19:20 **and had not left it by 19:40**.
3. An unbroken line of flour prints ran from the kitchen door across both 19:20 and 19:40 — **only the maid** was in the kitchen at 19:20, and **only the maid** at 19:40.
4. The hall clock was wound at 19:20 and the hall lamp trimmed at 19:40, both by the same hand — the **butler** was in the hall at 19:20 **and** at 19:40.
5. Two teacups on the drawing-room tray at 19:40 — the **lady and the guest** were both in the drawing room at 19:40.
6. The garden gate was latched from the inside at 19:20, and no fresh footprints lay in the garden at 19:40 — the **gardener** was in the garden at 19:20, and **nobody** was in the garden at 19:40.

The journal ends with one sample question: "Who was playing at 19:00?" — a dropdown; choosing the lady shows a CORRECT banner, anyone else shows WRONG.

The opening night closes when all six testimonies are in the journal and the sample question is answered: answering it correctly shows a `NIGHT ONE OPENED` card listing the six testimonies collected, while a wrong pick shows `INQUIRY STALLED` and lets you choose again. `Enter` from either card restarts the walk with the journal cleared, and `R` returns to the title card.

### HUD, Audio, Determinism, State

HUD: a testimony counter reading `6 collected`. A chase camera follows smoothly and must never suddenly flip, shake, clip through furniture, walls or the frozen figures, or enter the player model. Synthesize audio with WebAudio — footsteps, page turns, a slow pendulum clock. Fully deterministic: no randomness, fixed `1/60` s step, identical inputs replay frame-identically. Every frame write the key state into read-only `window.__arena_state`: position, examined evidence IDs, journal contents, and the sample-answer record.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
