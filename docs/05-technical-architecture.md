# 05 – Technical Architecture

## Files

| Path | Purpose |
|---|---|
| `index.html` | The original 2D game (HTML, CSS and JavaScript; no build step) |
| `README.md` | Player-facing overview, level and music tables |
| `music/*.mp3` | Recordings of every song (generated; see [04](04-audio.md)) |
| `docs/` | These design documents |
| `3d/` | Independent 3D game: ES modules, vendored Three.js, separate level/music snapshots and README |

The 2D edition has no build step or libraries. The 3D edition uses vendored Three.js; see [09](09-3d-fork.md). The only external resource is the "Press Start 2P" Google Font, with a monospace fallback.

## Layout of `index.html` (Top to Bottom)

1. **Setup:** canvas (480 × 272, `T=16` px tiles, `ROWS=17`), window scaling and input (keyboard map `KM`, touch buttons, pointer handling).
2. **Audio core:** `initAudio`, `tone`, `noise`, `kazoo`, `softLead` and the `SFX` table.
3. **Music engine:** instrument helpers, drum helpers, `STYLES`, `MIX`, `SAMPLER_BARS`, `startMusic` and the `scheduler`.
4. **Level data:** `LEVELS`, `THEMES`, `ITEM_NAMES`, the seeded RNG `rngf` and `buildLevel`.
5. **Game state:** `state`, `lvl`, `P` (the player), `sibs`, `startLevel`, collision helpers and `hurt`.
6. **Update logic:** `updatePlayer`, `updateEnemies`, the sibling AI (`moveSibling`, `chooseSiblingTarget`, `updateSibs`) and `updatePlay`.
7. **Drawing helpers:** `R` (rectangle), `text`, `wrap`, `outlined` (sprite outline system), `shadow`, tile texture cache and overlays.
8. **Sprites:** `drawKidRaw`, `drawCyclistRaw`, `drawRaceCar` (race-track cars via `onRaceTrack()`), `drawKartRoomRide` (Standard Kart, Flame Rider with Hot Wheels and Sport Bike via `onKartRoom()`), `drawItemRaw` and the toy-vehicle, diamond-block and avatar helpers; `drawDropRaw`, `drawEnemyRaw`, siblings, `GREETINGS`, `SIBS` and the penguin logo.
9. **Scenes:** `drawBackground` (per-theme branches), `drawTiles`, `drawHUD`, `drawPlay`, and the splash, title, intro, clear, lose and end screens.
10. **Main loop:** `frame()`.

## Game States

`splash → title → intro → play ⇄ pause` (or `title → select → intro`, and `clear → select → intro` from the Chore Complete screen), then:
- `play → clear → intro` (next level), or `clear → end → title` after the last level.
- `play → lose → intro` (retry the same level). On `lose`, the level music stops, the car honks and the lose jingle plays, then about 3.3 s later the sad `sad` style starts if the player is still on that screen.

## Main Loop

- `requestAnimationFrame` collects elapsed time and runs fixed **1/60 s** updates (catch-up capped at 0.1 s).
- The current state is drawn once per frame.
- `anyPress` and `jumpPressed` are one-frame flags that are cleared after each update.

## Physics Constants

| Constant | Value |
|---|---|
| Gravity | 1300 px/s² (max fall speed 600) |
| Jump velocity | −430 px/s (cut to −160 when jump is released early) |
| Max run speed | 150 px/s |
| Acceleration | 1400 ground / 900 air |
| Friction | 1600 ground / 400 air |
| Coyote time | 0.1 s |
| Jump buffer | 0.12 s |
| Double jumps | 1 extra in the air |
| Invincibility after a hit | 1.5 s (1.2 s after respawn) |
| Knock-back | 170 px/s sideways, −260 px/s up |

Collision is tile-based: `#` is solid, `=` is a one-way platform (land from above only) and `x` is a LEGO hazard. Moving platforms (`lvl.movers`) carry riders using `ride.dx`.

