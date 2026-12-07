# 04 – Audio

All music and sound effects are synthesized live with the Web Audio API. The game uses no audio files; the MP3s in `music/` are recordings for listening.

## Music Style Registry

Each entry in `STYLES` is `{name, bpm, spb, bar, bars, play(step, time, stepDuration)}`:
- `spb` is steps per beat.
- `bar` is steps per bar.
- `bars` is the loop length in bars.
- Optional `rub(step)` stretches step lengths for rubato.

| Key | Song | BPM | Steps/beat | Steps/bar | Bars | Used in | Recording |
|---|---|---|---|---|---|---|---|
| `french` | *Petite Valse Du Matin* | 66 | 1 | 3 | 16 | Title screen | `music/00-title.mp3` |
| `rock` | *Radical Rock* | 144 | 2 | 8 | 8 | Isaac's Room | `music/01-isaacs-room.mp3` |
| `princess` | *Once Upon A Tidy Room* | 150 | 2 | 6 | 16 | Annie's Room | `music/02-annies-room.mp3` |
| `monsterjam` | *Stadium Stomp* (original) | 148 | 4 | 16 | 16 | Daniel'S Monster Jam Room | `music/03-monsterjam.mp3` |
| `surfrock` | *Surfs Up Shuffle* (original) | 136 | 4 | 16 | 16 | Colin'S Surf Shack | `music/04-surfrock.mp3` |
| `skyhop` | *Wings Above the House* (original) | 120 | 4 | 16 | 16 | Andrew's Sky Room | `music/05-skyhop.mp3` |
| `momwaltz` | *Jewel Box Waltz* (original) | 100 | 4 | 12 | 16 | Mom's Room | `music/06-momwaltz.mp3` |
| `bearsgroove` | *Bears Cleanup Drive* (original) | 144 | 4 | 16 | 16 | Uncle Pete's Room | `music/07-bearsgroove.mp3` |
| `jazz` | *Cool Kitchen Jazz* | 150 | 2 | 8 | 8 | Kitchen Catastrophe | `music/08-kitchen.mp3` |
| `pop` | *Poptastic Pop* | 118 | 2 | 8 | 8 | Living Room Lego-Land | `music/09-living-room.mp3` |
| `french2` | *Les Petits Peintres* (no longer used by a level) | 112 | 2 | 8 | 16 | — | — |
| `hiphop` | *Backyard Boom-Bap* | 90 | 4 | 16 | 4 | Backyard Bonanza | `music/10-backyard.mp3` |
| `garden` | *Seashell Sunday* | 104 | 2 | 8 | 16 | Garden Glow-Up | `music/11-garden.mp3` |
| `pool` | *Cannonball Calypso* | 128 | 4 | 16 | 16 | Pool Party Panic | `music/12-pool.mp3` |
| `techno` | *Garage Funk-Techno* | 126 | 4 | 16 | 4 | Garage of Doom | `music/13-garage.mp3` |
| `polka` | *Oompah Undies Polka* | 132 | 2 | 4 | 16 | Laundry Room Pee-Yew! | `music/14-laundry-room.mp3` |
| `crooner` | *Bathroom Amore* | 228 | 2 | 6 | 16 | Bathroom Blunder | `music/15-bathroom.mp3` |
| `muzak` | *Muzak For Meetings (Vol. 3)* | 104 | 2 | 8 | 8 | Home Office Havoc | `music/16-home-office.mp3` |
| `library` | *Where the Books Open Up* | 108 | 2 | 8 | 16 | Library Book Roundup | `music/17-library.mp3` |
| `practice` | *Piano Practice (Mom Is Listening)* | 100 | 4 | 16 | 49 | Music Room Mayhem | `music/18-music-room.mp3` |
| `punkska` | *Paint the Town (Tie-Dye)!* | 184 | 2 | 8 | 16 | Arts & Crafts Chaos | `music/19-arts-and-crafts.mp3` |
| `silly` | *Beep Boop Banana Boogie* | 150 | 2 | 8 | 8 | Tech Room Trouble | `music/20-tech-room.mp3` |
| `science` | *Mad Science Slam* | 112 | 4 | 16 | 16 | Science Lab Scramble | `music/21-science-lab.mp3` |
| `workout` | *Maximum Reps!!!* | 140 | 4 | 16 | 8 | Workout Room Workout | `music/22-workout-room.mp3` |
| `romantic` | *Nocturne In The Basement* | 66 | 4 | 16 | 32 | The Spooky Basement | `music/23-basement.mp3` |
| `baroque` | *Little Fugue in the Attic* | 84 | 4 | 16 | 20 | Attic of Antiques | `music/24-attic.mp3` |
| `pets` | *Wag Wag Woof Woof!* | 168 | 4 | 16 | 16 | Pet Room Pandemonium | `music/25-pet-room.mp3` |
| `racerock` | *Radical Race Rock* | 240 | 2 | 8 | 32 | Race Track Rumble | `music/26-race-track.mp3` |
| `chiptune` | *Press Start to Clean!* | 150 | 4 | 16 | 16 | Game Room Glitch, Training Room | `music/27-game-room.mp3` |
| `legosnap` | *Snap Together Stomp* (original) | 132 | 4 | 16 | 16 | LEGO Builders Room | `music/34-lego-room.mp3` |
| `champions` | *Champions' Parade* (original) | 116 | 2 | 8 | 16 | Trophies and Medals Room | `music/35-trophy-room.mp3` |
| `money` | *Winter (8-Bit) – Vivaldi* | 116 | 4 | 16 | 16 | Money Room Millions | `music/28-money-room.mp3` |
| `grandprix` | *Castle Cup Celebration* (original) | 144 | 2 | 8 | 16 | MarioKart Toy Room | `music/29-kart-toy-room.mp3` |
| `blockgarden` | *Lanterns in the Block Garden* (original) | 72 | 2 | 8 | 8 | Minecraft Block Room, Balcony Reading Break | `music/30-minecraft-room.mp3` |
| `obby` | *Checkpoint Champions* (original) | 132 | 4 | 16 | 16 | Roblox Avatar Roundup | `music/31-roblox-room.mp3` |
| `cityradio` | *Two Cities, One Sunset* (original) | 108 | 4 | 16 | 16 | GTA V + VI Toy Room | `music/32-gta-room.mp3` |
| `charging` | *Fully Charged* (original) | 128 | 4 | 16 | 16 | Charging Room Chaos | `music/33-charging-room.mp3` |
| `halloween` | *Spooky Sugar Shuffle* (original) | 112 | 4 | 16 | 16 | Halloween Haunt | `music/36-halloween.mp3` |
| `thanksgiving` | *Harvest Home Hop* (original) | 106 | 4 | 16 | 16 | Thanksgiving Feast | `music/37-thanksgiving.mp3` |
| `christmas` | *A Very Merry Medley* (public-domain carols) | 160 | 4 | 16 | 41 | Christmas Cheer | `music/38-christmas.mp3` |
| `valentine` | *Hearts Together* (original) | 96 | 4 | 16 | 16 | Valentines Day Love | `music/39-valentine.mp3` |
| `stpatrick` | *Céilí in the Kitchen* (traditional Irish, public domain) | 120 | 4 | 16 | 30 | St Patricks Day Luck | `music/40-stpatrick.mp3` |
| `aprilfools` | *Whoops-a-Daisy* (original) | 138 | 4 | 16 | 16 | April Fools Day Pranks | `music/41-aprilfools.mp3` |
| `easter` | *Springtime Hop* (original) | 120 | 4 | 16 | 16 | Easter Egg Hunt | `music/42-easter.mp3` |
| `mothersday` | *Bouquets for Mom* (original) | 96 | 4 | 16 | 16 | Mother'S Day Blooms | `music/43-mothersday.mp3` |
| `fathersday` | *Dads Day Groove* (original) | 124 | 4 | 16 | 16 | Father'S Day Surprise | `music/44-fathersday.mp3` |
| `mix` | *Greatest Hits Medley* | — | — | — | — | The Whole House!! | `music/46-whole-house-medley.mp3` |
| `finale` | *Jubilee for a Job Well Done* | 148 | 2 | 8 | 24 | Ending screen | `music/47-ending-jubilee.mp3` |
| `sad` | *Grounded Until Forever* | 66 | 2 | 8 | 8 | "Parents are home!" fail screen (starts about 3 s after the honk and the lose jingle) | `music/48-fail-screen.mp3` |

