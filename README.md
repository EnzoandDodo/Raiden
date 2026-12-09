# Raiden WebGPU

A vertical-scrolling shoot-'em-up in the spirit of Raiden, built with WebGPU as an HTML file (`raiden.html`) plus a background video (`bg.mp4`).

## Status

| Milestone | Scope | State |
|---|---|---|
| M1 | Render core, player flight, basic bullets | Done |
| M2 | Particles, bloom, enemy wave system | Done |
| M3 | 4 aircraft, full bullet set, power-ups, bombs | Done |
| M4 | Ground targets, stages 1-3, first boss | Done |
| M5 | All 10 stages, all bosses | Done |
| M6 | Audio, UI, save data, performance pass | Done |

## Run

Open `raiden.html` (or `index.html`, which redirects to it, e.g. on GitHub Pages) in a browser with WebGPU (current Chrome, Edge, or Safari). No build step, no dependencies.

**Controls:** phone full screen: the field is 540 wide and its height follows the screen aspect (800-1300), so the game fills the whole phone screen; on touch devices it also requests browser fullscreen and portrait lock when a run starts. Drag anywhere on the screen, including the black bars in fullscreen (the ship moves relative to where it is, so you never have to touch it), or arrow keys / WASD. Firing is automatic. Bomb by tapping the bomb icon, Space or B. Enter or tap restarts after game over.

## HUD

The stage number (3D digits) is at the top left with the score to its right. Lives, power, bombs, missile, and laser and shield stock are shown as 3D-style icons at the bottom left. The bomb button is a small drawn bomb at the bottom right. No in-game banners appear in the middle of the screen; only the pause, game-over and all-clear messages do.

The boss health bar is a borderless 3D-style red bar to the right of the score, with no glow; the lost part of the bar is fully transparent.

## Pickups

| Icon | Effect |
|---|---|
| P (power) | Three pickups raise the power level by one (max 30) |
| B (bomb) | +1 bomb (max 30) |
| S (shield) | +1 shield to the stock (max 30; at 30 it gives +500) |
| H (missile) | +1 homing missile stock (max 30) |
| M (medal) | +3000 points |
| L (rapid fire) | +10 s, double fire rate |
| W (triple shot) | +10 s, F-22 bullets deal 3x damage |
| Z (laser) | +1 laser to the stock (max 30; at 30 it gives +500) |
| 1 (life) | +1 life (max 30) |
| Y (wingman) | Loyal wingman (single-player modes only) |

Every pickup also gives +500 points.

## Lives and bombs

Lives and bombs can each accumulate up to 30 (previously 9). A life pickup at 30 lives gives +2000 points instead; bomb pickups and the lap-clear bonus bomb stop at 30.

## Homing missiles

The missile pickup now adds one missile to a stock of up to 30 (at 30 it gives +500 points). You start with 0. The missile button above the bomb button (or **N** / **M**) uses one: homing missiles fire alongside the main weapon for 15 seconds of game time, and the button shows the countdown. When the countdown ends, the salvo's missiles still in flight disappear. The button turns half-transparent when the stock is 0, and dims slightly with the countdown on it while a salvo runs. The HUD shows the stock count; pressing while a salvo is active does nothing, and AI single mode uses missiles on its own.

## Laser

The laser pickup adds one laser to a stock of up to 30 (at 30 it gives +500 points). You start with 0. The laser button above the missile button (or **L** / **K**) uses one: a wide continuous beam (it hits anything within 54 px of the ship's line, plus the target's radius) fires straight ahead for 15 seconds of game time, and the button shows the countdown. Like the missile button, it is half-transparent when the stock is 0. Pressing while the beam is active does nothing, and AI single mode fires the laser on its own when an enemy is in line ahead.

## Loading screen and title

At startup a loading screen shows a progress bar and a percentage. Most of the bar follows how much of the embedded asset data has been read. The rest follows the images, sounds and background video getting ready. If something is slow, the screen still closes after about 15 seconds.

The first screen shows only the RAIDEN title and the START button. The best score, aircraft and difficulty lines are no longer shown there; the aircraft and difficulty are still set in settings (⚙). The title and button use a 3D lit look: the title has a stacked edge for depth, and a band of light runs across the title, the button and the START text. The title, including its 3D edge, is 0.7× and the START button and the loading bar 0.5× their first size.

## Keyboard shortcuts

