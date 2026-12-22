# Emberwing Hunt — C1 Model Input

## Task

Create a polished third-person 3D action-RPG combat game called **Emberwing Hunt** using Three.js.

Use the shared classic local Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

Keep the complete game in a single `index.html` in the current directory, directly runnable by double-clicking it through `file://`.

### Volcanic Hunting Ground

Set the game inside a volcanic crater hunting ground. Include: glowing lava fissures in ash-grey ground, tall black obsidian columns, jagged crater walls enclosing the playable area, drifting ash, scattered dragon-nest remains (a giant ribcage, weathered skulls), a stone campfire near the entrance, and a massive sealed bone-and-obsidian gate in the far crater wall. The exact layout, colors, and geometry are up to you. Use a cohesive, ember-lit, stylized dark-fantasy art direction. Environment pieces must not intersect one another, and visible seams and collision seams must agree — no invisible walls, and nothing that looks solid yet lets the player walk or fall through it.

### The Hunter — Segmented and Articulated

The player character is an armored hunter. Build it from separately modeled, articulated parts: head, torso, upper arms, forearms, hands, upper legs, lower legs, and feet, connected so shoulders, elbows, hips, and knees genuinely bend during motion. The hunter wears a cloak (or hanging cloth sashes) that trails and sways with movement, and carries a sword held in the hand — the weapon must follow the hand and arm, never float beside the body. Idle, walking, running, attacking, and rolling must each have a recognizable, distinct full-body pose and motion: arms swing while running, the blade sweeps through readable arcs when attacking, the roll is a tucked shoulder roll. The hunter must read as a three-dimensional figure from every camera angle, never a flat image or a plain box.

### Camera: Free Follow and Lock-On

Provide two camera modes. The default free camera follows smoothly behind the hunter and keeps the facing direction and the ground ahead readable. Pressing `Q` locks onto the nearest enemy in view: a reticle appears on the target, the camera frames both the hunter and the target, and WASD movement becomes strafe-relative to the target. Pressing `Q` again (or the target dying) returns to the free camera. In both modes the camera must never flip, shake, clip through scenery, or enter the character model.

### Movement, Combo, Roll, and Stamina

- `WASD`: move; `Shift`: run at a clearly faster speed.
- `J`: light attack. Three light attacks chain into a combo dealing `8`, `10`, and `14` damage; pressing J again within `0.9` seconds of a swing continues the chain, otherwise the chain resets to the first swing. The three swings must have visibly different animations.
- `K`: heavy attack. On its own it is a slower, bigger swing dealing `18` damage. Pressed within the combo window right after the third light attack, it becomes a combo finisher dealing `25` damage with a distinct animation and a brief impactful pause.
- `Space`: dodge roll lasting `0.5` seconds, with invincibility frames during the first `0.3` seconds — enemy attacks landing during those frames deal no damage. The roll travels in the current movement input direction, or backward as a backstep when no direction is held.
- Stamina bar of `100`: a light attack costs `10`, a heavy attack `20`, a roll `25`. Stamina regenerates at `20` per second after `1` second without attacking or rolling. A roll can always be started regardless of remaining stamina; the cost simply clamps stamina at zero.
- The hunter has `100` HP.

### Ash Crawlers

Place exactly `3` Ash Crawlers at fixed positions of your choosing, identical on every load. Each is a low four-legged ash-crusted creature with a recognizable head, body, and legs — not a plain box — with `40` HP, patrolling a small fixed loop. When the hunter comes within `10` units, it approaches and uses a pounce-bite: a `0.8`-second crouching telegraph, then a lunge dealing `12` damage on contact. On death it collapses into a skeletal remain that stays on the ground permanently.

### States, HUD, and Reset

Open in a fully frozen Ready state showing the English title, the controls, and **"Press Enter to Start"**. The English HUD shows the hunter's HP and stamina bars, the lock-on state, and an HP bar above any recently damaged enemy; enemy health bars are segmented so single hits are countable. When the hunter's HP reaches `0`, show a **SLAIN** banner and freeze the game. Killing all three crawlers shows a "Grounds Cleared" message without ending the game. `R` at any time fully resets to the Ready state with every position, HP, and stamina value restored. Absent player interference, every reload and reset must reproduce the same layout, patrols, and AI behavior; when interfered with, enemies recover by fixed, deterministic rules. Never use `Math.random()` or any other source of randomness anywhere in the game.

### State Export

Every frame, update a read-only debug object `window.__arena_state` containing: player `{hp, stamina, pos, comboStage, rolling, iframes}`, camera mode, current lock-on target id, and an `enemies` array of `{id, type, hp, state, pos}`. It is a debugging aid and must not affect gameplay.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file.
