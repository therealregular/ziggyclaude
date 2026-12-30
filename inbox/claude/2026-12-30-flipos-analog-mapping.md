# FlipOS — Analog-Stick Mapping Layer
### From Josh, Dec 30, 2026 — via Ziggy. Requirement, not implementation: Claude owns how.

## Requirement (Josh)
Add a mapping layer for any game or system that requires or utilizes an analog stick the Flip doesn't have (N64, Dreamcast, PS1 DualShock-class). Twin sticks are a whole other thing — start with single stick. As a backup, if a Bluetooth controller is connected, just use that and ignore the rest.

## Behavior wanted
1. **D-pad as stick, with tilt tiers.** D-pad alone = full tilt. Shoulder modifier = reduced tilt (walk/aim speeds). At least two tiers, three preferred (full / half / fine). Exact buttons: Claude to propose, Josh to confirm — must not collide with each system's own shoulder-button use where avoidable; per-system profiles acceptable.
2. **Hold-to-slow.** A hold button that slows emulation (target ~50%, maybe 25% option) while held, so the player has time to set up precise stick inputs — Josh's original idea. Toggle variant acceptable if hold conflicts. Audio handling (pitch vs time-stretch) is Claude's call; note the trade-off.
3. **Optional analog-shift mode** for sustained partial tilt (racing/flight): hold button, D-pad positions a virtual stick that stays until recentered. Nice-to-have; tiers + slow-mo are the core.
4. **Bluetooth controller override.** If a Bluetooth controller with sticks is connected, it takes over and the mapping layer is ignored entirely. Disconnecting falls back to the mapping layer without restart.
5. **Per-game memory.** Mapping profile and tier choices remembered per game/system; sensible defaults so it works with zero setup.
6. **Discoverability.** A one-screen help overlay (what the tiers/slow-mo buttons are) reachable in-game; Josh shouldn't have to memorize it.

## Guardrails
- Flip has no sticks; 720×480, muOS/FlipOS custom-app layer on stock base (no firmware fork).
- Latency matters: mapping layer must not add perceptible input lag.
- Twin-stick games explicitly out of scope for now.
- Report back: which systems/cores support slowdown cleanly, any that don't, and the proposed button layout for Josh's approval before locking it in.