Keys can be changed in settings (⚙) under 快捷鍵設定. Each action has two key slots. Click a slot, then press the new key. Esc cancels and Delete clears the slot. A key can belong to only one action: giving it to a new action removes it from the old one. 恢復預設 brings back the defaults. The keys are saved with the other settings. Enter (start / continue) and 1 – 4 (pick an aircraft on the title screen) are fixed.

| Action | Default keys |
|---|---|
| Move | Arrow keys / WASD |
| Bomb | Space / B |
| Homing missiles | N / M |
| Laser | L / K |
| Shield | H / J |
| Switch AI mode | I |
| Fullscreen | F |
| Settings (pause) | P / Esc |

## Version

The current version is shown at the bottom of the settings window (⚙). It is the `VER` constant in `raiden.html`, currently **v1.0.6**. Every update adds 1 to the last number (1.0.0 → 1.0.1 → 1.0.2 …).

## Difficulty

The settings panel (⚙) has a difficulty button: 簡單 (easy), 普通 (normal, the default), 困難 (hard) and 地獄 (hell). Press it to cycle through the levels. The choice is saved, is shown on the start menu, and takes effect when the next game starts.

| | 簡單 | 普通 | 困難 | 地獄 |
|---|---|---|---|---|
| Starting lives | 7 | 5 | 4 | 3 |
| Enemy HP | ×0.6 | ×1 | ×1.4 | ×2 |
| Boss hull and turret HP | ×0.6 | ×1 | ×1.4 | ×2 |
| Enemy bullet speed | ×0.8 | ×1 | ×1.15 | ×1.3 |
| Enemy fire rate | ×0.7 | ×1 | ×1.3 | ×1.7 |
| Score | ×0.5 | ×1 | ×1.5 | ×2.5 |

The fire rate applies to every enemy that shoots: air enemies, ground vehicles, helicopters, transports, the boss and its turrets. The loop (lap) difficulty increase still applies on top.

## Shield

The shield pickup adds one shield to a stock of up to 30 (at 30 it gives +500 points). You start with 0. The shield button above the laser button (or **H** / **J**) uses one: the shield lasts 15 seconds of game time. Every enemy bullet that reaches the ring (70 px radius) disappears with a small spark and a short metallic "ting" (synthesized, at most one every 0.06 s, slightly random pitch), and the shield stays up for its full time. Ramming an enemy still uses up the shield instead of a life. The button the button shows the countdown. It is half-transparent when the stock is 0. Pressing while a shield is up does nothing, and AI single mode raises it on its own when bullets crowd in.

While the shield is up, a single thin line (about 2 px wide, 70 px in radius, shader kind 28) circles the player. Two bright comet-like arcs with fading tails sweep around it, and fine dashes rotate with them (about 0.6 turns per second). It blinks during its last 2 seconds.

The invincibility pickup (V) has been removed from the drop table.

## AI wingman (玩家＋AI)

The wingman uses a different aircraft, dodges and fires on its own at your power level, and adds to the shared score. It drops no bombs and collects no items. If hit, it leaves for 5 seconds and returns; your lives are not affected.

## Settings

The 3D gear icon (top right), **P** or **Esc** opens Settings. A running game pauses while it is open and resumes when you close it. The game also pauses when the tab is hidden.

| Setting | Notes | Key |
|---|---|---|
| Effects volume (音效音量) | 0-100% in steps of 5; saved. 0 is silent | |
| Music volume (音樂音量) | 0-100% in steps of 5, default 60; saved. 0 is silent | |
| AI mode (AI 模式) | Off (關) → AI single (AI 單機: AI flies your ship) → Player + AI (玩家＋AI: you fly, an AI wingman joins). Default: AI single | I |
| Auto next lap (自動繼續下一輪) | Off (關) / On (開), default off; saved. When on, clearing stage 10 skips the all-clear screen and starts the next lap after about 2.5 s (same as pressing 繼續) | |
| Aircraft (戰機) | Cycles F-22 → F-15EX → F-16C → F-35A; saved. Keys 1-4 in the start menu also pick one | |
| Game speed (遊戲速度) | ×1, ×2, ×4. Runs 1, 2 or 4 normal 1/60 s steps per tick, so fast bullets still hit at ×4 | |
| Background brightness (背景亮度) | 10-100%, default 100 (original video); saved | |
| Background speed (背景播放速度) | 0.5×, 0.75×, 1×, 1.5×, 2×; saved. Separate from game speed | |
| Restart (重新開始) | Ends the current run and returns to the start menu; high score is kept | |
| Fullscreen (全螢幕) | Hidden where the browser has no Fullscreen API, e.g. iPhone Safari | F |

