# Vertical Limit — C10 Model Input

## Task

Continue developing the current **Vertical Limit** `index.html`. Do not rebuild a different game. Unless changed below, preserve everything: the dawn crag and its night lighting toggle, all three routes with every hold, class behavior, and dynamic-hold mechanics intact, the stamina drains (`0.96`/s two-handed, `1.92`/s one-handed), The Pendulum's overhang band, the crosswind belt timetable and force, strong-hold resting, the fling rule, all checkpoint platforms and the fall-respawn rule, chalk bags, route selection, difficulty ratings and route scores, TRI-LINK mode, the headlamp and battery system, step-off and mantle verbs, both settlement boards and `R` reset, the climbing camera, Ready, HUD, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round is exactly two timing changes. Nothing else moves.

### Modify One — Weak Holds Break Faster

CHANGE the weak-hold crumble timer from `3` seconds to `2` seconds. A WEAK hold now breaks `2` seconds after the instant any hand grabs it. This applies to every weak hold on every route. The crumble countdown indicator, the break-off behavior, the forced release, and the `20`-second re-form period all stay exactly as they were — only the timer duration changes.

### Modify Two — Dynamic Holds Swing Faster

CHANGE the dynamic-hold sweep period from `2.4` seconds to `1.92` seconds (the grips swing `25%` faster). The sweep formula becomes `gripX(t) = anchorX + 0.9 × sin(2π·t / 1.92 + φ)`. This applies to all six dynamic holds of The Live Wire; amplitudes, anchor positions, and phases are untouched. The forced-swing effect on hanging climbers follows automatically from the faster sinusoid.

Do not change anything else: drains, rest rate, chalk, overhang, wind, fling constants, difficulty scores, par times, TRI-LINK bonus, battery, camera, and all settlements stay exactly as they were.

`window.__arena_state` continues to report the same fields; the crumble timers and dynamic-hold period it exposes must reflect the new values. The object stays read-only and must never change gameplay.

Both new values remain hardcoded and identical on every reload.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