## Volume Leveling

Each style has a `gain` trim (the `STYLE_GAIN` table) so that every song plays at about −35 dB RMS. The gentle pieces are set a little quieter: title and basement −38, music room and attic −37, library −37, fail screen −38. Money Room uses a 0.82 trim (about −35 dB RMS). The pet room song (about −32) and the ending fanfare (about −31) are set a little louder so the victory song stands out. The scheduler sets the music volume to `MUSIC_BASE × gain`, both for individual songs and for each song in the Whole House medley. After writing or changing a song, re-measure its loudness and update its trim.

## The Medley

`MIX` is the Whole House medley: a short "greatest hits" list of nine iconic songs, *Radical Rock* (Isaac's Room), *Once Upon a Tidy Room* (Annie's Room), *Paint the Town (Tie-Dye)!* (Arts & Crafts), *Wag Wag Woof Woof!* (Pet Room), *Radical Race Rock* (Race Track), *Press Start to Clean!* (Game Room), *Winter (8-Bit) – Vivaldi* (Money Room), *Snap Together Stomp* (LEGO Room) and *A Very Merry Medley* (Christmas). The scheduler plays one song at a time: the first `SAMPLER_BARS = 4` bars of each, at that song's own tempo, time signature, rubato and gain trim, with a record scratch and cymbal crash at each change. The loop is about 54 seconds and must stay under 1 minute. Individual rooms keep their full songs. Title, victory and fail-screen songs are not part of it. The last-15-seconds speedup still applies.