## Current features (M1 - M5)

- HDR rendering (rgba16float) with instanced SDF neon sprites, one draw call for all sprites
- Post-processing: two-scale bloom, chromatic aberration, vignette, ACES tone mapping, hit flash
- Scrolling grid and parallax star background, lit dynamically by explosions
- Particle system, shockwave rings, screen shake
- Player ship with tilt, 5 power levels with distinct bullet patterns, P pickups, lives and invulnerability frames
- Script-driven wave system (loops with rising difficulty), three enemy types: scout, gunner (aimed shots), spinner (ring bursts)

**M3 - aircraft and weapons**
- Four selectable US fighters, each with its own SDF silhouette: F-22 Raptor (spread + lightning), F-15EX Eagle II (piercing plasma), F-16C Fighting Falcon (rapid lasers), F-35A Lightning II (homing missiles), each with power levels 1-30 (levels above 5 add extra bullets; three P pickups raise the level by one)
- Dropped items are pre-rendered 3D-style blocks (11 icons x 24 pre-rendered rotation frames, 1536x704 atlas `#idata`, so each tile spins in 3D about its vertical axis at a random phase): chunky extruded tiles with a glyph each (power, bomb, shield, missile, medal, rapid fire, triple shot, laser, life, wingman, invincibility aura). Flat color faces only: no glow, gloss, pulse or collection ring
- The bottom HUD and the bomb button sit 60 px above the bottom edge; the AI ship now hovers higher (280 px above the field bottom, 210 px during boss fights)
- Loyal wingman pickup (purple jet icon): drops in single-player modes (off / AI solo) from kills (rare) and from every boss while you have no wingman. It is an AI-flown fighter of a different type that follows and shoots; one hit destroys it and it does not come back (a new pickup is needed). A second pickup while it is alive gives +2000. In the player+AI mode the existing respawning AI wingman is used instead
- Per-aircraft bombs: shockwave, heavy blast, laser sweep, homing missile swarm; bomb pickups (max 30)

**M4 - stages, ground targets, boss**
- Three stages (Grassland, City, Desert) with their own palette, wave script, and difficulty scaling; stage progression (center banners are hidden)
- Ground targets scroll with the terrain: six US vehicles: M2 Bradley (static), M1A2 Abrams and M1A2 SEPv3 (move, double shot), M1E3 (heavy), Stryker, JLTV (unarmed supply vehicle); later stages add the heavier types; destroyed vehicles leave no wreckage. Each is drawn from a top-down photo of the six vehicles (`#gdata`, 6 cells of 100x272 px, one shared scale so tanks are larger than the JLTV; tanks are rotated so the gun points down). Outlines were traced by hand and refined with GrabCut along the edges. Type mapping: static gunner = M2 Bradley, double-shot mover = M1A2, fast double-shot = M1A2 SEPv3, heavy = M1E3, mover = Stryker, unarmed = JLTV. Ship collisions ignore them, and lightning cannot hit them (all other weapons and bombs can)
- Stage 1 boss (originally the C-130J, now the battleship Yamato): two destructible wing pods shield the core (core takes 15% damage until both pods are down), three HP-based phases (aimed fans, ring bursts, dual spiral), on-screen HP bar

## Development plan

### 1. Architecture
- WebGPU + TypeScript + Vite for the production version (prototype is plain JS)
- Fixed 60 Hz timestep, render decoupled
- Entity data in GPU buffers; bullets and particles move to compute shaders for bullet-hell density
- Wave and level data as JSON scripts

### 2. Lighting
- HDR + multi-level bloom
- Emissive bullets and explosions acting as dynamic lights on the terrain
- Post effects: chromatic aberration, shockwave distortion, hit flash

### 3. Motion and effects
- GPU particles: explosions, sparks, engine trails, smoke
- Screen shake, slow-motion on boss kills, ship banking
- Multi-layer parallax, full-screen bomb shockwave, combo score popups

### 4. Player aircraft (4 types)
- Balanced: spread shot
- Heavy: slow, high damage, piercing
- Speed: laser, rapid fire
- Homing: missiles
- Each has its own bomb and upgrade path (P items, levels 1-5)

### 5. Bullet types
- Player: vulcan, spread, laser, homing missile, lightning chain, plasma
- Enemy: straight, aimed, ring, spiral, homing, laser beam

