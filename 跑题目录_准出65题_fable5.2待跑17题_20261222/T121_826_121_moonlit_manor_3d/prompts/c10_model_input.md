# MOONLIT MANOR — C10 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/`R`/`T` ×12, WASD/Shift/Ctrl movement and the follow camera, the manor shell, stairs, doors, and two-class furniture (identical in all three manors), the guard loops and pause sweeps at 2.2 m/s with the recomputed planner card, the vision model (60° cone at 14 m, 7 m against a crouched thief in shadow; fill 0.8 s, drain 0.5/s; contact catch), the three-class occlusion, footstep noise (radii 8/3/1.5) and rings, the full state machine with labels, stones (3 per attempt, 5–14 m, 8 m landing noise, 8 s look), the shadow zones with crouch-halving (guard 7 m, camera 4 m), cameras (45°, 8 m, ±60°/6 s clock-locked sweep, 1.5 s detection) and the persistent alarm flag, the breaker blackout (60 s, clock-synced restore, 2 m flip noise), the eight collectibles, three-slot backpack and loot bag, the wall-safe dial (36°/s, order/direction rules, 15 s budget, ±5.4° stop window, 3 s reseat cooldown), the prize slot, the 90 s getaway and MANOR CLEARED card with GHOST tag, CAUGHT handling, the HUD, the WebAudio set, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round binds everything into one Legend Night — three manors, one run, one score.

### The Night (bind)

CHANGE: from the title card, `Enter` starts the **Legend Night** — Manor I HOLLOWBROOK HOUSE, then Manor II MARLOWE GALLERY, then Manor III VALE OBSERVATORY, chained by a 3-second coach transition card. Each manor runs its own clock from zero with its own tables below; the shell, stairs, doors, and furniture plan are the same as Manor I. Loot bag at `(-13, 1.5)` and east gate at `(13, 0)` in every manor. Getting caught during the night ends the night: the score screen shows what was earned, and the manors left unvisited are lost.

**Manor II — MARLOWE GALLERY.** Guards (2.0 m/s loops, recomputed to 2.2 by the standing tuning):
- MOTT (F1): A(−1,5) t=0 pause 6 → B(−1,0) 8.5 pause 2 → C(−7,0) 13.5 pause 6 → D(−7,−5) 22.0 pause 8 → E(−7,0) 32.5 → F(−1,0) 35.5 pause 6 → A 44.0 pause 16 → closes at 60.
- VANE (F2): C(5,0) t=0 pause 8 → D(5,5) 10.5 pause 6 → E(5,0) 19.0 → F(−7,0) 25.0 pause 4 → A(−7,5) 31.5 pause 8 → B(−7,0) 42.0 pause 3 → C 51.0 pause 9 → closes at 60.
- Cameras (4): F1 at (−6,−7.7), (1,−7.7), (7,−7.7), all base 0°; F2 at (−9.7,0), base 90°.
- Breakers: (9.7,−5) F1; (3,7.7) F2; (0,−7.7) F3.
- Shadow zones: F1 `x∈[−10,−2], z∈[2,8]`; F2 `x∈[1,10], z∈[−8,−2]`; F3 `x∈[−10,−2], z∈[−8,0]`.
- Collectibles: (−12,−4) courtyard; (−8,−6), (−4,6), (1,6), (8,−6) F1; (−5,3), (5,5) F2; (5,−5) F3.
- Safe tumblers: **118° clockwise / 246° counterclockwise / 22° clockwise**; prize GILDED MASK.

**Manor III — VALE OBSERVATORY.** Guards:
- GRAY (F1 west): A(−7,5) t=0 pause 8 → B(−7,0) 10.5 pause 6 → C(−7,−5) 19.0 pause 8 → B 29.5 pause 6 → A 38.0 pause 22 → closes at 60.
- HOLLIS (F1 east): A(1,−5) t=0 pause 6 → B(1,0) 8.5 pause 2 → C(7,0) 13.5 pause 4 → D(7,−5) 20.0 pause 8 → C 30.5 pause 4 → B 37.5 pause 2 → A 42.0 pause 18 → closes at 60.
- RUTH (F2): B(−7,0) t=0 pause 6 → C(5,0) 12.0 pause 8 → D(5,5) 22.5 pause 10 → E(5,0) 35.0 → F(−7,0) 41.0 pause 6 → A(−7,5) 49.5 pause 8 → B 60.0 → closes at 60.
- Cameras (5): F1 at (−6,−7.7), (1,−7.7), (7,−7.7), base 0°; F2 at (9.7,0) base 270° and (−9.7,0) base 90°.
- Breakers: (−9.7,−5) F1; (−9.7,5) F2; (0,−7.7) F3.
- Shadow zones: F1 `x∈[−2,4], z∈[2,8]`; F2 `x∈[−10,−1], z∈[−8,−2]`; F3 `x∈[2,10], z∈[−8,0]`.
- Collectibles: (−12,−6) courtyard; (−8,6.5), (1,6), (5,6) F1; (−5,−5), (5,−3) F2; (−5,5), (5,−5) F3.
- Safe tumblers: **150° clockwise / 290° counterclockwise / 60° clockwise**; prize STAR OF THE VALE.

### The Night Score

`P` outside lock mode opens the score screen:

`Score = manors completed × 250 + zero-alarm bonus 300 + collectibles × 40`

- A manor counts as completed when its prize crosses the east gate (the MANOR CLEARED card).
- The **zero-alarm bonus 300** is granted only when all three manors are completed and the alarm bell never rang during the whole night.
- Every collectible counts once across the night — banked in a loot bag or carried out through a gate, each of the 24 items is worth 40.
- Rating: **S ≥ 1150 / A ≥ 950 / B ≥ 750 / C**. Worked anchors must hold: three manors + ghost + 12 items = 750+300+480 = **1530 → S**; three manors + one alarm + 8 items = 750+320 = **1070 → A**; three manors + alarm + 5 items = **950 → A**; three manors + alarm + 0 items = **750 → B**; two manors + 16 items = 500+640 = **1140 → A**; two manors + 4 items = **660 → C**. Theoretical maximum 3×250+300+24×40 = **2010**.

The screen lists every line item with its substituted values, the total, and the rating. Tapping `R` from the score screen performs the master reset — night progress, per-manor state, banked items, counters, and score all return to zero and the title card shows. Holding `R` for 1.0 s remains the same master reset from every other phase.

### State

Extend `window.__arena_state` with the night ledger: current manor index, manors completed, alarms raised, unique collectibles banked, every score line item, and the rating, so the arithmetic can be audited against the screen. Identical inputs still replay frame-identically.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
