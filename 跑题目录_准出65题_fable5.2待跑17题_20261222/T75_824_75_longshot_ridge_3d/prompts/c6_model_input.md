# Longshot Ridge — C6 Model Input

## Task

Continue developing the current **Longshot Ridge** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing ridge firing position, valley, outpost and canyon scenery, the fixed prone mouse-look aiming, the bolt-action rifle with its `0.6`-second bolt cycle, the simulated projectile ballistics with gravity `9.8` m/s², the `3.0` m/s west wind with its deflection law, the wind flags, the `4×` scope with mil reticle, mil height readout and elevation turret, the breathing sway and breath hold rules, the static drill, the rail-cart drill, MISSION 1 — OPERATION FIRST LIGHT, MISSION 2 — OPERATION IRON CONVOY with the lead-first rule and escort behavior, all boards, the WebAudio sound set, Pause/Resume, Ready/Enter, `R` reset, the HUD, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round issues new equipment — a suppressor and night-vision goggles — and changes the exposure rule to depend on what is on the muzzle.

### The Suppressor (Equipment, Modify)

Add a detachable **suppressor** for the rifle. From the Ready screen and at any time in the field, pressing `E` toggles the suppressor on or off; the rifle model visibly gains or loses a long cylindrical suppressor on the muzzle, and the HUD shows `SUPPRESSED` or `UNSUPPRESSED`. Equipment always starts UNSUPPRESSED on the Ready screen.

The suppressor changes two hardcoded numbers:

- **Muzzle speed drops from `300` m/s to `240` m/s** (subsonic ammunition). All ballistics — time of flight, gravity drop, and wind deflection — follow from this new speed exactly as before: at 400 m the time of flight becomes `1.667` s, gravity drop becomes `13.6` m, and the elevation dial that zeroes a 400 m shot becomes `34.0` mils instead of `21.8`; the 3.0 m/s west wind is now worth `12.5` mils of drift at any range instead of `10.0`.
- **The shot report is a muted thump instead of a sharp crack** (WebAudio, still synthesized).

The elevation turret's 0.5-mil clicks and 0–40 mil range are unchanged and must cover the suppressed solutions (the 450 m suppressed dial is `38.3` mils, inside the range). Extend the reticle's horizontal wind marks to span `±15` mils, labeled every 5, so suppressed wind holds remain readable.

### Exposure Rule Change (Modify)

Change the exposure rule everywhere it applies (mission 1, mission 2, and any alert logic): **each shot now adds `+40` exposure when unsuppressed and `+10` exposure when suppressed.** All other exposure mechanics stay exactly as they are: the 5-second hold, the linear decay to zero at 30 seconds after the last shot, the alert threshold of `100`, and the rush behavior of alerted guards and escorts. A suppressed mission can therefore absorb up to ten shots inside one decay window without tripping the alarm; an unsuppressed mission still trips at three quick shots.

### Night-Vision Goggles (Add)

Add **night-vision goggles**: pressing `G` toggles them on or off at any time, and the HUD shows `NVG ON` / `NVG OFF`. The NVG rendering convention is hardcoded: with NVG on, the whole view is rendered in monochrome green phosphor tones (all hues remapped to greens, dark areas lifted so silhouettes stay readable) with a fixed subtle vignette; with NVG off, rendering returns exactly to normal. NVG start off.

### State

`window.__arena_state` additionally reports: suppressor attached, effective muzzle speed, NVG on/off, and (per shot) whether the round was suppressed. The object stays read-only and must never change gameplay.

All equipment values are hardcoded; every reload behaves identically. Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