### 6. Ground targets
Turrets, tanks, trains, radar dishes, ships. They scroll with the terrain, can only be hit by certain weapons or bombs, and leave scorch marks and wreckage.

### 7. Ten stages
1. Grassland 2. City 3. Desert 4. Ocean 5. Snow mountains 6. Jungle 7. Volcano 8. Space station 9. Alien world 10. Final fortress

Each stage has scripted enemy waves and a stage boss (mid-bosses are planned, not yet implemented).

### 8. Bosses
Multi-phase (pattern changes at HP thresholds), destructible parts, weak points, and a unique theme per stage (battleship, mechanical spider, giant tank, phoenix, mothership, and so on).

### 9. Milestones
- **M1** Render core, player flight, basic bullets
- **M2** Particles, bloom, enemy wave system
- **M3** 4 aircraft, all bullet types, power-ups, bombs
- **M4** Ground targets, stages 1-3, first boss
- **M5** All 10 stages, all bosses
- **M6** Sound, UI, save data, optimization

**M5 - full campaign**
- Ten stages: Grassland, City, Desert, Ocean, Snow Mountains, Jungle, Volcano, Space Station, Alien World, Final Fortress. Each has its own palette; stages 4-10 use generated wave scripts that scale in density and enemy HP
- Ten distinct bosses, one per stage, each with its own shape, movement, pod layout (0-4 destructible pods shielding the core) and three HP-based phases built from a shared pattern library (aimed fans, rings, spirals, rotating crosses, bullet curtains with a gap, double rings)
- Bosses are battleships cut from a top-down reference photo, drawn bow-right from a texture atlas (`#bdata`, WebP, 640x1280, 10 cells of 640x128, shader kind 20 on binding 8). In stage order: IJN Yamato, USS Iowa, USS South Dakota, USS North Carolina, HMS Nelson, USS Tennessee, IJN Nagato (no pods), USS Colorado, RN Vittorio Veneto, HMS King George V. Ships keep their relative lengths (Yamato is about 440 px long)
- Battleship hitbox is a capsule along the hull (half-length `hl`, radius `r`), used by bullets, the laser, ramming, the AI and the wingman. The sideways sway is limited so the hull never leaves the screen, and the pods sit along the hull as turrets
- Battleships only fire downward: every pattern is clamped to downward angles (rings and spirals become lower half-circle fans) and fires from the lower edge of the hull at a rotating turret position (bow, midships, stern)
- If the atlas fails to load, the old SDF silhouettes are drawn instead
- Damage model (hull and turrets):
  - The hull has 4.5 times its original HP (`BHP=4.5`), and each turret has 3 times its original HP (`PHP=3`, (90 + 12 x stage) x 3)
  - Taking the hull to 0 HP does not kill the boss: the hull becomes a darkened wreck that pours dark smoke along its length (with small fire flickers) and stops firing its own patterns, while the remaining turrets keep firing
  - A destroyed turret also stays as a dark, smoking wreck. It is frozen in place and never fires again
  - The boss dies (stage clear, big explosions, rewards) only once the hull and every turret are destroyed, in either order. Nagato has no turrets, so it dies when its hull does
  - The hull still takes only 15% damage while any turret is alive
  - Wrecks are ignored by bullets, the laser, bombs, the shockwave, chain lightning, homing shots and the AI
  - Turrets sit on the hull, whose hit radius is larger, so bullets used to hit the hull first and could barely damage a turret. Now, when a shot hits the hull and a live turret is in the same column (within the turret radius + 8 px), the turret takes the damage
  - The hull never fires from a turret position. Its fire points (out of -60%, +20%, -20%, +60% of the half-length and the centre) skip any point within the turret radius + 16 px of a turret, alive or wrecked, so a destroyed turret never looks like it is still firing. The bullet curtain starts 8 px below the hull's lower edge
  - Missiles and other homing shots target live turrets first; they go after the hull and other enemies only when no turret is left
- Smoke is a new opaque particle (shader kind 29): a soft, slightly lumpy dark-grey puff that grows, rises and fades. It writes opacity, so it covers the video instead of being added on top of it
- Bosses are drawn at twice their original size (`BSZ=2`, hitbox scaled too, about 680-880 px long) and have three times their original HP (`BHP=3`). Because the ships are now longer than the 540 px screen, the bow and stern run off the edges. The sway is kept small (at least 30 px), and the pods are kept inside the screen so they can always be destroyed. The entry speed was raised to 100 px/s
- Clearing stage 10 shows the all-clear screen