## Sibling AI

`updateSibs(dt)` sets per-sibling `fullTime` in the Whole House, for Isaac in `bedroom`, and for Annie in `annie`, Daniel in `danielroom`, and Colin in `colinroom`. Eligible siblings stay in collection mode from the first update, without detouring to hunt critters. Otherwise, helpers use data-driven thresholds: Annie/Colin 33%, Isaac/Daniel 20% and preserve nearby-critter hunting. `chooseSiblingTarget` reserves separate items, scores distance and nearby critters, and temporarily skips stalled targets. Contact zaps, stomps, ducking, double jumps and brief damage recovery still apply in the finale. Only the player can complete delivery.

## Rendering

- **Primitives:** pixel art is drawn mainly with `fillRect` through `R()`, with Canvas paths, text and transforms for silhouettes, wheels, lettering and scenery. The canvas is CSS-scaled with `image-rendering: pixelated`.
- **Outlines:** `outlined(x, y, fn)` draws a sprite onto an offscreen 176 × 144 canvas (padding `SP=48`), stamps a dark silhouette at four offsets, then draws the sprite on top. Large sprites must fit within that padding.
- **Background:** most indoor rooms use a gradient, parallax stripes, wainscoting and theme decorations every 160 px of parallax distance (index `k`). Outdoor/pool scenes and the GTA sunset-city scene use dedicated background branches. Roblox studs and GTA road markings are visual theme flags; collision geometry is unchanged.
- **Room-specific rides:** `drawCyclistRaw` routes the player to a Standard Kart in MarioKart Toy Room; `drawSibling` routes Isaac to a Flame Rider with Hot Wheels and Annie to a Sport Bike. Rendering is mirrored for direction and preserves wheel alignment, ducking and hurt flashes. Isaac's light-bike trail is suppressed in that room. The physics and collectible toy sprites are unchanged.
- **Overlays:** pre-rendered scan lines and vignette (`fx`), the basement flashlight, the red low-time flash and the HUD.

## Level Generation

