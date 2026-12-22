# Cassette Crusader

**A Galaga-style arcade shooter where your cannon only fires on the beat.**

### [▶ Play it in your browser](https://damonsea.github.io/starbeat-squadron/)

The empire's insect armada has invaded Super Earth. Pick a cassette, find the rhythm and tear through the horde. Every shot has to land on the beat of the song. Nail it for a Perfect and your ship fires twin shots. Miss it and your combo is gone.

It runs in one HTML file with no installs, on desktop, phone or controller.

<p align="center">
  <img src="media/title.gif" width="250" alt="Arcade power-on and the cartridge title screen">
  <img src="media/gameplay.gif" width="250" alt="Firing on the beat at a swarm in formation">
  <img src="media/cassette.gif" width="250" alt="Flipping through cassettes on the track select">
</p>

## Highlights

**Rhythm meets arcade.** Bugs swoop in, lock into formation and dive at you, all in time with the music. Skipping a beat costs nothing, but a badly timed shot breaks your combo.

**Ten tapes, ten ways to play.** Every cassette has its own song, tempo, formation order and difficulty. The gentle synthwave of Neon Drive opens the game, and Liquid Velocity's drum and bass climbs to 200 BPM.

**Skull bosses.** Every third stage a skull swoops in laughing. Its tractor beam can drag you up and take your ship prisoner. Shields hold while you're caught, so land four Perfects to break free. Destroy the skull to rescue your ship and fly as a twin fighter. Each skull hits harder than the last, ending with the Ghost Skull and its freezing frost beam.

**Combo lasers.** Chain 32 hits and your next shot is a laser that burns up the screen for a full bar. Keep the streak alive for the bigger Super Laser at 64 and the Hyper Laser at 96.

**Challenging Stages.** After every skull comes a bonus round. Forty bugs loop past in formation, and shooting down every one pays out big.

**Modifiers that pay.** Stack mods like Perfection, One Life, Cloak, Flipped, Double Time and Flying Blind for a bigger score multiplier. Every combination keeps its own high score.

**Unlockable bonus tracks.** Five recorded songs, each locked behind its own challenge. Beat a track with a high multiplier, survive five minutes of Endless, or hit a 100 combo.

**A full arcade presentation.** The cabinet powers on like an old CRT, the title screen is a pixel-art game cartridge, and pausing brings up a real tape deck with stop, play and rewind. There are also 10 screen filters, from CRT to Game Boy to VHS, and 7 cabinet colors.

**Learn by playing.** New Game opens with a story intro and a hands-on tutorial that teaches one mechanic at a time, from your first move to the twin fighter.

<p align="center">
  <img src="media/boss.gif" width="250" alt="Hyperdrive into a skull boss fight and its tractor beam">
  <img src="media/laser.gif" width="250" alt="Chaining a combo into the Super Laser">
  <img src="media/gameover.gif" width="250" alt="GAME OVER slams in and the tally stamps down">
</p>

## The tapes

| Tape | Sound | BPM | How to unlock |
|---|---|---|---|
| Neon Drive | Synthwave | 104 | You start with it |
| Mothership Strut | Funk | 112 | Clear Neon Drive |
| Pixel Overture | Chiptune | 124 | Clear Mothership Strut |
| Liquid Velocity | Drum and bass | 160 | Clear Pixel Overture |
| Solo Flight | Disco rock | 116 | Clear Liquid Velocity |
| Swarm Song | The Empire | 120 | Clear Neon Drive with a ×1.3 multiplier |
| Forever Time | Future Fighters | 78 | Clear Swarm Song without losing a life |
| Primate Pulse | Space Monkeys | 70 | Survive 5 minutes of Endless |
| Escapism | Paranoid | 80 | Clear Forever Time or Primate Pulse with a ×1.5 multiplier |
| Dark Duchess | Road Rash | 118 | Hit a 100 combo on Escapism |

The five Campaign tapes are composed live by the game and speed up between stages, building to a final boss. The five Bonus Tracks are recordings you survive to the end.

## Controls

| | Keyboard | Controller | Phone |
|---|---|---|---|
| Move | ← → or A D | Stick or d-pad | ◀ ▶ |
| Fire | Space or J | ✕ / B | FIRE |
| Pause | P or Esc | Options / + | ❚❚ on screen |
| Mods | M | △ | MODS button |

Works with PS5, Switch 2 Pro and standard controllers, with rumble. On a phone, tap ⛶ for full screen. If shots keep grading late on Bluetooth headphones, raise the timing offset in the side panel.

## Run it locally

Serve the folder so the recorded tracks can load.

```
python3 -m http.server
```

Then open http://localhost:8000.

## Credits

Made by Damon Seas.

Music by The Empire, Future Fighters, Space Monkeys, Paranoid, Road Rash and Pink Void (the intro theme, First Contact). The game over hit is "8-bit damage" by antikore on [freesound.org](https://freesound.org/s/457195/).
