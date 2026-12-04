# HELLBOUND

A browser-based 2D arcade fighter prototype featuring the approved Hank, Reaper, and Phantom sprite artwork.

## Run it
Open `index.html` in a modern desktop browser. No build tools or dependencies are required. The game loads its sprite atlas from `assets/sprites/hellbound-fighters.webp.b64`.

## Controls

| Action | Player 1 | Player 2 |
|---|---|---|
| Move | A / D | Left / Right |
| Jump | W | Up |
| Crouch | S | Down |
| Dash | Q | O |
| Light attack | F | J |
| Heavy attack | G | K |
| Guard | T | I |
| Special move | H | L |
| Cinematic ultimate | R | U |

Press Enter to advance, confirm, or rematch. Press Escape to return to fighter select. The Return to Menu button resets to the title screen.

## Current build
- 384 × 224 internal canvas resolution.
- Title screen, two-player fighter select, local versus match, health bars, timer, hit reactions, and rematch flow.
- Original sprite atlas with 5 pose cells for each fighter: idle, walk, crouch, jump, and attack.
- Sprite poses switch for idle, movement, crouch, jump, and attack; guard and dash add visual effects and movement states.
- Special attacks, meter gain, and character-specific cinematic ultimate names: REDLINE, LAST BREATH, and ZERO POINT.

## Sprite atlas
The sprite atlas was prepared from the supplied combined character sheet. It is stored as base64-encoded WebP at `assets/sprites/hellbound-fighters.webp.b64` and decoded by the game at runtime. This keeps the sprite artwork in the repository without requiring a build step.

## Development notes
This is an upgraded playable prototype, not a finished commercial fighting-game engine. Frame-perfect hitboxes, complete frame data, sound, stage variety, CPU opponents, and fully hand-animated ultimate sequences remain future polish items.


## High-resolution character sprites (Build 1.1)

The game renderer now loads three separate 8-pose, high-resolution atlases:
- `assets/sprites/hank-atlas.webp`
- `assets/sprites/reaper-atlas.webp`
- `assets/sprites/phantom-atlas.webp`

Each frame is 192 × 341 pixels. Upload the three `.webp` files from `HELLBOUND_HighRes_Sprites_v1.1.zip` into `assets/sprites/` on the `main` branch. The previous tiny combined atlas is no longer used by the renderer.
