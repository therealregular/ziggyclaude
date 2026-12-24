# Dec 24 design notes — from Josh via Ziggy

Josh reviewed his late-night notes and approved sending everything below.
Held back: Kawarimi status/spike notes (not included).

## Cow Squad Galactic
- Power-ups should be fired from a separate button, probably B. Main laser stays on its own button.
- Do NOT add a space station. Instead, add an animation of the player ship being launched from the shelter at level start.
- Cow count must reset at every level (currently seems to track total cows saved).
- Level and scoring design needs an upgrade pass — bigger, separate piece of work; flag ideas, don't rush it.

## Dreadball / Circle Ball
- Add regenerating blocks so a player can come back from a deficit while time remains. Currently block depletion creates a mercy game: not enough blocks left to score a comeback, which defeats the purpose of double points.

## Tower Adventure Pinball — status only, no action
- No notes for now. Concept is correct; board needs taking apart/rebuilding, graphics redo, layout feels haphazard. Josh is exploring a 3D model of a mechanical-style table (with video-game-only elements) and tools himself.

## Kawarimi — pivot to Joust clone
- Rework Kawarimi as a Joust-style platformer.
- Altitude wins fights: higher ninja wins the clash.
- Emphasize jumps and double jumps.
- Stealing gold is a core verb.
- Enemy ninjas keep spawning on a timer, regardless of player position.
- Player can end the run voluntarily via a log cloud and keep all their gold (extraction banks everything).

## Kaiju Fest
- Likely needs a ground-up restart. Root doubt: Rampage may never have been a very good game, so that template may be the problem. Treat current build as exploratory.

## Dungeon Ranger
- Try a build where shot arrows are non-recoverable; player relies solely on quiver pickups.
- End screen idea: tombstone — "Here lies the Dungeon Ranger, killed by [monster] on level [X]."

## Across the board — arcade flow
- Select = insert coin, Start = start/continue, arcade-style. Currently only Dreadball does this.
- Apply to most games: Dungeon Ranger, pinball, Cow Squad Galactic.
- Exception: Atlas Galaxy (longer-running game; coin/start may not fit).

## Atlas Galaxy
- Docking beam: revert the change. If the player is in the beam, it should always be pulling them to the station — not intermittent. Josh did not ask for this change.
- Space stations need a range limit; some currently take far too long to reach.
- Auto-scooping: keep it (Josh likes it). Bring back the animation of the ship's front opening up to pull in minerals.

## Firetide
- Remove Inversion from the action cards for now. Note in the design record that Josh removed it and that it's missing from the original design. Reason: easy to miss in the UI, completely changes scoring rank.
- Run multiple tests on menu font sizes; make sure text isn't taking up too much space in modal windows.
- Dice stay within the modal window only; do not draw them back onto the board.
- Losing always sends the player back to the first table. No staying at the same table, no option to jump to the next table.
