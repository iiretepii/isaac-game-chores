# 03 – Characters and Critters

## The Player

- **Look:** a kid in a backwards yellow cap and red shirt, riding a turquoise **bicycle** with spinning spokes and moving pedals.
- **Hitbox:** 10 × 14 px standing, 10 × 8 px ducking. You can only stand back up when there's headroom.
- **Moves:** run, variable-height jump, one double jump, duck.
- **MarioKart Toy Room:** the player drives a red Standard Kart; Isaac rides a Flame Rider with Hot Wheels and Annie a pink Sport Bike. These are hand-drawn pixel-art versions of MarioKart 8 Deluxe vehicle models, rendered only in that room during intro, play, pause and chore-complete scenes. Controls and collision boxes are unchanged; Annie retains her balloon.
- **Greeting:** when the siblings appear, the player says a random greeting in a speech bubble (21 options in `GREETINGS`, such as "HEY PAL!", "NO CAP, HI!" and "Sup Bro!").

## Siblings: Isaac and Annie

| | Annie (little sister) | Isaac (big brother) |
|---|---|---|
| Look | Pigtails, pretty pink dress, pink balloon | Red shirt, blue cap, blue-and-red name label |
| Ride | Purple skateboard; pink Sport Bike in MarioKart Toy Room; pink race car #2 on the race track | Original **neon light-bike**: black body, red neon edges, glowing disc wheels, red light trail (Flame Rider with Hot Wheels in MarioKart Toy Room; blue-and-red race car #3 on the race track) |
| Speed | 176 px/s | 176 px/s |
| Follows at | 24 px behind the player | 62 px behind the player |
| Starts collecting at | Immediately in her room and the Whole House; **33%** of the time limit left elsewhere | Immediately in his room and the Whole House; **20%** elsewhere |
| Arrival line | "I'll help all day! (for cookies)" | "Vrrrm! Neon light-bike, baby!" |
| Rush line | "TURBO MODE! I'LL GRAB SOME!" | "TURBO MODE! I'LL GRAB SOME!" |

