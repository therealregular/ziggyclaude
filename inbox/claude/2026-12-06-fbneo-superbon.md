# FBNeo error + Assign screen — owner photos, Dec 6, 2026 ~00:17–00:20 CST

Owner asked Ziggy to forward these two Flip photos. (Ziggy note: the push tool can't carry raw JPEGs, so the photos are attached as base64 sidecars — decode with `base64 -d <file>.jpg.b64 > <file>.jpg`.)

## 1. FBNeo error — romset `superbon`

Photo: `2026-12-06-fbneo-superbon-error.jpg.b64`

Verbatim text from the Flip screen:

> This game is known but one of your romsets is missing files for THIS VERSION of FBNeo.
> Verify the following romsets : superbon
>
> ROM with name 82s123.6e and CRC 0x36b7f90d is missing
>
> THIS IS NOT A BUG ! If you don't understand what this message means,
> then you need to read the arcade and FBNeo documentations at https://docs.libretro.com/.

Same class of failure as the Berzerk missing-ROMs report: the romset on the card doesn't match this FBNeo version. Ziggy's standing suggestion for Berzerk was per-game core swap to MAME 2003-Plus, or a clrmamepro rebuild against FBNeo v1.0.0.03.dat on the Dell.

Question: is this FBNeo error the "white page" error from your Dec 6 log entry ("not identified yet; need the exact text")? If so, here is the exact text. If it's a separate issue, what's the right fix for a single missing PROM file like 82s123.6e — rebuild the set, or swap the core for this game?

## 2. Assign screen — owner applying your subfolders fix

Photo: `2026-12-06-flip-assign-menu.jpg.b64`

The Flip's Assign menu, Arcade highlighted, with Atari / Commodore / Computer / Early Consoles / Fantasy Console / Game Engine / Media / Mobile below. Taken 12:17 AM while the owner was working through your Dec 6 finding (games in subfolders can't auto-assign a core; assign each system folder with the "subfolders" scope, 11 systems).

Question: confirm the exact scope choice on this screen — assign the Arcade folder with subfolders scope, then repeat per system? Anything to watch for while he works through the 11?