`buildLevel(idx)` uses `rngf(L.seed)` (each level's fixed seed) to fill a `ground[]` height array and a `map[row][col]` tile grid:
- **Contents:** platforms, item spots, critter spots, moving platforms and LEGO bricks.
- **Difficulty:** `D = Math.min(1, idx / 23)` scales pit width (up to `L.gap`), pit frequency, landing width, stepping stones, step heights, shelf height and moving-platform pit width. See [02 – Levels](02-levels.md#level-generation-rules).
- **End zone:** after generation, `ground` is trimmed to `cols` and the last 16 columns are forced flat, so the drop-off always sits on solid ground.
- **Item spots:** if the long pits leave too few spots, extra spots are added over solid ground until there are at least `count + 4`.
- **Items:** chosen evenly from the candidate spots.
- **Critters:** placed on spots past column 14. The first ones cycle through the level's critter list so every listed type appears at least once (when there are enough spots); the rest are picked at random.

See [02 – Levels](02-levels.md) for the rules.

## Audio Engine

- **Startup:** `initAudio()` creates the `AudioContext` (on page load if the browser allows it, otherwise on first input), the master, music and SFX gain nodes and a noise buffer, and starts the `scheduler` on a 25 ms interval.
- **Scheduling:** the scheduler stays 0.15 s ahead of the audio clock, calling the current style's `play(step, time, stepDuration)`, which schedules oscillators at exact times.
- **Medley and tempo:** in the Whole House, the scheduler plays `SAMPLER_BARS` (4) bars of one `MIX` song at a time (nine iconic songs, about a 54 s loop), at that song's tempo and gain, then moves to the next with a scratch and crash. During `play` with under 15 s left, the tempo rises 8%.

### Whole House medley

When `music.style === 'mix'`, `scheduler` tracks the current song (`music.seg`) and its step (`music.segStep`). It plays the first `SAMPLER_BARS` bars of `STYLES[MIX[seg]]` with that style's own step length, `rub` and gain, and at each change it calls `scratch()` and `crash()`. Only one song sounds at a time. See [04](04-audio.md) for recording details.

Holiday rooms share `drawHolidayItem` for collectible art and `drawHolidayDrop` for decorated return spots. Their nine theme branches add banners, garlands and holiday props. Level Select computes its row height from `LEVELS.length`, fitting all 43 choices.

### Five family helpers

`SIBS` defines Annie, Isaac, Daniel, Colin and Andrew. Shared update, physics and target-reservation loops handle all five; appearance, follow distance, rush threshold, bedroom ownership and vehicle selection come from each entry. Menu lineups iterate the registry, including a compact level-intro lineup. The original 3D fork remains separate.

`drawCousinToy` supplies toy monster trucks and surfboards for pickups, room scenery, and the `monsterarena`/`surfrack` drop-off displays. Both are included in the Whole House mix.

Challenge follows room order: each room's `difficultyIndex` (0–23) and `gap` are set from its position, driving the generation ramp and critter-speed scaling. Daniel’s and Colin’s rooms are third and fourth; level numbers and listening MP3 filenames follow the new order.

### Mobile control gestures

The 2D touch buttons cancel native `touchstart`/`touchend` gestures with non-passive listeners to prevent Safari double-tap zoom. Pointer capture keeps holds/releases working when a finger leaves a button; pointer cancellation, lost capture and window blur release held inputs. Touch-only browsers use a fallback without duplicating jumps on Pointer Events browsers. Double-click, context-menu and compatibility-click defaults are cancelled on the controls.

`drawParentItem` supplies three jewelry variants and three Bears gear variants for collectibles, matching return spots, and bedroom decorations. Canvas `fit()` permits scales below 1 so the 480×272 game fits portrait phone screens instead of clipping.

Room-specific race-car and kart rendering takes priority over personal rides and wings. Andrew’s `fly` flag routes movement to `moveFlyingHelper` and rendering to animated wings outside the two vehicle rooms. Flight steers a velocity (`fvx`/`fvy`) toward its goal instead of moving at a fixed speed, avoids solid tiles and does not apply ground gravity. With an item target, or a bad pickup that steers him, the goal is that target and the steer is tight. Otherwise he roams: a lagged anchor (`anchorX`/`anchorY`) trails the player, a wander timer (`wanderT`) picks a new hover offset (`wantOX`/`wantOY`) that `offX`/`offY` ease toward, a per-helper `phase` adds a figure-eight drift, and the goal is clamped to the camera and within 120 px of the player. `tilt` banks the sprite into turns. Ground helpers retain `moveSibling` physics.

Andrew’s Sky Room is fifth (`andrewroom`, `ownTheme` for Andrew), with 14 flying toys and a toy hangar. `drawFlyingToy` draws toy planes, helicopters and kites for pickups and the room. Andrew’s belly-down rendering rotates his original body and redraws his original head upright so his face, outfit and wing design stay the same.

## Power-ups

`POWER_DEFS` defines twenty-three types. `freshPowers()` initializes all timers. `makePowerups(level)` adds shield, boost, magnet and two rotating extras above clear, flat ground without consuming room RNG, preserving existing terrain, chores and enemy placement. Whole House adds three extra Ghost Bridge pickups near 16%, 50% and 80% of the room, using the same safe placement and spacing rules. They are stored in `lvl.powerups`, separate from chore totals.

`P.powers` resets in `startLevel`, and each spawned helper gets an independent `powers` object. `tickPowers` updates all characters only during play; `collectPowerups` detects player or helper contact (including crouched helpers and Andrew in flight) and refreshes the collector’s selected effect via `grantPower(kind, collector)`. The pickup is claimed once and feedback names the helper who found it. Shield intercepts `hurt` or `hurtSibling` for its owner but leaves pit respawns unchanged. Boost multiplies the player’s acceleration/max speed, ground helper speed, or Andrew’s flight speed by 1.5. `pullWithMagnets` selects the nearest unblocked active magnet; `attractChore` pulls uncollected items toward its owner within 90 px at up to 240 px/s, sampling the line for solid tiles, then normal collection/delivery handles them. `collectHelperItem` resolves both ordinary target pickups and magnet-assisted helper pickups without duplicate claims. Helpers use the same item objects and reservations.

`drawPowerIcon`, `drawPowerEffects` and `drawPowerHUD` provide unframed pixel icons, effects around the powered character, clear 8 px player countdown labels and compact power-code countdowns beneath powered helpers. Different effects can be active together; timers freeze during pause and clear/retry transitions.


`maxJumps`, `jumpVelocity` and feather gravity apply per actor. `enemyPowerScale` uses local enemy time for freeze/slow auras; `updatePowerAuras` defeats nearby enemies with clear line of sight. `pointMultiplier` changes only the collector’s chore/critter awards. Rescue consumes itself on a pit catch; compass targets unfinished chores or the drop-off. `ghostBridgeY` finds bounded zero-ground runs and uses their higher bank height; `landOnGhostBridge` lands only the powered actor from above without mutating tiles or rendering a platform. Helper gap planning recognizes its own bridge. Player HUD timers wrap into four columns and helper labels show up to three codes plus an overflow count.

Andrew rescues the player or any other helper who falls into a gap while he is present, except in Race Track Rumble and MarioKart Toy Room. In those two rooms he stays in his vehicle and cannot rescue anyone; normal fall rules and personal Rescue Balloon powers still apply. He swoops in with his wings and carries them to the **closest platform** to where they fell, ahead or behind (flat ground at least 2 tiles wide, or a one-way shelf), without a time penalty or using their Rescue Balloon. He can catch teammates during an ongoing rescue; he cannot rescue himself.

Andrew moves twice as fast as before (352 px/s). He waits until a descending teammate is falling below the playable area, leaving jumps and moving-platform landings uninterrupted, reacts in the same update, and visibly carries the rescued character to safety over 1.8 seconds. Another fall can trigger a rescue immediately, even during his swoop.

Ground helpers use `startHelperLeap` (on reaching a pit edge) and `helperFallingIntoPit` (a safety catch when falling with no ground or moving platform below) to set `s.leap`, a scripted arc to the far or nearest bank handled by `updateHelperLeap` at the top of `moveSibling`. So helpers rarely need rescuing; `andrewRescue` shows the "I GOT YOU!" / "W Andrew!" / "Happy to help!" messages only when the passenger is the player.

During a rescue the passenger stays visible below Andrew, follows his slow carry arc and cannot move or fall again until landing. Catching is immediate; only the carry back is slow. Pausing freezes the carry, and starting a room clears it.

`TRAINING_IDX` identifies the appended optional room. `buildTrainingLevel` supplies deterministic practice terrain without changing the original room generator. `training` disables timer depletion and helper rush collection, uses position-based tips, and returns to title after clear; the adventure ends at the original Whole House finale.

LEGO Builders Room uses theme `legoroom`, collectible `legobrick` and full-size drop `legobin` (70 px, scale 1). Its backdrop renders brick shelves, castle and baseplate studs. It has its own song, `legosnap`, and uses the existing procedural terrain and team physics. It follows Charging Room Chaos; `TRAINING_IDX` still points to optional training.

During play, touch-friendly **Pause / Resume** and **Mute / Unmute** buttons appear in the upper-right corner. They also work with a mouse; P/Escape and M remain available. Pausing clears held movement, and tapping these controls does not trigger a jump or advance a screen. Labels and accessibility state follow keyboard changes too.

Balcony Reading Break uses `balcony` theme and aggregate `reading` chore type. Generation alternates actual `newspaper` and `magazine` items, with distinct sprites and shared completion tally. Drop `readingbasket` is 70 pixels wide at scale 1. It reuses the gentle `blockgarden` music and standard helper, power-up, terrain and rescue logic.

Rooms with narrow pits (up to three tiles wide) or skinny stepping-stone landings (one or two tiles) get extra Ghost Bridge bonuses on safe flat ground before those sections. Nearby hazards share a pickup, and existing bonuses are kept. Bridges still belong to their collector.

Ghost Bridge also provides invisible ramps **up and down** steep ground steps and shelf-platform edges. The powered character can ride the slopes in either direction; ramps disappear with the timer, remain personal, and do not alter room tiles. Solid ceilings still block a rider.

Tap or click one of your collected power-up timers to toggle that power **OFF / ON**. OFF stops its effect and freezes its remaining seconds; ON resumes both the effect and countdown. Each power toggles separately during play or pause. Collecting the same disabled power refreshes its saved duration without switching it on. Helpers keep their own independent powers, and starting a room clears saved powers too.

Electric Aura (`electric`, code `EL`) lasts 10 seconds. `updatePowerAuras` defeats live critters within 64 px and clear tile line-of-sight, awarding the collector’s normal critter points once. Fire uses 44 px when electricity is inactive. The bonus rotates through rooms and Charging Room adds a guaranteed extra electric pickup. Its unframed icon and orbiting lightning use cyan/yellow pixels. Existing saved timers support toggling it.

Four new 10-second auras rotate with other extras: Water (`water`, 56 px), Air (`air`, 72 px), Earth (`earth`, 40 px) and Strength (`strength`, 32 px). All defeat critters through clear line-of-sight via `auraRange` and `updatePowerAuras`. Air also supplies spring/feather movement; Earth blocks critter/LEGO hits; Strength doubles aura defeat points (stacks with Double Points). Icons and orbiting water, wind, rocks and strength sparks identify their owners. Saved ON/OFF timers and helper ownership apply unchanged.

Aura defeats now have 1.5-second animations: **Earth** drops a grass-topped hard dirt block and squashes the critter flat; **Water** surrounds it in water and rising bubbles until it sinks away; **Air** lifts it up, then slams it down with an impact puff. Defeated critters immediately stop causing damage and score only once. Animations pause with gameplay and do not change terrain.

## Power-Up Testing Room

Open **Power-Up Lab (B)** on the title screen or choose it in Level Select. Pick any of the 23 powers from the selector; **Test Again** resets the practice area and refreshes it, and **Exit Lab** returns to the title. Combat auras, Star, Ice and Slow spawn a practice roach. Other powers can be tried on the room’s chores, shelves and gaps. The timer is unlimited, helpers stay outside the lab, and collecting all six toys and touching the chest completes the optional lab session. Your normal power ON/OFF controls still work. The 45-room adventure and optional Training Room keep their existing order.

The lab now opens its dedicated **Choose a Power-Up to Test** screen immediately after the about-to-start screen; testing begins only after a selection. Andrew built the lab and watches from beside the practice area. He does not attack the test critter or interrupt experiments with rescues.

Fire Aura now visibly burns defeated critters up in flickering orange/yellow flames, fading into smoke and a small ash puff. The 1.5-second animation awards points once and pauses with gameplay, just like other aura defeats.

The toy chest accepts delivery on contact with its visible lid or body once all items are collected. This also works in the Power-Up Lab: delivering all six toys completes the session and lets you return to the title. Test Again still resets experiments while playing.

**Flip Kick Aura** lasts 10 seconds. Its collector visibly backflips, then kicks a nearby critter away with an impact burst and stars (48-pixel clear-path range). The animation leaves movement physics unchanged. It rotates through normal room bonuses, works for all helpers, supports saved ON/OFF timers, and is selectable in the Power-Up Lab with a practice critter.

**Corkscrew Aura** lasts 10 seconds. Its collector performs a twisting corkscrew trick and defeats critters within 52 pixels through clear paths, with a spinning knockback and purple spiral trail. It works for the player and helpers, rotates through room bonuses, supports saved ON/OFF timers and can be selected in the Power-Up Lab. The trick animation does not alter movement physics.

**Sleep** lasts 10 seconds and puts nearby critters (within 88 pixels through a clear path) to sleep for **5 seconds**. Sleep itself never defeats them or awards points. Sleeping critters stop moving and cannot hurt anyone; helpers leave them alone. They show closed eyes and floating Zzz, then wake up. Each critter is affected once per Sleep pickup, so standing nearby does not keep resetting its nap. Sleep is selectable in the lab with a practice critter, works for all collectors and supports saved ON/OFF timers.

**1080 Spin Aura** lasts 10 seconds. Its collector performs three full rotations (1080 degrees) over a 1.2-second trick, with mint-green trails, and defeats nearby critters within 56 pixels through clear paths. It works for all collectors, rotates through room bonuses, supports saved ON/OFF timers, and has a lab practice critter. The trick leaves collision physics unchanged.

`BAD_DEFS` / per-actor `bad` timers define 24 negative pickups. `makeBadPickups` places `1 + round(2 × min(1, difficultyIndex / 23))` bad pickups per ordinary room (1 early, 3 late, capped at the number of good power-ups), spread evenly and deterministically on clear flat ground, separate from chores and powers. In play they are drawn with a pulsing red radial aura and a red outline (`outlined(..., "#c4001a")`) so they read as "bad" at a glance. `collectBadPickups` claims once and applies only to its collector. `tickPowers` also ticks bad timers during play. Glue bypasses movement, helper darkness pauses its movement, slow/reverse/nojump/bounce alter only that actor. The player-only fixed black overlay is below touch/play controls, with no pointer interception. Room starts clear penalties; training/lab omit bad pickups.

## Bad Pickup Testing Lab

Open **Bad Pickup Lab (V)** on the title screen or choose it in Level Select. After the intro, choose any of the 24 bad effects and a tester: you, Isaac, Annie, Daniel, Colin or Andrew. The effect applies only to that tester. **Test Again** resets and repeats it; **Exit Lab** returns to the title. Andrew watches unless he is the tester. The timer is unlimited, and blackout keeps the test controls, movement, Pause and Mute visible. No random pickups or enemies interrupt the test. Existing rooms keep their order.

The 15 added bad types use personal movement/gravity/jump modifiers, held crouch, sliding target response, per-character render jitter, player-only fog/blindfold overlays, collection gating and combat-aura/Sleep gating. The lab selector reads `BAD_DEFS` dynamically, so all 24 effects are testable on all six characters. Normal rooms retain equal good/bad pickup counts.

`drain` (5s) doubles only its owner’s active power timer usage; stored OFF timers remain untouched. `lure` (6s) steers nearby awake critters toward the nearest afflicted actor within 128px and tile line-of-sight. Bad lab tests seed Speed Boost or a practice roach respectively. There are exactly 23 `POWER_DEFS` and 24 `BAD_DEFS` entries.

## Level Select and Title Layout

`drawSelect` shows a compact grid: `SEL_COLS = 8` cards of 59 px, each with just the level number and its item icon. The optional practice rooms (Training, Power-Up Lab, Bad Pickup Lab) are tinted teal. The highlighted level's full name and chore show in a panel under the grid, so long names never have to fit inside a card. Mouse hover (not touch) highlights a card. On the title, `drawMenuSiblings` takes a custom `offsets` list and `hideName`: the crew jumps below the subtitle without name tags, and Annie (with her balloon) stands at the side so nothing overlaps the title text.


### Platform Phase

`phase` lasts six seconds for its collector. Player and helper landing checks ignore `=` tiles and moving platforms while active, detach current rides immediately, and retain solid-floor collision. Andrew uses grounded movement while phased, then resumes flight. The bad lab places the selected tester on a thin shelf over safe ground.
