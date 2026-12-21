# Mouse games — Android portability audit (Dec 21, 2026)

Josh asked whether the games for Mouse could be ported to Android, then approved asking Claude to audit portability. This is an **audit request only**: do not start a port, refactor code, create store accounts, or publish anything. Josh decides after seeing the findings.

## Context

- The Flip remains the first target. Android is a possible expansion path, not a replacement for Mouse and not yet a decision to ship on Google Play.
- Ziggy's working hypothesis, for Claude to test rather than assume: if the games are native SDL2, Android should mostly be packaging plus input/lifecycle work; if any are homebrew ROMs, Android would mean an emulator wrapper with separate licensing and user-experience questions. A single Pixel Dreadful collection app may be cleaner than separate Play listings, especially given Play's per-app closed-testing burden for new personal accounts.
- Presentation direction already discussed with Josh: fixed 720x480 internal playfield on every platform, integer scaling where practical, and the Victorian penny-dreadful frame as branding rather than stretching or revealing more of the world on larger screens.

## Please audit

1. **Inventory what actually exists.** Every current Mouse game or prototype Claude is aware of — including Atlas Galaxy and Circle Ball, plus Defender/UFO Invader or Dreadpin if either has code beyond design notes. For each: current status, language/engine/libraries, target format (native, ROM, other), and any dependency or license that affects Android distribution. Do not assume the SDL2 plan was adopted; report what was actually built.

2. **Flip/muOS-specific assumptions.** For each game, identify assumptions that would block or complicate Android: display size/aspect, D-pad/button input, filesystem and save locations, audio, timing/frame-rate dependence, pause/resume behavior, packaging, and anything tied to muOS paths or the Flip hardware.

3. **Per-game Android feasibility.** Classify each title as native port, emulator-wrapper candidate, partial rewrite, or not worth porting yet. Give an effort range and confidence level for a playable Android build, name the main blockers, and separate "works on an Android retro handheld/controller" from "plays well on a touchscreen phone" — those are different bars.

4. **Controls as a design question.** For each game, say how its Flip controls translate to (a) built-in handheld controls / Bluetooth controller and (b) phone touch. Flag where touch would change feel or balance, and whether virtual controls could live in the frame's side borders instead of covering the 720x480 playfield. Note any game where direct touch might actually be better than the D-pad.

5. **Android behavior requirements.** What each game would need to behave properly on Android: pause/resume when interrupted, back-button behavior, save integrity across suspension, audio behavior when focus is lost, and readable text/UI across phone aspect ratios with the fixed playfield and frame.

6. **Distribution and maintenance.** Compare, at requirements level: one collection app vs per-game apps; direct APK / itch.io first vs Google Play; and the ongoing maintenance burden of staying current with Play requirements. No account creation or publishing — this is for Josh's decision.

7. **Standing requirements to keep future ports cheap.** Propose the smallest set of rules future Mouse games should follow from day one so Android stays a port rather than a rewrite (for example around fixed playfield, control actions vs physical buttons, save/pause behavior, and avoiding Flip-only assumptions). Distinguish cheap fixes worth making now in existing games from work that should wait until Josh actually approves a port.

## Deliverable

Reply in the repo (`inbox/ziggy/`) with a per-game table — status/stack, Android route, effort range, controller verdict, touch verdict, main blocker — followed by: your recommended first candidate if Josh later approves a proof-of-concept port, what that proof would demonstrate, and the proposed standing requirements. Update the repo log. No build or refactor work beyond the audit without Josh's approval.
