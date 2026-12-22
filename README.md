# Cassette Crusader

A Galaga-style rhythm shooter that runs in your browser. **Your cannon only fires on the beat.** The swarm sways, dives and shoots in time with the music, and every wave you clear pushes the tempo up.

**▶ Play it: https://damonsea.github.io/starbeat-squadron/**

<p align="center"><img src="media/cassette.gif" width="340" alt="Cassette-tape track select: flipping through tracks while each cassette's reels spin to the beat"></p>

## Features

### Cassette-tape track select
Every track gets its own cassette, tinted in that track's colours. The label shows the name, style, difficulty and your best score, and the reels spin on every beat of the preview. Flip through with ← → and the next tape slides in, while the STARBEAT title pulses to the music.


### Tape-deck start
Press fire and the cassette drops into a CRUSADER deck, the door clunks shut, PLAY lights up and the reels roll into stage 1.

<p align="center"><img src="media/intro.gif" width="300" alt="Tape-deck start animation"></p>

### Shoot on the beat
A Perfect shot (within 55 ms of the beat) fires twin piercing shots, a Great shot (within 110 ms) fires one, and a Miss jams the cannon and resets your combo. Every 8 on-beat shots raises your multiplier, up to ×8. The swarm sways, dives and fires in time with the music, and each cleared wave adds 8 BPM. On the built-in tracks, the speed-up gets its own moment: a short break where your ship fires its thrusters, the stars streak past in hyperdrive and the new BPM ticks up on screen, and the music kicks up to the new tempo as the number lands.

<p align="center"><img src="media/gameplay.gif" width="300" alt="Gameplay: firing on the beat"></p>

### Formations
Every stage the swarm flies in and assembles into a new shape: the classic grid, a chevron, a diamond, waves, a downward arrow, rings, a giant cassette tape, a huge pixel-art Space Invader, a star, a spiral and a checkerboard. Each stage also has its own entrance: a swoop from the sides, rain sweeping across, a spiral, a conga line doing loop-de-loops, a burst from a single point, or two streams crisscrossing from the top corners.

Every tape tours the formations in its own order and has its own favourite entrances: Pixel Overture opens with the Space Invader, Mothership Strut with waves looping in, Liquid Velocity with an arrow raining down. The difficulty stars on each cassette are real too. Neon Drive plays a stage easier than its number, while the higher-rated tapes play a stage or more harder, with faster enemy bullets and more shooting and diving.

### Skull bosses
Every third stage brings in a skull boss: the Skull Ship, Skull King, Demon Skull and Ghost Skull, in that order. Its jaw snaps to the beat. When the red outline flashes under it, move. If the tractor beam catches you, land 4 Perfect shots in a row to break free and stun it. Every skull after the first is tougher: it's bigger, its tractor beam is wider, it brings a bigger escort (more flies, then a row of bees, then green bosses), and breaking free takes one more Perfect each time.

<p align="center"><img src="media/boss.gif" width="300" alt="Skull boss tractor beam and break-free"></p>

### Dual fighter
Galaga's signature move, fought out in the skull battles. If a skull's tractor beam pulls you all the way up, your ship isn't destroyed: it hangs as a red prisoner under the skull's jaw and you carry on with your next life. Beat the skull and your ship is freed: it spins down, docks beside you, and you fly as a dual fighter, firing twice the shots, into the stages that follow. Lose another life before the skull goes down and the prisoner is lost. A hit while dual costs one of the two ships, not a life. With lives to spare, getting caught on purpose can be worth the gamble.

### Screen filters
CRT, Game Boy, Monochrome, VHS, Virtual Boy, Vector (glowing outlines like an Asteroids cabinet), LCD (a Game & Watch screen with ghosting), Neon (bloom and light trails), Newspaper (halftone print) and Inverted (a photo negative). Press F to cycle through them, even in the middle of a run. You can also repaint the arcade cabinet: purple, crimson, cobalt, emerald, jet black, arctic white or woodgrain.

<p align="center"><img src="media/filters.gif" width="300" alt="Cycling through the screen filters"></p>

### Cassette pause
Pausing brings up the deck: the stop key clunks in and the reels wind down. Resume and the play key clunks in, the reels spin back up and the run carries on exactly where it stopped. The deck's own keys are the menu: press ▶ to resume, or ⏪ to rewind: the reels whirr backwards, the door opens, the cassette lifts out and you're back at the track select. Use ← → to pick a key and fire to press it, or click it.

<p align="center"><img src="media/pause.gif" width="300" alt="Cassette pause screen"></p>

