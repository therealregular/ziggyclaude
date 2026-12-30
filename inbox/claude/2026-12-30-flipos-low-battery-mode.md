# FlipOS — Low Battery Mode
### From Josh, Dec 30, 2026 — via Ziggy. Requirement, not implementation: Claude owns how.

## Requirement (Josh)
Customize muOS/FlipOS so that at a battery threshold (Josh suggested ~50% or ~40%) it **offers** a low battery mode that does things like: lowers screen brightness, lowers volume, turns off connectivity, etc.

## Behavior wanted
1. **Offer, don't impose.** At the threshold, prompt Josh (in-game overlay or on wake/launch if mid-game prompt is disruptive): enable low battery mode? One-button yes/no. Dismissing doesn't nag again until next threshold or next charge cycle.
2. **Tiered thresholds.** Consider two stages: e.g. ~40% offers "Saver" (brightness cap, volume cap, Wi-Fi/Bluetooth off unless actively in use for Spotify/MustardTube/OTA), ~15–20% offers "Critical" (brightness floor, idle display timeout shortened, sleep-then-shutdown sooner, performance governor capped where it doesn't break the running game). Josh picks final numbers; 50/40 was his starting suggestion.
3. **What Saver does** (build on Claude's Dec 23 power recommendations):
   - Brightness lowered/capped (restore previous level on exit/charge)
   - Volume lowered/capped
   - Wi-Fi off unless an active feature needs it (streaming, update) — warn before killing an active connection. **Bluetooth: previously connected/paired devices (controllers, headphones) stay connected** (Josh, Dec 30) — low battery mode does not drop known Bluetooth devices; it may stop scanning/pairing for new ones, but existing pairings and active connections are preserved
   - Idle display timeout shortened (60s baseline already recommended)
   - Web services off, idle governor powersave
   - Optional: per-system performance caps for light systems (8/16-bit don't need full clocks)
4. **Easy exit.** Plugging in charger exits Saver automatically and restores settings. Manual toggle in settings/menu too, so Josh can enable it proactively before a trip.
5. **Honest estimate.** When offering, show roughly what it buys ("~+1.5h at current use") if that can be estimated credibly; don't fabricate precision.
6. **No mid-game disruption.** Prompt must not steal input during gameplay or corrupt saves; deferring to pause/menu/wake is fine. Never force-quit a game for battery reasons above critical.
7. **Remember preference.** If Josh always accepts/declines, offer to make it automatic or stop asking — his choice, stored.

## Guardrails
- FlipOS = custom apps/UI layer on stock muOS base, no firmware fork. If any part needs deeper hooks than the layer allows, Claude reports what's possible vs not, with alternatives.
- Battery % on these devices is approximate; thresholds should have hysteresis so the prompt doesn't flap around 40%.
- Previously connected Bluetooth devices (controllers, headphones) stay connected in low battery mode per Josh — no dropping, no warning needed because nothing is killed. This also covers the Bluetooth controller override in the analog mapping brief.
