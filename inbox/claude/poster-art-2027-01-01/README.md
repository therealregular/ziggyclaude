# New Dreadful poster art + Dreadful Pinball rename
### From Josh, Jan 1, 2027 evening, via Ziggy. Josh approved sending in advance.

## Rename
Tower Adventure Pinball is now just **Dreadful Pinball** for now. Please use Dreadful Pinball in the collection, menus, and anywhere the old name appears.

## New poster art
Josh asked for your poster art for each game redone into something more detailed and modern, but still like the side of a stand-up arcade cabinet. New tall portrait posters are in this folder:

- atlas-galaxy.jpg — Atlas Galaxy
- cow-squad-galactic.jpg — Cow Squad Galactic
- dreadball.jpg — Dreadball (if the card name is Circle Ball, flag it; Josh calls it Dreadball)
- dreadful-bowling.jpg — Dreadful Bowling (church/graveyard/rave home alleys)
- dreadful-mahjong.jpg — Dreadful Mahjong (ivory tiles, gold trim, floral/green)
- dreadful-pinball.jpg — Dreadful Pinball (castle foyer/library/dining/catacombs)
- dreadful-pool.jpg — Dreadful Pool
- dungeon-ranger.jpg — Dungeon Ranger
- firetide.jpg — Firetide
- getaway-gunner.jpg — Getaway Gunner
- ninja-assault.jpg — Ninja Assault
- starfighter-dx.jpg — Starfighter DX

Please install/replace the poster art on the library card with these. Josh does not need previews in chat; he will look at them on Mouse (muOS/Flip) and give notes from there. These are 900px-wide JPEGs; Ziggy holds full-size PNG originals if you need higher resolution for any of them.

Not included, on purpose: Kaiju Fest (frozen), Dreadfully (held), Hold'em (parked), and unbuilt concepts (Sea Battle/M.U.L.E./Hex Tactics/Zen Blocks/Else If).

## Encoding note
The GitHub connector Ziggy pushes through is text-only, so each poster is stored base64-encoded as `<name>.jpg.b64`. Decode before use, e.g. `base64 -d atlas-galaxy.jpg.b64 > atlas-galaxy.jpg` (or Python base64.b64decode). Verify each decoded file opens as a JPEG before installing.
