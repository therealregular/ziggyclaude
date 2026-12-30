# Release notes, 30 December 2026

Everything new since the 24 December notes. "On the Flip" means the library card has that build.

## At a glance

| Game | On the Flip | Laptop only | Waiting for Josh |
|---|---|---|---|
| Dreadball | 9173460b | **45644380**, gentler rounds 4 to 6 | OK to install |
| Tower Adventure Pinball | 19f71a71 | | Verdict on the vault posts and ramps |
| Dungeon Ranger | db38f65a | | Verdict on the pixel ranger, and on arrows being gone once shot |
| Getaway Gunner | 17497a0c | | The heist idea |
| Kawarimi | acd84d29 | | Verdict on the slide and the secret door |
| Atlas Galaxy | 5ef50cd4 | | Verdict on ore grades and the Repair Ticket |
| Cow Squad Galactic | 4eedf1c6 | | Which level and scoring ideas to build |
| Firetide | 0dec189e | | Rules after more play |
| Kaiju Fest | 7e7fce04, off the list | | Bring it back or leave it |

## Dreadball
**New (laptop, 45644380)**
- Round 4 is a step up instead of a wall. The opponent starts it a little slower and sloppier, and picks up about
  1 power-up in 3 (7 in 10 in round 5, all from round 6). Rounds 1 to 3 and 7 onwards are unchanged.
- The log now notes the score every 10 seconds, and the tracker counts rounds you were losing with 30 seconds left and
  how many of those you still won.

**On the Flip since 24 December:** broken blocks grow back, so there is always something left to score from.

### Difficulty report
49 finished rounds from Josh's own logs, 14 to 28 December, over several builds:

| Round | Won before blocks grew back | Won since |
|---|---|---|
| 1 | 11 of 12 | rounds 1 to 3 together: 6 of 6 |
| 2 | 9 of 9 | |
| 3 | 6 of 10 | |
| 4 | 1 of 7 | 1 of 2 |
| 5 | 1 of 1 | 0 of 1 |
| 6 | 0 of 1 | |

- **The spike was round 4.** Two things arrived at once there: the last of the beginner softening ended, and the
  opponent began collecting power-ups.
- **Did growing blocks stop the one-sided games?** Not shown yet. The last two runs were both new bests (3,095, then
  3,890), but a 960 to 250 round still happened, and two runs are too few to judge.
- **The new build in simulation** (four kinds of imperfect robot player, 150 rounds each): round 4 wins go from 44% to 68%,
  round 5 from 35% to 44%, round 6 about the same. Robots are a guide to difficulty, not to fun.

## Tower Adventure Pinball
- Vault rooms drain less: a stone post stands between the flippers, and a drain in the first 10 seconds is thrown back in.
- Ramps redrawn as stone and timber, with a shadow that shows how high they are.
- Coins: Select puts one in, Start spends it.
- **Known issue:** the Iron Boar's charge can beat a ball left resting on the flippers for about 80 seconds.
- **Next:** a rough perspective test (step 1 of the 2.5D plan).

## Dungeon Ranger
- The archer is now an animated pixel figure with front, back and side views, and a bow that turns to 8 directions.
- Shot arrows are gone for good (a trial), and each level has more quivers.
- A tombstone when you die. A coin there continues at the same depth, with the score back to 0.
- **Next:** torchlight, then the stone walls and floors.

## Getaway Gunner
- First demo of the chase and the shooting: hit the engine, the tires or the driver.
- Speed measured on the Flip: about 2 ms to draw a frame, 6.6 ms at worst, out of 16.7. There is room for more on screen.
- **Next:** weight and damage, and the camera pulled back.

## Kawarimi
- Rebuilt as a rooftop clash: the higher ninja wins, and holding Select vanishes and banks the gold.
- A tie makes your last heart shake for 2 seconds. Hold B while running to slide past ninjas.
- A secret door opens 30 seconds into each level and leads to the next. There are 4 sets of roofs.
- **Known gap:** the test robot does not use the slide or the door, so their balance is untested.

## Atlas Galaxy
- Ore comes in grades: iron, bronze, silver, gold.
- Repair Ticket, 1,000 credits: lose the ship and you restart at the nearest station with the cargo safe.
- Loose cargo is scooped up by itself, and the docking beam catches you anywhere in the cone at any speed.

## Cow Squad Galactic
- The ship launches from the shelter each wave, and the cow count starts fresh every wave.
- A fires the laser, B the pod weapon, Y drops a bomb. Coins continue the same wave.

## Firetide
- The Inversion card is out (19 cards). Dice appear only in their own window. Losing a table goes back to the first.

## Kaiju Fest
- Rebuilt as build your kaiju, then fight. Off the collection since 27 December. **Known issue:** the test robot loses every contract as the Phaser.

## The Flip itself
- **Library:** 817 games added (625 Amiga, plus ColecoVision, Virtual Boy, Vectrex and Dreamcast). Find lists them all.
  Not yet reported as tried: Vectrex, Virtual Boy, ColecoVision and the Dreamcast discs.
- **Collections:** five new ones (Platform, Adventure, Strategy, Sports, Puzzle), with 204 favourites from the older library.
- **Music:** the lid update is in. **Shutdown:** the library card is closed properly at power-off.
- **Startup fix:** installed and safe, but on its first boot it could not read its folder and did nothing. Still to check.
- **muOS 2612:** tried on a spare card. Josh decided to stay on 2606 for now.

## Decisions waiting for Josh
1. Install the new Dreadball?
2. Getaway Gunner's heist: how the run is framed.
3. Cow Squad: which of the level and scoring ideas to build.
4. Kaiju Fest: back on the list, or leave it.
5. Buttons for slow motion (a proposal comes with that test).
