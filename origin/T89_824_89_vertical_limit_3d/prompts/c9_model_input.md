# Vertical Limit — C9 Model Input

## Task

Continue developing the current **Vertical Limit** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing scenery, all three routes with every hold, class behavior, and dynamic-hold sinusoid intact, the stamina drains (`0.96`/s two-handed, `1.92`/s one-handed), The Pendulum's overhang band, the crosswind belt timetable and force, strong-hold resting, weak-hold crumble/re-form timers, the fling rule, all checkpoint platforms and the fall-respawn rule, chalk bags, route selection `1`/`2`/`3`, the difficulty ratings and route-score settlement, TRI-LINK mode with its `+30` stamina link, step-off and mantle verbs, TOP OUT and TRI-LINK RESULTS boards and `R` reset, the climbing camera, Ready, HUD, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round sends the climber up **at night**: the crag goes dark, holds are invisible unless the climber's headlamp illuminates them, and the lamp runs on a fixed battery.

### Night Mode

Add a toggle at the Ready state: pressing `X` switches between **DAY** (everything as it is now) and **NIGHT**. The Ready screen states which mode is selected, and Enter starts the selected route or TRI-LINK in that mode. Night applies to single routes and to TRI-LINK alike.

In NIGHT mode:

- The scene is lit only by moonlight and the climber's headlamp: the sky goes deep indigo with a small moon, the rock face falls into dark blue shadow, and all decorative ambient brightness drops. This is a lighting change only — geometry, holds, and physics are unchanged.
- The climber wears a **headlamp** emitting a visible cone of light from the head, pointing along the climber's facing direction (the direction the body is oriented / swinging toward). The cone has a hardcoded half-angle of `25°` and a hardcoded range of `6.0` m.
- **A hold is visible only if it lies inside the headlamp cone**; holds outside the cone are rendered so dark they are effectively invisible (a barely-perceptible outline at most). Holds currently gripped by either hand are always visible. Platforms and the summit ledge stay dimly visible so the climber can find them. The windsocks and wind indicator remain readable.
- The headlamp runs on a hardcoded **battery** of `60` seconds. The battery drains only while the lamp is on. Pressing `L` toggles the lamp on/off; turning it off conserves battery but leaves only gripped holds and dim platforms visible. When the battery reaches `0`, the lamp goes out and stays out for the rest of that route. The battery is restored to `60` at the start of each route (so each TRI-LINK leg gets a fresh battery). The HUD shows a battery bar and the lamp on/off state.

Night turns route-reading into a resource decision: leave the lamp on to see the next holds and burn battery, or switch it off and climb by memory and feel to save light for the crux above.

### HUD and State

The HUD keeps all existing rows plus the battery bar and lamp state (night mode only). `window.__arena_state` additionally reports `mode` extension `isNight` (boolean), `lampOn` (boolean), and `batterySeconds`. The object stays read-only and must never change gameplay.

The night lighting, cone geometry, and battery duration remain hardcoded and identical on every reload.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