**Rule:** keep `MIX` short. The medley loop (the sum of 4 bars of each song) must stay under 60 seconds; check it before adding a song, and re-record `music/46-whole-house-medley.mp3` after any change. The 3D fork retains its separate audio snapshot unless explicitly updated.

## Instruments

All instruments are synthesis helpers in `index.html`:
- **Keyboards:** `piano`, `organ` (additive harmonics), `epiano` (FM), `harp`, `celesta`, `vibes`, `accordion`.
- **Brass and wind:** `horn` (warm horn section), `clarinet`, `trumpet`, `trombone` (slides), `tuba`, `sax`, `flute`, `panFlute`.
- **Leads and synths:** `kazoo`, `softLead`, `leadGtr` / `gtrNote` (waveshaper distortion), `popLead`, `pluck`, `supersaw`, `steelPan`, `robotBeep`, `croonVoice` (formant "ohhh"), `strings`, `mandolin`.
- **Basses:** `subBass`, `synthBass`, `acid`, `walkBass`, `boingBass`, `bubbleBass`.
- **Drums:** `kick`, `kick808`, `snare`, `hat`, `clap`, `ride`, `brush`, `crash`, `tom`, `cowbell`, `rKick`, `rSnare`, `rCrash`, `rTom`, `conga`, `rimshot`, `shaker`.
- **Effects and gags:** `scratch`, `squeak`, `clownHorn`, `cuckoo`, `slideUp`, `slideDown`, `bonk`, `burp`, `bubble`, `splash`, `whistle`, `hey`, `elevatorDing`.

Shared reverb comes from a convolver with a generated noise impulse (`reverb()`).

## Sound Effects (`SFX`)

| Effect | Sound |
|---|---|
| `jump` | Slide whistle up |
| `boing` | Stomp |
| `collect` | Arpeggio |
| `hurt` | Hurt sound |
| `fall` | Slide whistle down |
| `honk` | Car horn |
| `nope` | Not done yet |
| `win` | Kazoo fanfare |
| `lose` | Sad trombone |

## Recording MP3s

The recordings are made by running the game's code in headless Chromium:
1. **Swap the audio context:** replace `AC` with an `OfflineAudioContext`, and reset `revIn`, `gtrBus`, `leadBus`, `noiseBuf`, `master`, `musicGain` and `sfxGain` to nodes on that context.
2. **Schedule the song:** call each style's `play()` across one loop. Short loops repeat until the file is at least about 40 s long. For the Whole House medley, play `SAMPLER_BARS` bars of each `MIX` style in order, setting that style's gain and adding `scratch()` + `crash()` at each change, to record one full pass.
3. **Render:** render to WAV and normalize the peak to 90%. Gentle songs (title, basement, attic, music room, library) therefore sound louder than they do in the game.
4. **Convert:** encode as a 96 kbps MP3 with `ffmpeg`.

Files are numbered in level order (`00-title`, `01-…` through the medley). Inserting a level means renumbering the later files and updating the README links.

## Checklist: Adding a Song

