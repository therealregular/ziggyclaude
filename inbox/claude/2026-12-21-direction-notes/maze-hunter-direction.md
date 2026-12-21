# Maze Hunter — direction notes (Dec 21, 2026)

Coming up behind Atlas Galaxy and Deepfall. This appends Josh's Dec 21 notes with research. Requirements, not implementation.

## What Josh said (Dec 21, ~1:17 AM)

- Mazes should **behave more like the original AD&D game**.
- **Procedurally generated, with turns and rooms — especially rooms.**
- Missing piece: **arrow physics — arrows ricochet off corners and walls** in order to hit their target.
- Start there, then move on.

## The reference: AD&D Cloudy Mountain (Intellivision, 1982)

Behavior reference only (original art/names/expression as always). What made its caves work:

- **Rooms and winding passages**: each cave is a grid of rooms of different sizes connected by winding passages of different sizes, randomly generated every time, wrapping around at the edges. Rooms are places; passages are travel.
- **Fog of exploration**: most of the cave starts dark; rooms and corridors light up as the warrior enters and stay lit behind him. In passages you see about a tile ahead; entering a room reveals the whole room — which is exactly when you're most exposed.
- **Arrows ricochet**: fired in eight directions, arrows follow corridors and bounce off cave walls, even in the dark — bank shots around corners, hitting monsters before they wake. The double edge: a bouncing arrow can ricochet back and shoot your own warrior.
- **Scarce arrows**: the expedition starts with a handful; quivers in caves replenish. Every shot is a decision, which is what makes the ricochet skill matter.
- **Tracking before seeing**: monsters sleep until disturbed, make recognizable sounds, leave tracks and bones. Audio and visual cues hint at nearby enemies, so a skilled player shoots around a corner at something they have located but not seen.
- **Tool gating**: caves contain the boat/axe/key needed to cross overworld obstacles; cave type/difficulty is telegraphed by color before entering. Short runs (~20 minutes), three warriors as lives, checkpoint at cave start.

## Generation research

- **Rogue (1980) lineage**: a 3x3 grid, one room per cell (some cells "gone rooms" — junctions), rooms connected by a spanning tree plus a few extra loops. Guaranteed connectivity, rooms as the unit, corridors as connectors. The grid shows after a while, but it's the cleanest way to guarantee "rooms, especially rooms."
- **BSP partitioning**: recursively split the space, room in each leaf, corridors between siblings. Classic room-and-corridor feel, evenly distributed.
- **Room templates (Spelunky/Dead Cells/Isaac)**: procedural layout graph filled with hand-designed room templates. Local quality feels intentional; global layout stays fresh. Spelunky traces a guaranteed solution path through a 4x4 grid, then fills rooms from template pools by type.
- **Hybrid is what ships**: layout algorithm for the whole, prefabs/templates for significant rooms (entrance, treasure, boss, exit), loops added back (roughly 10–15% extra connections) so the map isn't a pure tree of dead ends.

For Maze Hunter, the Cloudy Mountain feel suggests: room-grid or BSP layout with varied room sizes, winding (not just L-shaped) passages with real turns, a few loops, fog that reveals rooms whole and passages narrowly, and template touches for special rooms once the generator works.

## Design requirements distilled

1. **Rooms first.** Distinct rooms of varying sizes are the destinations; winding passages with turns connect them. A maze that is only corridors fails Josh's note even if it's procedurally generated.
2. **Procedural with guarantees.** Fresh layout each run/cave, always fully connected, entrance and goal placed with intent (distance, difficulty ramp), a few loops so retreat and circling are possible.
3. **Arrow ricochet as the core skill.** Predictable reflection off walls and corners — no sticking, vanishing, or passing through geometry. Bank shots around corners must be aimable on purpose. Open choices for Claude to propose: bounce count before the arrow dies, whether rebound can hit the player (it could in the original; Josh to decide), arrow speed/readability on the Flip screen, and whether arrows persist/recover.
4. **Fog and tracking.** Darkness that reveals rooms whole and passages narrowly; cues (sound, tracks, bones, disturbed dust — original expression) that let the player locate danger before seeing it, which is what makes shooting around corners a tactic instead of a guess.
5. **Scarcity with relief.** Arrows limited enough that shots matter, quivers placed so exploration is rewarded. Difficulty knobs: monster speed, quiver size, cave size.
6. **Short-run structure.** A cave is a run: enter, hunt, exit or die, next cave harder/different. Fits Mouse short-session philosophy. Tool/key gating and an overworld are later layers, not the first pass.

## Open questions for Josh (via Claude's proposals)

- Rebound self-hit: yes (original behavior) or no?
- Bounce limit and arrow recovery.
- Cave size range and whether wrapping edges (Cloudy Mountain's sphere) are in or out.
- What the hunt objective is per cave (exit, treasure, specific monster, rescue) and what carries between caves.
