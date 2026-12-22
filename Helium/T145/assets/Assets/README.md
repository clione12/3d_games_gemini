# Assets Directory

This directory contains shared assets for the Expedition Survival 3D game.

## Required File

Place `three.min.js` in the following location:

```
assets/_shared/three/build/three.min.js
```

This is the standard Three.js library file that all game rounds will load from a relative path.

## How to Obtain

Download Three.js from the official repository or CDN, then place the minified build file in the path above.

## No Other Assets Required

This game uses procedurally generated geometry and does not require external 3D models, textures, or audio files. All visual elements (explorer, trees, rocks, tents, etc.) are created using Three.js primitives and materials within the `index.html` file itself.