1. **Write the style:** add a `STYLES` entry with a `play()` that only schedules notes at time `t`, with no game-state side effects except reading `state` and `timeLeft`.
2. **Wire it up:** add it to `MIX`, and set the level's `music` field.
3. **Record:** record the song MP3 and re-record the medley.
4. **Document:** update the README music table and this registry.

The toy-room track is an original orchestral racing fanfare, not the Royal Raceway composition or recording. Its 0.9 gain trim measures about −41 dB RMS over the rendered loop.

Minecraft Block Room uses an original sparse piano/ambient piece, with harp accents and no percussion. The 3.0 gain trim puts the rendered loop near −38 dB RMS; it is not a Minecraft soundtrack recording.

Roblox Avatar Roundup uses an original electronic dance track, Checkpoint Champions, with an obby/tycoon feel. It does not use audio from Roblox games. Its 0.85 volume trim measures about −36.4 dB RMS over the rendered loop.

GTA V + VI Toy Room uses an original synth/funk radio groove with electric piano, synth bass, saxophone and a soft synth lead. It does not include GTA recordings. The 1.6 volume trim measures near −35.3 dB RMS over the rendered loop.

Charging Room Chaos uses Fully Charged, an original electronic dance track with plucked arpeggios, synth lead, pads and a steady beat. Its 1.0 volume trim measures about −35.9 dB RMS over the rendered loop.

The seven holiday songs use 8.0 gain trims: measured in-game RMS is about −35.4 to −33.7 dB, with April Fools slightly louder for its prank accents. They are original synth arrangements. 

Mother’s Day and Father’s Day use original synth arrangements with 8.0 gain trims, measured at about −34.9 and −35.9 dB RMS respectively.

Daniel’s room uses an original stadium-rock synth arrangement; Colin’s uses an original bright surf-rock-inspired synth groove. Both have independent 8.0 gain trims.

Mom’s room uses a gentle original 3/4 synth waltz; Uncle Pete’s room uses an original stadium-style synth groove. Both have independent 8.0 gain trims.

The new Mom’s Room and Uncle Pete’s Room recordings measured approximately −35.8 and −35.6 dB RMS in-game before listening-file normalization.

### Christmas medley

`STYLES.christmas` is *A Very Merry Medley*: Jingle Bells, Silent Night, Deck the Halls, We Wish You a Merry Christmas and Joy to the World, all public domain. *Rudolph the Red-Nosed Reindeer* (1949) is still under copyright, so *We Wish You a Merry Christmas* stands in for it. Each carol is a `SONGS` entry with a melody (`[midi, sixteenths]`) that fills whole bars exactly, plus one chord string per bar. `"F/G"` splits a bar into equal parts, and `"C/G7/C/C"` gives one chord per beat. *We Wish* has a one-beat `pickup`. Per-song speed (`rub`) keeps Silent Night calmer. Before changing it, check three things: each melody's length equals `pickup + bars × bar length`, the chord list has one entry per bar, and every melody note on a beat belongs to its chord. Trim `gain: 1.95` (about −34.5 dB RMS, like the other holiday songs).

### St. Patrick's Day medley

`STYLES.stpatrick` is *Céilí in the Kitchen*, built from three traditional Irish tunes in `IRISH_TUNES`. Each tune is written in folk-tune shorthand (ABC notation), converted to `[midi, sixteenths]`, and played twice:

| Tune | Type | Key | Bar | Speed (`rub`) |
|---|---|---|---|---|
| *The Irish Washerwoman* | jig (6/8, 2-eighth pickup) | G | 12 sixteenths | 0.6 |
| *The Rakes of Mallow* | polka (2/4) | G | 8 sixteenths | 0.8 |
| *Drowsy Maggie* | reel (4/4) | E dorian | 16 sixteenths | 0.56 |

The fiddle (`fiddle`) adds a short grace-note "cut" before notes of a quarter or longer. A tin whistle (`flute` an octave up) joins the second time through. Accompaniment is a bass note and a `bodhran` hit on each beat, with bouzouki-style `pluck` chords between. Chords are one string per bar (`"Em/D"` splits it), using G, D, C, Am, Em and Em7. Before changing it, check that each tune fills `pickup + bars × bar` exactly and that every melody note on a beat belongs to its chord. A four-step bodhrán roll links the tunes, and a final E minor chord closes the loop (about 42 s). Trim `gain: 1.86` (about −34.6 dB RMS).