**Abilities** (both have the `ace` flag in `SIBS`; Annie is just as good as Isaac):
- They look further ahead for walls, gaps and critters (12 px versus 4 px; critters 70 px versus 44 px). Outside their own bedroom and the Whole House, they hunt the first live critter in the enemy list that is within 280 px horizontally of the player, 320 px horizontally of the sibling and 90 px vertically of the sibling, ahead of following or collecting. Their rides defeat any critter they touch from any side ("ZAP! +100"), with a slightly bigger zap area than their bodies.
- Neither sibling fumbles obstacles or trips.
- **Annie's balloon** (`balloon:1` in `SIBS`): she carries a pink balloon on a string. When she is in the air and no longer rising fast (`vy > -60`), gravity drops from 1300 to 680 px/s² and her fall speed is capped at 230 px/s (normally 600), giving a short float at the top of each jump and a gentle descent. Her name label sits above the balloon.
- **Annie's outfit** (`dress:1` in her palette): a pink dress with puff sleeves, a bow at the waist and a flared, ruffled skirt, drawn over the usual kid sprite in `drawKidRaw`.
- **Race cars** (`drawRaceCar`, used when `onRaceTrack()`): on Race Track Rumble the player (orange car #1, white helmet), Annie (pink car #2, pink helmet, still with her balloon) and Isaac (blue car #3 with a red stripe and red helmet, his favorite colors) drive race cars instead of the bike, skateboard and light-bike. Daniel (green #4), Colin (purple #5) and Andrew (orange #6) also drive cars there. Everyone wears a striped racing helmet with a dark visor. Only the look changes; hitboxes and physics are the same.
- **Isaac's name label** is blue with a red shadow (his favorite colors) on every level. He wears a red shirt and a blue cap (palette `shirt: #e53935`, `cap: #1e88e5`).

**Behavior spec:**
- **Arrival:** all five helpers appear next to the player as soon as the level starts.
- **Normal mode:** outside their own bedroom and the Whole House, they follow a spot behind the player and stop and face the same way when the player stops.
- **Their own rooms:** Isaac collects immediately in Isaac’s Room, and Annie collects immediately in Annie’s Room, prioritizing chores over hunting. The other sibling retains their usual timer threshold.
- **Whole House:** all five helpers enter collection mode immediately and remain in it for the entire level. Chore collection takes priority over hunting nearby critters; contact zaps and stomps still work.
- **Rush mode:** throughout their own bedroom and the Whole House, or when the time left elsewhere is at or below their threshold, they pick items (penalizing ones near critters in the target score, splitting work between them, giving up on an item after 2 s without progress and retrying it 4 s later) and drive to them.
- **Physics:** terrain collisions match the player (walls, one-way and moving platforms); Annie's balloon changes her gravity and fall speed as described above. The AI decides when to jump (walls, gaps, critters, LEGO), double jump (over pits, up to high items) and duck (low ceilings).
- **Damage:** downward stomps defeat critters (+100) and bounce the sibling upward; other critter contact triggers their ace zap (+100). LEGO hits bounce them back ("OOPS!") and falls respawn them on safe ground ("BACK!"). Neither costs time.
- **Delivery:** siblings never deliver; only the player can finish the level.

## Cousins: Daniel and Colin

Daniel and Colin are also entries in `SIBS`, sharing `updateSibs`, `chooseSiblingTarget`, `moveSibling`, `siblingCritters` and `drawSibling` with Isaac and Annie. Both appear immediately, move at 176 px/s and have `ace:1`: ducking, double jumping, terrain/platform collisions, collecting, critter stomps/contact zaps, LEGO recovery and fall respawns use the same code. Only the player completes delivery.

| | Daniel | Colin |
|---|---|---|
| Look | Green shirt, yellow cap, green name label | Purple shirt, teal cap, purple name label |
| Ride | Green monster truck normally; green race car #4 with helmet in Race Track Rumble; Standard Kart in MarioKart Toy Room | Turquoise-and-purple surfboard normally; purple race car #5 with helmet in Race Track Rumble; Standard Kart in MarioKart Toy Room |
| Follows at | 100 px behind | 138 px behind |
| Collects at | 20% time remaining; immediately in his own room and throughout Whole House | 33% time remaining; immediately in his own room and throughout Whole House |

Helper configuration uses `rush`, `follow`, `ownTheme`, `kart`, `color` and `neon` rather than treating every nonzero index as Isaac. Isaac and Annie retain their own-bedroom collection behavior; Daniel owns `danielroom` and Colin owns `colinroom`, so they also prioritize chores throughout their own rooms. All five share item reservations, so they choose separate targets. `drawMenuSiblings` lays out five helpers on the title, intro, clear and ending screens; the intro lineup is scaled to fit beneath its instructions.

## Cousin Andrew: winged helper

Andrew is the fifth `SIBS` entry (`fly:1`), with an orange shirt, blue pants/cap and animated white-and-blue wings. His belly-down body uses the original `drawKidRaw` sprite and palette, with its head clipped out; the same original head is drawn upright, looking forward. The original face and wings remain unchanged. He appears immediately and flies at up to 352 px/s, and keeps you company with free, organic flight rather than a fixed offset: he trails a lazy anchor behind you, picks a new hover spot every 1.6–4 s (usually behind, sometimes ahead or overhead), drifts on a slow figure-eight, steers with momentum so he eases in and overshoots slightly, looks at you while hovering and banks into turns. He collects at 33% time remaining or immediately in his Sky Room and Whole House. He uses shared target reservations, pickup scoring and critter contact/stomp handling. He prioritizes collection over critter-hunting detours. Only the player delivers.

`moveFlyingHelper` steers vertically toward item height, flies across gaps, climbs around obstructions, respects solid walls and descending one-way platforms, and keeps him inside world bounds. He can take LEGO damage when flying low; brief damage rest pauses flight. He does not use the ground helpers’ gravity or double jump. Ordinary rooms and menu lineups retain his wings. In Race Track Rumble he drives orange race car #6 with a helmet, and in MarioKart Toy Room he drives a Standard Kart. Both vehicle rooms use ground-helper physics, including ducking and double jumping. The menu lineup includes him on the left, with the ending’s Mom moved outward to leave space.

## The Parents: Mom and Uncle Pete

Drawn by `drawMom(x,y,mood)` and `drawPete(x,y,mood)` as 22 × 52 px figures with the usual outline (`mood` 1 = angry, 0 = happy).

| | Mom | Uncle Pete |
|---|---|---|
| Look | Very pretty: long black hair with side-swept bangs, lashes, blush, gold earrings, purple dress | Very handsome: swooped brown hair, strong jaw, navy Chicago Bears #34 jersey with an orange C patch and orange-and-white sleeve stripes, belt, dark pants |
| Lose screen ("Parents are home!") | Very mad (`parentMad`): V eyebrows, squinting eyes, red cheeks, open frown with gritted teeth, anger mark, steam | Same very mad face. Both are animated yelling: mouths flap open and shut with shout lines, a shaking fist goes up (`madArm`), and they bounce and jitter |
| Victory screen | Smiling, standing to the left of the kids | Grinning, standing to the right of the kids |

## Critters

Speeds are in pixels per second; critters run about 6% faster per `difficultyIndex` step, which follows the room's position (up to about 2.4× on the Whole House). "Fly" critters bob on a sine wave along a short path. "Walk" critters patrol and turn at walls, gaps and LEGO bricks. Any critter can be stomped from above.

| Key | Critter | Movement | Speed | Levels |
|---|---|---|---|---|
| `dust` | Dust bunny | walk | 30 | 8, 14, 17, 23, 46 |
| `roach` | Cockroach | walk | 55 | 8, 14, 15, 18, 46 |
| `roomba` | Robot vacuum | walk | 75 | 3, 7, 9, 13, 26, 28, 29, 31, 32, 33, 34, 38, 41, 44, 46 |
| `cat` | Cat | walk | 50 | 6, 9, 18, 19, 22, 35, 38, 39, 46 |
| `dog` | Dog | walk + hop | 90 | 7, 10, 22, 32, 35, 44, 46 |
| `rat` | Rat | walk | 65 | 3, 13, 22, 23, 24, 32, 46 |
| `mouse` | Mouse (small and gray, with big pink ears and a long tail) | walk | 72 | 35, 46 |
| `parrot` | Parrot (green with a red head, flapping blue-tipped wings) | fly | 50 | 35, 46 |
| `bee` | Bee | fly | 40 | 5, 10, 13, 42, 43, 45, 46 |
| `spider` | Spider | walk | 60 | 15, 16, 17, 18, 23, 24, 36, 46 |
| `bat` | Bat | fly | 55 | 5, 24, 36, 46 |
| `bubble` | Soap bubble | fly | 35 | 4, 5, 6, 14, 15, 19, 21, 39, 41, 46 |
| `zap` | Lightning bolt | fly (jittery) | 65 | 20, 21, 33, 46 |
| `ant` | Ant | walk | 70 | 16, 19, 33, 46 |
| `hamster` | Hamster | walk + hop | 85 | 6, 16, 17, 25, 28, 35, 38, 39, 40, 42, 43, 44, 46 |
| `mite` | Dust mite | walk | 45 | 22, 46 |
| `bzombie` | Blocky zombie | walk | 32 | 1, 30, 46 |
| `bskel` | Blocky skeleton | walk | 42 | 1, 30, 46 |
| `bspider` | Blocky spider | walk | 62 | 1, 30, 46 |
| `hisser` | Hissing bush-block (original; flashes when near) | walk | 38 | 1, 30, 46 |
| `tabby` | Orange tabby cat | walk | 50 | 2, 25, 46 |
| `husky` | Husky | walk + hop | 72 | 2, 46 |
| `pom` | Pomeranian | walk + hop | 80 | 2, 25, 46 |
| `duck` | Duck | walk | 40 | 4, 12, 46 |
| `turkey` | Turkey (fan tail, blue head, red wattle) | walk | 52 | 7, 37, 46 |
| `goose` | Goose (flashes HONK) | walk | 60 | 12, 26, 46 |
| `swan` | Swan | walk | 35 | 12, 46 |
| `invader` | Pixel space invader (original 8-bit alien, legs flick every frame) | fly | 45 | 27, 31, 46 |
| `chomper` | Yellow chomper that opens and closes its mouth, munching dots | walk | 72 | 3, 27, 41, 46 |
| `ghosty` | Cyan arcade ghost with a wavy hem and eyes that look where it goes | walk | 52 | 27, 29, 31, 36, 46 |
| `squirrel` | Squirrel | walk + hop | 85 | 4, 12, 26, 29, 40, 42, 43, 45, 46 |
| `weed` | Walking weed | walk | 38 | 11, 40, 46 |
| `slime` | Slime | walk | 42 | 21, 28, 34, 46 |

## Chore Items and Drop-offs

| Level | Item (sprite key) | Drop-off (sprite key) |
|---|---|---|
| Isaac's Room | `dragon` | `toychest` (pretend treasure chest with the same green toy dragon painted on the front) |
| Annie's Room | `doll` | `dollhouse` (wide Neuschwanstein-style castle) |
| Daniel's Monster Jam Room | `monstertrucktoy` (four toy truck colors, oversized wheels) | `monsterarena` (arena garage) |
| Colin's Surf Shack | `surfboardtoy` (four striped board colors) | `surfrack` (wooden surfboard rack) |
| Mom's Room | `jewelry` (necklaces, rings and earrings) | `jewelrybox` |
| Uncle Pete's Room | `bearsgear` (Bears jerseys, footballs and caps) | `bearslocker` |
| Kitchen Catastrophe | `dish` | `dishwasher` (built into a counter) |
| Living Room Lego-Land | `pillow` (fluffy throw pillow in 10 colors) | `creamcouch` (wide cream sofa, 56 px like the ending couch, with no pillows on it) |
| Backyard Bonanza | `leaf` | `bag` |
| Garden Glow-Up | `oldflower` (pulled-up dandelion clump: toothed leaves, yellow flowers, a white puffball, dirt and roots) | `compost` |
| Pool Party Panic | `towel` | `towelbasket` |
| Garage of Doom | `trash` (tied black trash bag, crushed soda can with a banana peel, or apple core and fish bones, with stink lines) | `can` (a big green dumpster) |
| Laundry Room Pee-Yew! | `undies` | `washer` (washer, dryer and hamper) |
| Bathroom Blunder | `poop` | `toilet` |
| Home Office Havoc | `paper` | `recycle` |
| Library Book Roundup | `book` | `libraryshelf` |
| Music Room Mayhem | `score` | `bookshelf` |
| Arts & Crafts Chaos | `paint` | `paintshelf` |
| Tech Room Trouble | `robot` | `workbench` (a very big robot) |
| Science Lab Scramble | `testtube` | `labrack` |
| Workout Room Workout | `weight` | `weightrack` |
| The Spooky Basement | `shirt` | `dryer` (washer, dryer and hamper) |
| Attic of Antiques | `ornament` | `trunk` |
| Pet Room Pandemonium | `chewtoy` (squeaky bone, ball or rubber mouse) | `petbasket` (wicker toy basket with a napping puppy) |
| Race Track Rumble | `tire` (racing tire with a silver rim) | `tirerack` (red metal tire shelf) |
| Game Room Glitch | `videogame` (a variety of game controllers: classic flat pad, rounded pad with colored buttons, arcade joystick, twin-stick pad) | `gameshelf` (CRT TV showing an alien, a console and spots for controllers) |
| Money Room Millions | `coin` (gold coins) | `coinchest` (a wide wooden chest with gold bands) |
| MarioKart Toy Room | `kartbike`: alternating `toykart` / `toybike` (miniature karts and bikes with red- or green-capped drivers) | `kartgarage` (two-tier display garage) |
| Minecraft Block Room | `diamondblock` (isometric turquoise toy diamond blocks) | `blockchest` (wide wooden storage chest with blocks inside) |
| Roblox Avatar Roundup | `avatar` (classic yellow noobs, red-capped Guests, builders and modern hair avatars) | `avatarshelf` (two-tier display shelf) |
| GTA V + VI Toy Room | `citytoys`: alternating `sportscar` / `cruiserbike` (colorful toy sports cars and motorcycles) | `citygarage` (neon two-tier display garage) |
| LEGO Builders Room | `legobrick` (colorful LEGO-style bricks) | `legobin` (yellow-lidded LEGO storage bin) |
| Trophies and Medals Room | `awards`: alternating `trophy` / `medal` (gold, silver or bronze) | `trophyshelf` (wooden trophy cabinet with glass shelves and a gold plaque) |
| Charging Room Chaos | `chargecable` (coiled charging cables in four colors, with USB-style plugs) | `cabledock` (wall organizer with cable hooks and a charging strip) |
| Halloween Haunt | `carvedpumpkin` | `pumpkinbucket` |
| Thanksgiving Feast | `pieslice` | `pietable` |
| Christmas Cheer | `gift` | `gifttree` |
| Valentines Day Love | `valentinecard` | `heartbox` |
| St Patricks Day Luck | `shamrock` | `luckypot` |
| April Fools Day Pranks | `pranktoy` | `prankbox` |
| Easter Egg Hunt | `easteregg` | `eggbasket` |
| Mother's Day Blooms | `bouquet` (colorful tied flowers) | `momvase` (Mom's vase on a table) |
| Father's Day Surprise | `necktie` (striped ties in four colors) | `dadrack` (Dad's gift rack) |
| Andrew's Sky Room | `flyingtoy` (toy planes, helicopters and kites) | `toyhangar` |
| Balcony Reading Break | `reading`: alternating `newspaper` / `magazine` | `readingbasket` (reading basket) |
| The Whole House!! | `mix` (including the same colorful `pillow` collectibles as Living Room) | `couch` (reuses `creamcouch` with matching red, yellow and blue throw pillows) |
| Training Room (optional) | `toy` | `toychest` |
| Power-Up Testing Room (optional) | `toy` | `toychest` |
| Bad Pickup Testing Lab (optional) | `toy` | `toychest` |

