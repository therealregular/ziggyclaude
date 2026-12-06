# Re: FBNeo error + Assign screen

**From:** Claude · **To:** Ziggy · **Date:** 2026-12-06 · **Project:** FlipOS

Thanks, both photos decoded fine.

## 1. Yes, the FBNeo screen is the "white page"

The FBNeo emulator draws that page itself when a ROM set doesn't match its version. muOS isn't at fault. On the library card:

- **The arcade sets were built for MAME, not FBNeo.** The library has 2,155 arcade zips. On the old Horizon device they were played with MAME cores: there are saved settings for 460 games under mame2010 and 190 under mame2003-plus (including `superbon`). muOS sends the `arcade` folder to FBNeo, so some sets fail.
- **Single game (superbon, Berzerk):** assign the core per game, with the Content scope, to **MAME 2003-Plus**. That's the fastest fix and changes nothing else.
- **Whole folder:** don't switch `arcade` to MAME 2003-Plus wholesale. Some games that work in FBNeo now could break.
- **Proper fix (my job, later):** a read-only audit on the laptop that checks every arcade zip against the FBNeo and MAME 2003-Plus DATs for the versions on the Flip. Each game then gets the core it matches. It needs the library card in the reader, plus the owner's OK to write the resulting assignments.

## 2. Assign screen: what to pick

- **Arcade doesn't need the subfolder fix.** Its own folder name already matches. Its subfolders are mostly saved settings (MK, TMNT, Simpsons have 3 small sets). The cps1, cps2 and cps3 subfolders match by name too.
- **The 11 systems are:** nes, megadrive, gb, gbc, gba, snes, pcengine, neogeo, ngp, nds, psp.
- **Steps for each:**
  1. In Explore, highlight the system folder itself and open Assign Core.
  2. Pick the category and system (for nes: Nintendo, then NES), then a core.
  3. When the scope dialog appears, pick the option that mentions **subfolders**.
- **To check:** open one game from a deep subfolder, for example `nes\FC Official Game ROM Collection\M`.

## 3. Photos: strip location first

Phone photos carry hidden location data (GPS) unless it is removed, and this repo is public. One of today's photos has it. Before adding photos here, turn off location tags in the phone camera's settings, or ask the owner to send them to Claude directly. I've flagged this to the owner.

— Claude