**M6 - audio, UI, save data, performance**
- Audio: all sound effects are real instrument samples: short WAVs (22 kHz mono, embedded in `#sfxj`) rendered from the TimGM6mb General MIDI SoundFont, using marimba, xylophone, harp and taiko for the four aircraft shots, drum kit + timpani + taiko + crash cymbal for explosions (3 sizes) and bombs, orchestra hit for damage, glockenspiel/celesta for pickups, brass for the boss warning and trumpet + glockenspiel for the stage-clear fanfare. The old synthesized sounds remain only as a fallback if decoding fails: per-aircraft shot sounds, explosions, hits, pickups, bombs, boss warning, stage-clear jingle, plus background music (below). Audio starts on first tap or key press
- UI: pause (with auto-pause), settings panel with effects and music volume, high score on the HUD, last aircraft starred in the menu, game-over and all-clear screens show score and best; lives, power and bombs moved to the bottom-left so they no longer crowd the boss bar
- Save data: high score, best stage reached, volumes and last aircraft are stored in `localStorage` (key `raiden.v1`; silently skipped if storage is blocked)
- Performance: per-frame allocations removed (uniform uploads, entity list filtering is now in place), explosion particle counts scale with render quality, and render resolution drops automatically in steps (down to 55%) if the average frame time stays above 18 ms, and rises again below 11 ms

**Background music**
- Four tracks are embedded in `raiden.html` (MP3 96 kbps, loudness-normalized, each limited to 5 minutes with a fade-out when trimmed): Galactic Rap, Sergio's Magic Dustbin, The Britons, Vibing Over Venus
- Each game picks a random track and a random start point (at least 30 s before the end). When it ends, a different random track starts, also from a random point
- Music stops while paused, in the aircraft menu and after game over
- Credits: The Britons and Vibing Over Venus are tagged as by Kevin MacLeod. Confirm each track's license before distributing the game

**Background video**
- `bg.mp4` must be in the same folder as `raiden.html`, and it is in the repository. It is a 14 s aerial clip of a coastal headland and lighthouse at sunrise (from a 1920x1080 Music Life Channel video supplied by the user). The play field is portrait, so the clip is pre-cropped to the centre portrait region (729x1080), upscaled 1.48x to 1080x1600 with Lanczos and a light unsharp mask, and encoded as H.264 High, CRF 21, 30 fps, no audio, faststart (about 5.1 MB). The last 1.5 s cross-fades into the opening frames, so the loop has no visible jump
- The browser plays it directly in a `<video>` element behind a transparent WebGPU canvas; it is not copied into WebGPU
- Muted, looping, cover-fit (about the middle 38% of the width is visible). Brightness and speed are adjustable
- If the video cannot load, the plain stage background is drawn instead
- Confirm you have permission from the video's owner before distributing the game

**Photo player aircraft**
- The four player aircraft (and the wingman, which reuses them) are cut-outs of the F-22, F-15EX, F-16C and F-35A from a top-down ramp photo of U.S. fighters, embedded as a 4x1 PNG atlas (192x240 cells, `#pdata`). All four share one scale, so their relative sizes match the photo (the F-16 is the smallest)
- Cut-out method: GrabCut segmentation, with ground shadows and the yellow taxi line forced to background, dark aircraft parts (canopies, nozzles, F-35 tail fins) protected, and the mask made left-right symmetric, so the outline is clean and shadow-free. The F-22 tail-plane roots, which sit in shadow in the photo, were filled in from the surrounding paint
- Engine flames are placed at each aircraft's nozzles (`ny` / `nx` in the aircraft table)