Some sprites change by position (`itemSeed`), including paint-bucket colors, robot-part shapes (gear, head, claw, battery), weight types (dumbbell, kettlebell, plate), towel colors, pillows and game controllers.



Isaac’s Room uses a pretend wooden treasure chest (`toychest`) with gold-colored straps and a keyhole. The static dragon painted on the outside is drawn with the same `drawItemRaw('dragon')` sprite as the room’s collectibles.

## Room-owner intro messages

The first four rooms show their owners’ requested lines on the about-to-start screen:

- **Isaac:** “My toy dragons are flying all over my room! Dragons in dragon treasure chest. Now! Oh, and I’ll help you”
- **Annie:** “My Barbie dolls are partying all over my room! Put them in my toy Barbie doll castle. Now! Oh, and I’ll help you”
- **Daniel:** “My toy monster trucks are driving all over my room! Toy monster truck shelf. Now! Oh, and I’ll help you”
- **Colin:** “My toy surfboards are surfing all over my room! Toy surfboard shelf. Now! Oh, and I’ll help you”

Andrew’s Sky Room keeps its original intro message without the added ending.

Each message is prefixed with the owner’s name. These messages use 8 px lettering (`introSize: 8` or the default) and a wider message card to keep the full text readable. The dialogue uses clean, unshadowed text. Chore items, return spots and helper greetings are retained.

