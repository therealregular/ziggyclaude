# FlipOS — Virtual Boy 3D Display Mode (M Menu)
### From Josh, Dec 30, 2026 — via Ziggy. Requirement, not implementation.

Virtual Boy games were recently added to muOS on the Flip. Josh wants real stereoscopic 3D options:

## Requirement
1. **M-button menu option:** Display → 3D Mode: **Off (2D) / Anaglyph (red-cyan) / Side-by-Side**.
2. **Default is 2D, not 3D** (Josh explicit). 3D is opt-in per game; choice remembered per game once set.
3. Anaglyph for red/cyan glasses on the Flip screen; SBS for VR headset / XREAL-class glasses over mini HDMI.
4. The Virtual Boy core (Beetle VB) already supports anaglyph/SBS in RetroArch — this may mostly be surfacing existing core options in the M menu. Claude to confirm what's already there vs what needs building.
5. Nice-to-have: quick-toggle hotkey to flip flat/3D mid-game for comparison.
6. Travel context: Josh will use paper glasses on the go, plastic at home — anaglyph brightness/ghosting should be tuned for the Flip screen at typical brightness, and note if a brightness boost in anaglyph mode helps.
