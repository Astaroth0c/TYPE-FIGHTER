# TYPE FIGHTER — Phaser 3 Prototype

This is an isolated playable prototype for the next visual/gameplay direction. It does **not** replace the current root `index.html`.

## Run locally
1. Open `v2/index.html` in a modern browser, or serve the repository with a local web server.
2. Press **INICIAR LUTA**.
3. Type the displayed word to attack.
4. Stop typing for about 4 seconds and the opponent will telegraph an attack.
5. Type the three-letter defense sequence before the warning ends to block it.

## Prototype notes
- Built with Phaser 3 (loaded from jsDelivr CDN).
- Responsive 16:10 arena, neon night-city/temple background, HUD, health, score, combo, accuracy, countdown and sound toggle.
- The keyboard is drawn as a layered isometric mechanical keyboard in the game scene.
- The combat loop, idle-pressure timer, telegraphed enemy attacks and defense prompt are playable.
- The fighters in this first vertical slice are procedural Phaser graphics. The generated character art and final animation atlas are a separate asset-integration milestone; this prototype deliberately keeps the existing game intact while the new direction is tested.

## Next production milestones
1. Replace procedural fighter drawings with authored sprite atlases and frame-based animations.
2. Add hit reactions, dodge, special attacks, boss patterns and camera shake.
3. Refine the keyboard model, key illumination and audio feedback.
4. Add progression, adaptive typing lessons and persistent statistics.