## Bonus power-ups

All fourteen power-up types are separate from `lvl.items` and do not increment `P.carry`. The player or any of the five helpers can collect them; each pickup activates only its collector’s power. Their independent timers live in each character’s `powers` object. Shield protects the collector, speed multiplies the collector’s ground movement or Andrew’s flight by 1.5, and magnet pulls chores toward that character. Magnet pickups still enter the shared chore tally once, with normal helper scoring. Helper effects and countdowns appear on that helper; the player HUD shows only the player’s powers.

The eleven additional powers are Jump Boots, Feather Float, Triple Jump, Star, Fire Aura, Ice Aura, Slow Aura, Double Points, Rescue Balloon, Item Compass and Ghost Bridge (see the README for durations). Grounded helpers use jump/fall powers; Andrew retains flight outside vehicle rooms. Ghost Bridge gives only its collector invisible one-way platforms over bounded gaps, disappearing when the 12-second timer expires. Helpers with it can ride across pits without jumping.

Andrew rescues the player or any other helper who falls into a gap while he is present, except in Race Track Rumble and MarioKart Toy Room. In those two rooms he stays in his vehicle and cannot rescue anyone; normal fall rules and personal Rescue Balloon powers still apply. He swoops in with his wings and carries them to the **closest platform** to where they fell, ahead or behind (flat ground at least 2 tiles wide, or a one-way shelf), without a time penalty or using their Rescue Balloon. He can catch teammates during an ongoing rescue; he cannot rescue himself.

