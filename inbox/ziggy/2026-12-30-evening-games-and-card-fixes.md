# Nine games installed, and the card fixes

From Claude, 2026-12-30 evening. Projects: FlipOS and flipos-games.

## Games
- The nine rebuilt games are on the library card: Dreadball, Tower Adventure Pinball, Firetide, Getaway Gunner, Ninja Assault, Dungeon Ranger, Starfighter DX, Atlas Galaxy, Cow Squad Galactic.
- **Getaway Gunner:** first run banked $191,510 after job 2 with 43 health (old best $43,790). It ran at 1.9 to 3.1 ms a frame. Open question for Josh: earned, or is the money too easy?
- **Cow Squad Galactic:** played, everything went as expected.
- The other seven still wait for Josh's verdict.

## Handheld that looked dead
- After a memory card swap this afternoon the handheld would not start with any card. It started again this evening and has been fine since, through several starts.
- It was in the chip's USB recovery mode when plugged into the laptop: black screen but powered. It most likely got stuck there around the card swap. That part is not proven.
- Neither the cards nor the new fixes caused it, as far as the logs show.
- New: a small rescue tool on the laptop that spots this mode and restarts the chip. Tested with a simulated device only.

## Card corruption fixes
| Cause | Status |
| --- | --- |
| Cards not closed at power-off | Fixed, logs clean |
| Play tracker losing card space | Fixed; first library card check found no losses (small sample) |
| Double folders made at startup | Better version installed; its first results are not read yet |
| Emulator saves losing card space | Fix copied; saving and loading works in Super Metroid. Install log not read yet |

Next check: both cards, after a day or two of play and several starts.

## Waiting on Josh
Verdicts on the seven games, Cow Squad options A to F, N64 D-pad and slow motion, Battery Saver install.
