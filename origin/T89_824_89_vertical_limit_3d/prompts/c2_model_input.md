# Vertical Limit — C2 Model Input

## Task

Continue developing the current **Vertical Limit** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing dawn crag scenery, the hardcoded 20-hold table of "The Ramp", the base ledge and summit ledge, the climber figure with reaching arms and trailing legs, the `F`/`J` hand toggles with the `0.8` m body-centered grab reach, the one-hand pendulum swing physics (`0.7` m arm length, torque `6 rad/s²` on `A`/`D`), the two-hand midpoint hang, the `S` step-off and `Space` mantle verbs, the stamina drains of `0.8`/s two-handed and `1.6`/s one-handed, fall-and-respawn onto the base ledge with stamina reset to `100`, TOP OUT settlement and `R` reset, the smooth climbing camera rules, Ready, HUD, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round gives every hold a **strength class**. Some holds are solid resting holds that let the climber recover stamina; others are brittle and crumble away a few seconds after being touched.

### Hold Strength Classes

Every one of the `20` holds of The Ramp is assigned exactly one of three classes by a hardcoded table — never randomized:

- **STRONG** — a big, positive, chalk-caked hold. Never breaks.
- **NORMAL** — an ordinary granite hold. Never breaks.
- **WEAK** — a brittle, cracked hold. Breaks on a timer once touched.

The hardcoded class table for The Ramp:

| Holds | Class | | Holds | Class |
|---|---|---|---|---|
| 1, 2 | STRONG | | 11 | NORMAL |
| 3, 4 | NORMAL | | 12 | STRONG |
| 5 | WEAK | | 13 | NORMAL |
| 6 | NORMAL | | 14 | WEAK |
| 7 | STRONG | | 15, 16 | NORMAL |
| 8 | NORMAL | | 17 | STRONG |
| 9 | WEAK | | 18 | NORMAL |
| 10 | NORMAL | | 19 | WEAK |
|  |  | | 20 | STRONG |

### Resting on Strong Holds

Replace the rule that stamina never regenerates. While the climber hangs with **both hands holding** and **at least one of the two held holds is STRONG**, stamina regenerates at `+4` per second instead of draining. Any other state keeps the existing drain rules: two hands on non-strong holds drains `0.8`/s, one hand drains `1.6`/s regardless of hold class, and standing on a platform neither drains nor regenerates. The HUD stamina bar must visibly rise while resting on a strong hold.

### Weak Holds Crumble

A WEAK hold carries a crumble timer of `3` seconds:

- The timer starts the instant any hand grabs the hold and then runs continuously, whether or not the hold is still being gripped. Touching a weak hold commits it to break.
- While the timer runs, the hold visibly deteriorates: it shakes, cracks widen, and small chips fall. A small countdown ring or bar near the hold (or in the HUD) shows remaining time.
- When the timer reaches `0`, the hold breaks off: a chunk of rock falls away, the hold disappears from the wall, and any hand that was holding it is forcibly released. If that leaves the climber with zero hands while not standing, the climber falls as usual.
- A broken hold stays gone for `20` seconds, then re-forms on the wall (dust puff, fully solid) and can be used again. Its crumble timer resets on re-form.
- A weak hold that is never touched never crumbles.

Weak holds may still be grabbed and hung on like any other hold — they simply buy the climber at most `3` seconds each. The four weak holds (5, 9, 14, 19) sit between the strong rest holds (7, 12, 17), so dawdling on them is punished.

### Visual Language of Strength

Give the three classes unmistakable silhouettes and colors, hardcoded and consistent: STRONG holds are large jug shapes in warm chalk-white with visible chalk dust; NORMAL holds are mid-size crimps in granite grey; WEAK holds are small, dark rust-brown flakes with visible crack lines. From any camera angle a player must be able to tell the classes apart before grabbing. When a hold crumbles, its collision/grabbability must vanish in the same frame as its visuals — visible seams and grab behavior must agree.

### HUD and State

The HUD keeps all existing rows and adds a compact hold-status indicator: while the climber grips any weak hold, its remaining crumble time is shown. `window.__arena_state` additionally reports, for each weak hold: its class-state (`solid` / `breaking` / `gone`), its crumble timer remaining, and its respawn timer remaining; plus `staminaRate` (the signed per-second stamina change currently applying) and `resting` (boolean). The object stays read-only and must never change gameplay.

All hold classes, timers, and rates remain hardcoded and identical on every reload. `R` from TOP OUT restores the full initial state including all weak holds re-formed.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