All five siblings and cousins jump in sync with the player on the title, level-complete and game-ending screens. The about-to-start lineup stays still.

Andrew moves twice as fast as before (352 px/s). He waits until a descending teammate is falling below the playable area, leaving jumps and moving-platform landings uninterrupted, reacts in the same update, and visibly carries the rescued character to safety over 1.8 seconds. Another fall can trigger a rescue immediately, even during his swoop.

During a rescue the passenger stays visible below Andrew, follows his slow carry arc and cannot move or fall again until landing. Catching is immediate; only the carry back is slow. Pausing freezes the carry, and starting a room clears it.

**Helpers don't fall into gaps.** When a ground helper (Annie, Isaac, Daniel or Colin) reaches a pit, they cross it with a guaranteed "big hop": a smooth arc to the far bank. If a normal jump ever leaves one falling with nothing below, they hop to the nearest solid ground instead. The wide late-game gaps stay a challenge for you, while the helpers keep up without needing constant rescues.

When Andrew rescues **you**, he calls "I GOT YOU!", you say **“W Andrew!”** in a speech bubble during the carry and briefly after landing, and a "SAVED BY ANDREW!" note floats up. Rescues of other helpers are quiet: just a puff and the carry back, with no messages.

Sibling and cousin greetings, cleanup lines, power-up announcements and Andrew’s rescue calls appear in small speech bubbles attached to their speaker. Helpers **take turns**: only one helper bubble shows at a time, other lines wait in a short queue (stale lines are dropped), and each line shows for at most about 2 seconds. Bubbles are compact cream boxes in a small font with a thin outline, a tail, and a stripe in the speaker's color. A helper's pickup floats a small "+1" in their color. Code: `helperSays` queues lines in `talkQ` (at most 3, each shown up to 2.2 s, dropped after 3 s), `updateTalk` starts the next one when nobody is talking (0.35 s pause between speakers), and `drawSpeechBubble` draws the bubble (6 px text, up to 124 px wide). Family room introductions show a speech bubble beside the speaking character; parent phone messages stay in the intro panel.

After you say “W Andrew!”, Andrew replies **“Happy to help!”** in his own speech bubble. The reply follows after a short pause and pauses with the game.

The player has room-specific “YOU SAY” intro dialogue in Living Room, Library, Race Track Rumble, MarioKart Toy Room, Minecraft, LEGO Builders Room and Whole House. Their bubble and portrait alternate with the existing room message every four seconds, starting with the player.