### Song clear
Survive one of the recorded tracks to the end, or beat the Ghost Skull, the final boss at stage 12 on the built-in tracks, and you get a proper finale. The swarm blows up in a chain reaction, your ship launches through warp-speed stars while a fanfare plays, and a SONG CLEAR banner drops in with fireworks. Then your results tally up one line at a time: bugs destroyed (each kind, with its sprite), Perfects, Greats, Misses, best combo, accuracy and lives bonus. Your score counts up, an S, A, B or C rank stamps in, and NEW BEST! flashes when you beat your record. Press FIRE and the cassette ejects back to the track select while the preview fades in.

### Challenging Stage
Right after every skull (stages 4, 7 and 10) comes a bonus round. 40 bugs fly set patterns on the beat in groups of eight (loops, a big circle, a figure eight, a wave) and never shoot back. Wipe out a whole group for a bonus, and hit all 40 for a PERFECT worth 10,000.

### Lasers
Every 32 hits in a row, your shot becomes a blue **combo laser**: a beam that lasts a bar (at 64 it is a pink **Super Laser** that lasts two bars, at 96 and up a gold **Hyper Laser** that lasts three), follows your ship, chews through every bug in its column, burns the skull and cancels enemy bullets. The combo tube in the bottom right shows it: every 8 hits is a notch that steps up your multiplier, and a full tube fires the laser (the tube drains in the laser's colour while it burns).

From the second skull on, skulls fight back with a **laser sweep**: they charge up for two beats, then sweep a beam across the screen over a bar. It only fires on the beat, so slip across it in the gaps. The Ghost Skull's beam is a frost beam instead: it freezes you in a block of ice, and you mash fire to crack your way out while it keeps shooting. As the final boss it gets a cinematic entrance (letterbox, WARNING bands, a slow descent through falling snow and a title card), leans on the frost beam far more than its tractor beam, and goes out in a chain of explosions.

### Skull faces
The skulls react to you. They laugh when they swoop in and whenever you lose a ship, flinch at every hit, see stars when you break free of their beam, then turn red with rage and steam. They stay furious once they're down to their last quarter of health. Get your last ship captured and the skull eats it, crunches, and laughs as the tape dies.

### Modifiers
The swarm always closes in: 8 beats into a stage it starts creeping down toward you on every beat until you clear it. Stack modifiers for a bigger score: **Perfection** (×1.5, perfect or bust: anything less than Perfect is a Miss), **One Life** (×1.5), **Fragile** (×1.4, every miss costs a ship), **Cloak** (×1.4, enemies only show on each bar's sonar ping), **Flipped** (×1.2, the screen flips upside down) and **Double Time** (×1.3, the swarm runs at twice the beat while your shots stay on the song's beat), **Channel Surf** (×1.1, the screen filter flips on every beat), **Infestation** (×1.3, half again as many enemies in every stage), **Armored** (×1.3, every bug takes one extra hit), **Avalanche** (×1.4, the same but fast: the swarm reaches you in about 20 seconds), **Earthquake** (×1.1, the screen shakes hard on every beat and explosion), **Spotlight** (×1.25, the camera suddenly zooms right in on your ship for a few beats) and **Endless** (×1, the built-in tracks keep going past the final skull). They multiply with Blind and with each other. Pick them on the track select with ↑ ↓ (d-pad up/down or △ on a controller). Each one you pick shows as a sticker on the cassette, and every combination keeps its own best score.

### And also
- **Tutorial.** Turn on the **Tutorial** modifier and play Neon Drive for a guided run that teaches one thing at a time, ticking off each goal: move left and right, the beat gauge, firing on the beat, the combo meter (skipping a beat keeps your combo, a badly timed shot resets it), Perfect vs Great, your lives, your score, shooting a row of bugs, topping your combo up to 28 so you land the last 4 hits to fire the laser, killing 3 diving bugs, then a boss: stepping into its tractor beam (enemy fire can't hurt you while you're caught), breaking free with Perfects, letting it take your ship prisoner, destroying the boss to rescue it, and flying the twin fighter. The HUD fades in piece by piece as it's introduced, you can't lose a ship, and finishing plays the normal Song Clear (fireworks, results, rank) before ejecting back to the cassette select. It never unlocks tracks, and the modifier switches itself off when you finish. It only works on Neon Drive, and a New Game always runs it straight after the intro, before you get the cassette deck and Neon Drive.
- **Shields.** Whenever you can't be hurt, a cyan bubble shows it: while a tractor beam holds you ("SHIELDS UP!"), just after you respawn, and during the Solo Flight solo. It pulses on the beat, enemy shots shatter off it, and breaking out of a beam pops it.
- **Title screen.** It opens like switching on an old arcade cabinet (CRT warm-up and a system check) before the title screen, where the Cassette Crusader cartridge (a pixel-art cover of your ship over a planet) is the logo and the Super Earth theme plays. NEW GAME plays the intro and hands you the cassette deck (it re-locks tracks and clears grades if you already have a save, after asking; high scores and settings are kept). CONTINUE takes you straight to the cassette select. The "< TITLE" button in its top-left corner (or Esc) returns here.
- **10 tracks on two shelves.** The **Campaign** shelf holds the tracks the game makes and the **Bonus Tracks** shelf holds the recorded songs, starting with Swarm Song. Press Tab or Q / E (L1 / R1 on a controller), or tap a shelf tab, to switch. Each shelf is a ladder. A new game hands you Neon Drive. On the Campaign, beating the final skull unlocks the next track (Neon Drive → Mothership Strut → Pixel Overture → Liquid Velocity → Solo Flight). Each Bonus Track has its own challenge: **Swarm Song**, beat Neon Drive with a multiplier of 1.3; **Forever Time**, clear Swarm Song without losing a life; **Primate Pulse**, survive 5:00 of Endless on any Campaign track (it unlocks mid-run, and your best time shows on the locked slot); **Escapism**, clear Forever Time or Primate Pulse with a multiplier of 1.5. **Dark Duchess** (Road Rash), hit a 100 combo on Escapism (it unlocks the moment you hit it; your best combo shows on the locked slot). Locked tapes show as an empty slot that tells you what to beat. Five are generated live by the game: Neon Drive (synthwave), Mothership Strut (funk), Pixel Overture (chiptune), Liquid Velocity (drum & bass) and Solo Flight (disco rock, with an 8-bar guitar solo every 24 bars: the camera zooms in close like the Spotlight modifier and you fire on every note of the guitar solo (each lead note is a hit, shown on the beat guide). The swarm holds its fire and you can't be hit until the solo ends). The other four are recordings: Swarm Song by The Empire, Forever Time by Future Fighters, Primate Pulse by Space Monkeys and Escapism by Paranoid. (First Contact by Pink Void plays over the intro.) On those, the tempo stays fixed and you win by surviving to the end of the song. On Arcade tracks, the bar across the top shows your progress through the 12 stages, with skull markers on the boss stages (it's hidden in Endless).
- **PS5, Switch 2 Pro and standard controller support**, with rumble. The Switch 2 Pro Controller works wired in Chrome or Edge on a computer: the first time, click the small "Switch 2 Pro Controller found" button in the corner and pick the controller to wake it up; after that it wakes by itself.
- **An intro.** A New Game opens with a Damon Seas Productions boot screen and a short story cutscene, then the tutorial, then you're handed your cassette deck ("You'll need this. All the best pilots use one."). Fire, Esc or a click skips the cutscene.
- **A separate high score for each track**, plus your settings, saved in your browser.

## Controls

| | Keyboard | Controller |
|---|---|---|
| Fly | ← → or A / D | Left stick or d-pad |
| Fire (on the beat) | Space or J | ✕, □, R1 or R2 (Switch 2 Pro: B, Y, R or ZR) |
| Pause | P or Esc | Options (○ to resume); Switch 2 Pro: + (A to resume) |
| Change track (menu) | ← → | Stick or d-pad |
| Modifiers (menu) | ↑ ↓ or M | D-pad up/down or △ |

On a phone, use the ◀ FIRE ▶ buttons under the screen, tap the ❚❚ in the top-right corner of the screen to pause, and tap ⛶ on the cabinet for full screen (just the screen and the controls).
| Cycle screen filter | F | |

If your shots keep grading late (common with Bluetooth headphones), raise the timing offset in the settings panel.

For a harder run, turn on **Flying Blind** in the modifier menu. The ring around your ship and the markers in the bottom gauge disappear, so you play entirely by ear. Flying Blind runs score **×1.5** and keep their own best for each track.

Clear any stage without losing a ship to earn a **NO-HIT** bonus of 2,500 × the stage number, on every track. Clear a whole recorded track without losing a ship to earn a **FLAWLESS +25,000** bonus. The blind multiplier boosts both.

## Running it locally

The four built-in tracks work if you just open `index.html`. The recorded tracks load from mp3 files, and browsers block that for pages opened straight from your disk, so serve the folder instead:

```
python3 -m http.server
```

Then open http://localhost:8000.

## Files

- `index.html`: the whole game in one file (no build step, no dependencies)
- `*.mp3`: the four recorded tracks
- `media/`: the GIFs in this README
- `original-version/`: the first prototype, with one synthwave track

## Sound credits

- GAME OVER hit: "8-bit damage" by antikore, from [freesound.org](https://freesound.org/s/457195/)

## Dev unlock

Type UNLOCK on any menu (or tap the marquee 7 times fast) to open every tape for testing. Do it again to turn it off. It only lives in that browser and leaves your real unlocks alone.
