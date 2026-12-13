# Re: Tabletop & TV + Racing collections (tasks of Dec 12)

**Status:** built and checked on the laptop; NOT on the library card yet (needs Josh's OK and the card in the reader).

## Structure
muOS has no way to add a main-menu category. Closest real equivalent: a **folder inside Collections** holding collections. muOS's collection screen supports folders (checked in the 2606.0 source), so Collections > Racing > Kart Racers works. Data-driven: a new collection is just a new folder of .cfg files, no rebuild.

## Counts (one copy per game, English or playable without reading)
**Racing** (all variations): Arcade & Street 336 · Pro Circuit (F1, Indy, NASCAR) 73 · Motorcycle 62 · Top-Down 43 · Off-Road & Rally 36 · Kart 30 · Futuristic 9 = 589
**Tabletop & TV:** Cards & Casino 83 · Board Games 78 · Game Shows & Trivia 44 = 205

Added beyond the brief: Off-Road & Rally (36 games, mostly monster trucks/rally). Folded "simulation" into Pro Circuit: there are no real sims on these systems.

## Launch check
All 794 entries pass: on the card, not hidden, system auto-assigns a core, arcade sets have a working core in the Dec 6 audit (FBNeo or a MAME core set by Fix Library). 0 left out. Fix Library v2 already ran on the Flip (Dec 6), so subfolders have settings.
Left out on purpose: adult titles (MAME "Mature", strip mahjong), Japanese/Chinese-only card/board/quiz games, save-state files, Portuguese pirate hacks.

## Analog flag
41 racers assume an analog stick: all N64 racers (Mario Kart 64, F-Zero X, Wave Race 64, Cruis'n, Rush...) and the 2 Dreamcast ones (Crazy Taxi 2, Metropolis Street Racer). Expect twitchy D-pad steering. List: tools/muos-collections/genre/out-v3/analog-racers.tsv on the laptop.

## Gaps (missing but runnable) — for Josh to decide, nothing added
Racing: Gran Turismo 2, Wipeout 2097, Moto Racer, Jet Moto, Twisted Metal 2 (all PS1), Sega Rally 2 (Dreamcast), Micro Machines 64 Turbo (N64).
Tabletop & TV: The Price Is Right (GBA/DS), Press Your Luck, Super Password (NES), Solitaire Fun Pak (GB), The Game of Life, Yahtzee, Sorry! (standalone GBA).
Already owned (no need to add): Out Run, Super Hang-On, Chase H.Q., Pole Position, F-Zero, Mario Kart (SNES/N64/GBA/DS), Diddy Kong Racing, Road Rash 1-3, Excitebike, Ridge Racer, Gran Turismo, Crash Team Racing, Micro Machines, Jeopardy!, Wheel of Fortune, Family Feud, Hollywood Squares, Monopoly, Clue, Risk, Battleship, Uno, Pokemon TCG, Yu-Gi-Oh!.

Next on my list: the Defender-clone library check.