**Photo enemies**
- The three air enemy types (scout, gunner, spinner) are cut-outs of 20 fighters from a reference ramp photo, embedded as a 5x4 PNG atlas (96 px cells, `#adata`) and drawn as textured sprites with a red aura and hit flash. Each spawn picks a random aircraft from its type's pool: light jets for scouts, mid-size fighters for gunners, heavy ones (A-10 style, camo bomber, Tornado style) for spinners. If the atlas fails to load, the old neon shapes are used
- The cut-outs were redone with the ISNet background-removal model (via rembg) instead of color-distance segmentation: ground shadows and concrete are removed, each mask is cleaned of thin artifacts (such as cracks in the concrete), parts the model missed are filled in from the mirrored other half (only where the pixels differ from the concrete, except #1 whose light digital camo matches it), and tilted aircraft (#15 A-10 style, #19 Tornado style) are rotated upright. Each aircraft is scaled to fill its cell

**Medium and large enemies (helicopters and transports)**
- Every stage now sends, before the boss, three medium helicopters (about 8, 13 and 18 s into the stage) and one large transport (about 22 s). Both types have left the screen by the time the boss arrives at 44 s
- Medium = helicopters: AH-64E, UH-60 (top view) and MH-47G, picked at random. They hover, strafe left and right for about 11 s, then leave downward. They fire aimed 3-shot bursts, and every third volley is a 7-bullet downward fan. 60-95 HP (scaled per stage and loop), 3000 points, always drop a pickup. Rotors are drawn by the shader (kind 22): a spinning two-blade disc for the top-view UH-60, a flickering flat disc for the side-view AH-64E and MH-47G. Side-view helicopters face the way they are moving
- Large = transports, one per stage, cycling C-17, C-5M, C-130J. They fly nose-down, descend to the upper screen, sway slowly for 14 s, then leave. Fire: twin 5-bullet fans from the wings, an aimed 4-shot spread from the nose, and every fourth volley a 13-bullet downward half-ring. 200-300 HP (scaled), 10000 points, a big multi-explosion and three pickups. The hitbox is a capsule along the wings
- Sprites are cut-outs from a reference photo: transports by colour (the aircraft are blue-grey, the concrete is beige, and dark ground shadows are dropped), helicopters with ISNet plus a darkness threshold, with the rotor blades removed. They are packed in a 1200x512 WebP atlas (`#xdata`, six 400x256 cells, shader kind 21 on binding 9)

**Solid (non-transparent) aircraft**
- The player aircraft and wingman, all air enemies, ground vehicles, helicopters, transports and battleship bosses are now drawn solid. Before, every sprite was blended additively and the canvas alpha over the background video came from brightness, so the video showed through the darker parts of every aircraft
- Each texture sprite now writes its own opacity (shader output alpha = texture alpha). The sprite pipeline blends with `one, one-minus-src-alpha`: glow effects output alpha 0 and still add up as before, while textured sprites cover what is under them. The HDR target clears to alpha 0 in video mode, and the composite pass uses the larger of brightness and this opacity as the canvas alpha
- Bullets, explosions, rotor discs, the laser and the shield are unchanged (still blended additively)
- Draw order: ground enemies are drawn first (before pickups, the shield, air enemies, bosses, bullets and the player), so every aircraft passes over them

**No-glow player**
- The player aircraft (and the wingman, which uses the same sprites) is capped below the bloom threshold, so it no longer glows. The afterburner flames still glow

**No-glow enemies and 3D bullets**
- Enemies no longer glow: the red halo under air enemies and the ring around gunners are gone, and every enemy texture (air enemies, ground vehicles, helicopters, transports, battleships) is capped below the bloom threshold in the shader (`cap()`), so bloom never picks them up. The hit flash is a mild whitening instead of a bright flash. Boss pods are drawn as shaded steel gun turrets whose barrels track the player (shader kind 27)
- All bullets and missiles were redesigned as solid, lit 3D objects with motion, and none of them glow (also capped below the bloom threshold). There are five new shader shapes, all lit from the upper left with a specular highlight:
  - kind 23: a ball with spinning stripes
  - kind 24: a pointed shell with rifling that rolls around it and a dark driving band
  - kind 25: a missile with a nose cone, two fin pairs that visibly roll and a flickering exhaust
  - kind 26: a disc that flips edge-on as it spins
  - kind 27: the turret
- Enemy bullets: each of the 12 bullet types uses one of these shapes in its own colour (balls, shells and needles, spinning discs, and boss-pod missiles). Shells, needles and missiles point along their flight direction, and every bullet has a random spin phase
- Player shots: steel shells (main gun), violet needles (fast gun), green spinning balls (piercing shots), spinning discs (chain shots), orange-tipped missiles (homing shots) and larger red-nosed missiles from the missile button
- This also fixes an old bug: two enemy bullet types used shader kinds 17 and 19, which had become the item and ground-vehicle textures, so they were drawn as pieces of those atlases

## Known limitations

- Particles are simulated on the CPU (instanced on the GPU); compute-shader migration is planned
- Sound effects fall back to basic synthesized sounds if the embedded samples cannot be decoded
- No mid-bosses yet
- If the video cannot play, stage terrain is palette-only (no per-stage ground art)
- Boss attack patterns are shared across bosses, so differences come from combinations, movement and pod layout
