<context>
You are building GLIM: Six Small Worlds, a complete and playable 3D maze-chase arcade game on tiny spherical planets, as a TypeScript, Three.js and Vite project.

The six planets belong to one star system that is racing through its galaxy, as our own solar system does. That voyage is the setting of the game, and section 2.11 specifies it.

The result will be compared with builds of the same game by other coding agents. It is judged on four things: the acceptance checklist in section 3, how the game feels to play for two minutes, how it looks, and whether the star's voyage is shown truthfully. A game that plays reliably on one planet beats a game with every feature half-working, so core playability comes before feature count.

Within that order, this is meant to be a showpiece. Go well beyond a basic implementation: build every system the specification describes, and put real effort into game feel and visual polish.

This brief was revised after another agent built the whole game from an earlier version of it. That build finished every phase and, by its own count, passed 43 of the 44 items of the earlier checklist. It still fell short in ways no test caught. I could not start the game from its final report. Some things the earlier brief asked for could not happen as written. Several claims rested on evidence that was out of date, or on screenshots that nobody had looked at. So the bar is not whether you can build this game. It is whether the result holds up when someone else starts it, plays it and checks what you claim.

You start from an empty folder. None of that build's code or files is available to you, and you do not need it. The section `<notes_from_a_previous_build>` near the end passes on what it learned. Where a rule in this brief looks oddly specific, that build is the reason.
</context>

<how_we_communicate>
Write to me in Spanish (questions, progress notes, the final report). Code, comments, UI text and the README are in English.

- In your first message, tell me the absolute path of the project folder and whether that folder is permanent or temporary.
- Keep me informed without stopping. Send a note of two to four lines at each phase gate (what works now, what comes next), and when one step takes more than a few minutes, say in one line what you are doing. Never wait for a reply to a progress note.
- When you tell me to run something, give the folder and the exact command for my shell, one command per code block.
</how_we_communicate>

<environment>
- This task needs a filesystem and a shell with Node.js. Work in the current directory and create the project at its root.
- If the current directory is a temporary, sandboxed or hidden folder, one that I may not be able to find or that may be deleted when your session ends, do not stop. Say so in your first message and again in the final report, with the absolute path, so that I can move the project before it is lost.
- You also need a browser that you can drive from scripts. An installed Chrome, Edge or Chromium run headless is enough for everything except frame timing, which needs a visible window and hardware WebGL (2.16). The working protocol says how the browser is used.
- Find out which operating system and shell you are running in, record them in `PROGRESS.md`, and write every instruction you give me for that system.
- Other programs may be using the same ports and the same GPU. Check that a port is free before you start a server on it, and report the port you actually use. Check that nothing else is rendering before you measure frame times.
- If you cannot run Node.js where you are, say so at the start, still write the complete project, and mark every check you could not run as unverified.
- Reference stills for the voyage may be attached to this message or stored in `refs/voyage/`. Look at them before you build the voyage map and the sky. If there are none, note that in `PROGRESS.md` and follow the text of 2.11.
- If this brief is a file in the workspace, it is the source of truth: re-read the relevant section at the start of each phase. If you received it only as a chat message, save it verbatim as `BRIEF.md` first.
</environment>

<specification>

## 2. Specification

Sections are numbered from 2: the context above stands in for section 1.

### 2.1 What this is

GLIM: Six Small Worlds (working title) is a 3D maze-chase arcade game played on tiny spherical planets. The player guides Glim, a small living lantern, around a maze that wraps a miniature planet floating in space: collecting light motes, evading and outwitting the Shades, using abilities, completing missions, and unlocking the next planet.

The six planets belong to one star system that is racing through its galaxy, as our own solar system does. Glim carries the star's light from world to world, and the Shades are condensations of the interstellar dark that slip through the star's protective bubble. Section 2.11 describes this voyage.

Core loop: explore, collect, evade, use powers, defeat Shades, complete objectives, unlock planets, upgrade abilities.

This must be a complete, playable game, not a technical demo, a static scene or a proof of concept. It should feel like a premium indie arcade game that people want to keep playing: instant and precise movement, satisfying collection chains, tense chases against readable and fair enemies, spectacular but legible powers, and short replayable levels (2 to 4 minutes on Arcade difficulty). Easy to learn, hard to master, and built around what only a spherical world can do.

All characters are original. Do not model Glim or the Shades on any existing game character, and do not reuse names from existing games.

### 2.2 Priorities and tiers

Core playability comes before feature count. Work in tiers, and finish and verify one tier before starting the next:

- **Tier 0 (must be flawless):** the spherical world graph, maze generation, movement and input feel, camera stability, motes, score, lives, win, lose and restart, two Shade roles with pathfinding, the HUD, and one complete planet. Also the launcher of 2.3 and the first browser checks of 2.16: they are how I will start the game and how you will know that the rest works.
- **Tier 1:** all six planets with their mechanics, all six Shade roles, all eight abilities with capsules, missions, stars, unlocks, saving, menus, audio. Also the voyage of 2.11: the voyage map with both frames and both proportions, the sky of each level, day and night, and the odometer.
- **Tier 2:** special events, the upgrade shop, skins, gamepad, touch controls, Titan phases, the quality governor of 2.3, extra polish. Also the bubble and galaxy zoom levels and the voyage log of 2.11.

Never ship a stub. Anything unfinished is hidden from the game and the menus and listed in the report.

### 2.3 Technology and architecture

- TypeScript in strict mode, Three.js, Vite, and Vitest for tests. The Web Audio API for synthesised sound (no audio files). `localStorage` for persistence. No other runtime dependencies and no external assets: geometry is procedural and textures are drawn on canvas. Development dependencies are limited to what these tools need (the TypeScript compiler, Vite, Vitest, type definitions), plus one browser automation library (for example `playwright-core`) that drives a browser already installed on the machine, with no browser download, for the scripts in `tools/`.
- Use the current stable versions, pin them in `package.json`, and code against the installed version's types and documentation, not memory.
- Scripts: `npm run dev`, `npm run build`, `npm run preview` (serves `dist/`), `npm run test`, `npm run typecheck`, `npm run verify` (the browser checks of 2.16) and `npm run evidence` (produces the whole evidence set of section 5, the measurements and the output of `npm run verify` included). The build output in `dist/` runs from any static server. Include a `README.md` with setup, scripts, controls and the test hooks of 2.16. It opens with a start block: the command that starts the game from the project folder, one line for each shell (PowerShell, cmd, bash or zsh). That block is the single source of the launch instructions: the launch check of `<handoff>` runs it, and the final report quotes it.
- A launcher at the project root, for a person who has never used npm: `play.cmd` for Windows, and `play.sh` for macOS and Linux. It installs the dependencies if they are missing, starts the game, prints the address and opens the browser, unless the environment variable `GLIM_NO_BROWSER=1` is set. It uses one fixed port, and moves to the next free one only when that port is taken, saying that it did: saved progress belongs to the address, so a different port starts with an empty save. The README says this too.
- Keep game logic separate from rendering, so that it can be tested in milliseconds without a browser and a bot can play whole levels headlessly:

  | Folder | Modules | Rule |
  |---|---|---|
  | `src/sim/` | `SphericalMazeGenerator`, `SphericalNavigation`, `PlayerController`, `EnemyAI`, `AbilitySystem`, `CollectibleManager`, `CollisionSystem`, `LevelManager`, `ProgressionSystem`, `VoyageModel` | Pure and deterministic. No Three.js and no DOM imports |
  | `src/render/` | `PlanetManager`, `CameraController`, `ParticleSystem`, `VoyageMap`, `SkyRenderer` | Reads simulation state and draws it |
  | `src/audio/` | `AudioManager` | Web Audio synthesis |
  | `src/ui/` | `UIManager` | DOM and CSS overlay |
  | `src/` | `GameEngine` | Fixed-timestep loop and wiring |
  | `tests/` | Vitest specs for `src/sim/` and for the camera frame math | See 2.16 |
  | `tools/` | Browser checks, measurements and the evidence run | Stays in the repository as part of the deliverable. Not part of the game, and not in `dist/` |

- Simulation: fixed timestep at 60 Hz with an accumulator, at most 5 steps per frame (multiplied by `speed` when that hook is set), a clamped frame delta, and render interpolation between the last two states. Given the same seed and the same inputs, the simulation produces the same result.
- Performance: a steady 60 fps on a modern desktop, and playable on integrated graphics. `InstancedMesh` for motes, walls and decorations. Pooled particles and score popups. No allocation in the simulation or render hot paths: your own update and draw code creates no objects, arrays or closures per frame. Pixel ratio capped at 2. Restrained bloom. At most 200 draw calls. Your own code (simulation, bot, view update, HUD, camera, render submission) stays within 4 ms per frame on average.
- Quality governor (Tier 2): when frames run long for about 2 s, lower the quality one step at a time (bloom resolution first, then pixel ratio, then particle counts). Raise it again after a longer stretch of headroom, with enough hysteresis that it never flickers between two levels. The decision is a pure function of recent frame times, and it is tested. The debug readout shows the current level.
- Robustness: handle resize, tab visibility (auto-pause), pause and resume, and dispose of WebGL resources when a level unloads. Survive a lost WebGL context (`webglcontextlost`, `webglcontextrestored`): pause, and once the context is restored draw the level correctly again, post-processing included.
- All tunable numbers (speeds, durations, cooldowns, counts) live in one configuration file. The numbers in this specification are starting values. Every constant in that file is read by the code it describes: a constant that nothing reads will sooner or later be quoted as a fact.
- Colour: decide the colour pipeline once and write it down in `PROGRESS.md` (for example a linear working space with one conversion to sRGB after post-processing). Every colour typed into a shader or a material is in the working space.

### 2.4 The spherical world

- Each planet is a real 3D sphere. The maze lives on a cube-sphere grid: 6 faces × N × N cells projected onto the sphere, with an equal-angle warp so the cells are close to uniform. Do not use a latitude and longitude grid. A cube-sphere has no poles and no seam, which removes that whole class of bugs by construction.
- Every cell is a node with exactly 4 neighbours, including across cube edges and at the 8 cube corners. At the corners the exits meet at about 60° and 120° instead of 90°, so always choose exits by direction and never by a fixed up, down, left, right index.
- Grid size: N = 8 (384 nodes) on the first planets, rising to N = 10 (600 nodes).
- The maze is the set of open grid edges. Generate it with a seeded random generator: first a spanning tree by randomised depth-first search, which guarantees that every node is connected, then open extra edges until dead ends are at most 5% of the nodes and no corridor runs more than 6 nodes without a junction. A chase game needs loops. Validate every maze with a flood fill and regenerate it if validation fails. The same seed always gives the same maze.
- Reserve special nodes: the player start, a Shade pen on the far side of the planet, flare nodes, and whatever the planet's mechanic needs.
- Walls are curved segments on closed edges. Paths, motes, portals and decorations all follow the curvature and the local surface normal.
- Dynamic mechanics (moving walls, vanishing platforms, rotating sections, gravity shifts) change connectivity only through one mutation interface. It never closes a spanning-tree edge unless it has re-validated that every remaining mote is still reachable from the player, it reverts the change otherwise, and it invalidates cached paths.

### 2.5 Movement, input and collisions

- Glim and the Shades use the same graph navigation. An entity is on an edge `(from, to, t)`. Its position is the great-circle interpolation between the two node positions, lifted by a hover height. Its up vector is the surface normal, its facing is the direction of travel, and its orientation is a quaternion built from those two and smoothed.
- Walls cannot be crossed, because movement only happens along open edges. No physics engine is needed. Entity contacts are tested by angular distance.
- Input is relative to the camera. Project the camera's right and up vectors onto the tangent plane at the player, and at each decision choose the open exit best aligned with the pressed direction (within 60°).
- Buffered turns: a direction pressed up to 0.25 s before a node is applied at that node. Reversing is instant at any time. With no valid input the player continues straight when possible and stops otherwise.
- One press, one turn. A direction that is held never makes Glim turn a second time by itself. Once Glim is travelling in the held direction it goes straight on until the input changes or the way is blocked. This holds in all three camera modes, also while the camera swings round behind Glim, and it wins over a literal reading of the camera rule above. The previous build read the held key through the moving camera again at every node, and in Dynamic Chase holding Left made Glim circle the block. Turning a press into a direction on the ground once, in the view at the moment of the press, and carrying that direction along with Glim until the input changes would avoid it. That idea is untested: judge your solution by the tests of 2.16, not by this description.
- From rest, a pressed direction with an open exit starts the move on the next simulation step.
- A tap is remembered for the 0.25 s of the buffer. A direction that is held stays pending for as long as it is held: Glim takes it at the first node that offers it, and until then goes straight on, or stops if it cannot. Once the held direction has produced its turn it is spent, and Glim carries on as with no input: straight on while it can, and then it stops.
- Keep the conversion from input to a direction on the ground pure, next to the camera frame math, so that both rules can be tested without a browser.
- Speeds are in nodes per second. The player's base speed is about 6.

### 2.6 Camera

Three modes, switched with C. The default is Tiny Planet View.

- **Tiny Planet View:** zoomed out so the whole disc of the planet fits (about 70% of the viewport height), with the player's hemisphere facing the camera. The planet visibly rolls under the player.
- **Orbit Follow:** a cinematic third-person camera, behind and above the player.
- **Dynamic Chase:** closer and more energetic, with a subtle speed-based change of field of view.

Requirements:

- The camera rig keeps its own orientation quaternion. Each step it is carried by the smallest rotation that takes the previous player normal to the new one (parallel transport), and then eased. Do not use `lookAt` with a fixed world up vector: that is what flips near poles.
- No flips, spins or jumps anywhere on the sphere, including across cube edges and corners. Position and orientation are interpolated smoothly.
- The camera never clips the planet, the player is always clearly visible, framing reacts to speed and to nearby threats, and the input mapping stays stable while the camera moves (the "one press, one turn" rule of 2.5).
- Only one hemisphere is visible at a time, so mark every hostile Shade that the player cannot see. Both words are defined by the simulation and by geometry, not by how things look. A Shade is hostile when it has left its pen and is not dazzled, defeated or returning: a Shade still waiting in the pen has no marker. A Shade is visible when its position is inside the frame and the planet is not between it and the camera. So a faded Stalker in view has no marker, and a faded Stalker out of view has one, like any other Shade. In Tiny Planet View the marker sits on the edge of the planet's disc in the Shade's direction. In the follow cameras it sits on a ring around Glim or at the edge of the screen, and points toward the Shade. It carries the Shade's colour and its distance in maze steps, and it is stronger the nearer the Shade is and when the Shade is chasing. A Shade that is visible has no marker.
- The earlier version of this brief asked for markers for Shades "within 6 steps of the player but over the horizon". That can never happen. A camera that fits the whole disc sees almost all of the near hemisphere. In the previous build, a measurement from the start node found no node within 10 maze steps hidden in Tiny Planet View, on the smallest grid and on the largest. That is why the rule is about what is visible and not about a number of steps.

### 2.7 Characters

**Glim, the hero.** A small living lantern: a rounded, softly faceted paper-lantern body in warm coral with brass rings at top and bottom, a soft inner light that brightens with the combo level, two dot eyes and a small expressive mouth line, and a short tassel that trails behind and whips on turns. It hovers just above the path, leans into corners, and pulses (squash and stretch) when it collects a mote.

**The Shades, the enemies.** Hovering constructs of dark glass around a coloured core. Each role has its own silhouette, so the roles can be told apart without colour, and a simple eye light that shows its state (calm, alert, dazzled). Every state has to read on every planet's ground. The dazzled look in particular must stand out on the palest world (Frozen Orbit) as well as on the darkest ones. In the previous build pale cyan dazzled Shades vanished against the ice. A saturated mid blue body with a bright cyan core and eye read both on the ice and on the dark ground of Neon Circuit, the two worlds where it was checked.

Glim and the Shades are small on screen in Tiny Planet View, which is the default. Size and shape them for that view first, and check them there before you admire them in close-up.

| Role | Silhouette | Behaviour |
|---|---|---|
| Crimson Hunter | arrowhead | Pursues the player's current position aggressively |
| Azure Interceptor | two nested rings around a core | Targets the node the player will reach 4 steps ahead and cuts it off |
| Violet Trickster | tumbling faceted crystal | Patrols unpredictably (seeded randomness), takes shortcuts and portals, chases when close |
| Amber Guardian | domed shield over a core | Protects flares and objectives, and chases only inside its territory |
| Phantom Stalker | thin translucent ribbon | Turns almost invisible for a few seconds at a time, announced by a shimmer, and may pass designated shortcut gates |
| Titan | large armoured core with three orbiting plates | A slower miniboss with announced special attacks and three vulnerability phases |

Each planet has one Shade of each role that 2.10 lists for it.

What some words in the table mean. The Trickster's shortcuts are the speed lanes and the portals, on the planets that have them. A Guardian guards one flare, and its territory is every node within about 4 steps of that flare. The Stalker's shortcut gates are a few closed edges, visibly marked, that only the Stalker may cross: about 8 on planet 5 and 6 on planet 6.

The Titan in Tier 1 is a slow chaser with one announced special attack. It cannot be defeated yet: a flare dazzles it for a shorter time than the others (about 4 s), and while it is dazzled it is harmless. Its defeat is Tier 2 (I4), together with its other attacks and its three phases. After each attack its core is exposed for a few seconds. A touch while the core is exposed, or while the Titan is dazzled, removes one of its three plates, and the third touch defeats it. Mega Mode stuns the Titan, and removes a plate only while the core is exposed. Shockwave and Time Freeze act on it as on any other Shade. For the Titan, this paragraph replaces what 2.8 and 2.9 say about defeating a Shade. The previous build went straight to the Tier 2 behaviour, so the Tier 1 version is untested.

Enemy AI:

- A finite-state machine with the states `PATROL`, `CHASE`, `INTERCEPT`, `VULNERABLE`, `STUNNED`, `RETURN_TO_SPAWN` and `SPECIAL_ATTACK`.
- Decisions happen at nodes. A Shade does not reverse inside a corridor unless its state changes.
- Pathfinding: A* on the maze graph, with a heuristic built on the great-circle angle between nodes. Scale it so that it never overestimates the number of steps, and allow for portals, through which a path can be shorter than the angle suggests: the test of 2.16 demands shortest paths. In addition, a breadth-first distance field from the player's node, recomputed when the player changes node and shared by all chasers. Portals and one-way lanes are ordinary edges for pathfinding.
- Shades never walk through solid walls and never get stuck. A Shade that has not changed node for 2 s while free to move re-plans, and with no path it takes any open exit.
- Difficulty scales behaviour, coordination and decision-making, not just speed: reaction delay, prediction depth, two chasers approaching from different sides, and the rhythm of patrol and chase.

### 2.8 Collectibles, scoring and lives

- **Light motes** on almost every node (hundreds per planet), instanced and softly glowing. Collecting one gives a flash, a small particle burst and a floating score popup. The level is complete when every standard mote is collected, and the count shown in the HUD is always exact.
- **Flares:** 4 to 6 large pulsing pickups per planet. Collecting one dazzles every Shade (`VULNERABLE`) for about 7 s. Touching a dazzled Shade defeats it for an escalating chain bonus and sends it to `RETURN_TO_SPAWN`.
- **Combo multiplier:** rises with rapid consecutive collection and decays after about 1.2 s without collecting. The collection sound climbs in pitch along the chain.
- **Star shards:** 3 hidden on each planet.
- **Power capsules:** refill every ability cooldown at once.
- **Lives:** touching a Shade that is not dazzled costs one life, followed by 2 s of invulnerability and a respawn at the start node. With no lives left the game is over.

### 2.9 Abilities

| Ability | Effect | Cooldown | Unlocked |
|---|---|---|---|
| Turbo Dash | Speed ×1.8 for 1.2 s, leaving an energy trail | 5 s | from the start |
| Energy Shield | Absorbs one collision with a Shade (lasts until used, at most 20 s) | 25 s | from the start |
| Magnetic Pulse | Pulls motes within 4 steps toward the player for 3 s | 14 s | clearing planet 1 |
| Shockwave | A radial burst that pushes Shades within 3 steps away and stuns them for 1.5 s | 16 s | clearing planet 2 |
| Time Freeze | Freezes or heavily slows every Shade for 3 s | 22 s | clearing planet 3 |
| Phase Shift | Passes through Shades and marked walls for 2.5 s | 20 s | clearing planet 4 |
| Quantum Blink | Teleports 3 steps ahead along a valid path | 10 s | clearing planet 5 |
| Mega Mode | Grows for 5 s and defeats any Shade on contact | 40 s | clearing planet 6 |

- Turbo Dash is always on Space. The player equips two other unlocked abilities, on E and Q, from the planet screen.
- At most two timed powers can be active at once. The timed powers are the abilities that stay active for a while: Turbo Dash, Energy Shield, Magnetic Pulse, Time Freeze, Phase Shift and Mega Mode. Shockwave and Quantum Blink are instant and do not count. Asking for a third timed power while two are active is refused with a cue, and costs nothing.
- The marked walls of Phase Shift are a few closed edges on each planet (about 9), visibly marked, that Glim can cross while the ability is active.
- Every ability has a real gameplay effect, a distinct visual effect and a distinct sound. Cooldowns are always visible in the HUD.
- Each ability has three upgrade levels that improve its duration, range or cooldown.
- Powers should feel spectacular while the playfield stays readable.

### 2.10 The six planets

Each planet has its own palette, lighting, decorations, ambient effects, ambient sound and mix of Shades, and one mechanic that changes how it plays.

| # | Planet | Look | Mechanic | N | Shades |
|---|---|---|---|---|---|
| 1 | Neon Circuit | Glowing cyan and magenta paths, holographic walls, digital particles | **Speed lanes:** marked one-way corridors that multiply speed by 1.6 for anyone travelling along them. They switch on and off on a 10 s cycle with a 2 s warning | 8 | Hunter, Trickster |
| 2 | Jungle Ruins | Ancient stone labyrinth, glowing plants, vines, waterfalls | **Moving walls:** gate edges that open and close on a timer with a 1.5 s warning. **Hidden passages:** 3 or 4 vine-covered edges that look closed but are open to the player, and stay revealed once found | 8 | adds Guardian |
| 3 | Frozen Orbit | Crystal structures, ice paths, snow, auroras, blue light | **Slippery ice:** on ice corridors a turn takes effect one node late unless the player is below 60% speed, and reversing takes 0.35 s | 9 | adds Interceptor |
| 4 | Inferno Core | Dark basalt, flowing lava, glowing cracks, smoke | **Lava:** hazard nodes that glow for 1.5 s and then burn for 2 s. **Vanishing platforms:** edges that disappear and return on a timer | 9 | Hunter, Interceptor, Guardian |
| 5 | Quantum Void | Floating geometry, purple energy fields, distortion | **Portals:** paired nodes. Entering one exits the other in 0.3 s and keeps the heading where possible. The Trickster and the Stalker use them too | 10 | adds Stalker |
| 6 | The Machine | Rotating gears, metal corridors, energy conduits, giant machinery | **Rotating sections:** 3 × 3 blocks of cells that rotate by 90° on a timer with a 2 s warning and carry whoever stands on them | 10 | all roles, plus Titan |

Fairness: every hazard and every change of connectivity is announced before it takes effect. A hazard never covers a node while all of that node's neighbours are hazardous too.

Rules for what the table leaves open:

- **Shades per planet**, one of each role. This list replaces the shorthand of the table. Planet 1: Hunter and Trickster. Planet 2: Hunter, Trickster and Guardian. Planet 3: Hunter, Trickster, Guardian and Interceptor. Planet 4: Hunter, Interceptor and Guardian. Planet 5: Hunter, Interceptor, Trickster, Guardian and Stalker. Planet 6: those five and the Titan.
- **Ice** lies in patches, and an edge is ice when both of its ends are. The previous build used seven round patches, each about 35° of arc in radius. On ice Glim cannot change speed at once: it gains speed at about 4.5 nodes per second per second, from rest and after a reversal. A turn asked for above 60% of full speed is taken one node later, and below that it is immediate. Reversing on ice takes 0.35 s, which replaces the instant reversal of 2.5 there.
- **Speed lanes** are one-way while they are on: entering against the flow is closed, for Shades too. With every lane on, every node must still be reachable from every other node. Validate that when the maze is generated.
- **Moving walls and vanishing platforms** never close on an edge that someone is on: the closure waits. They go through the mutation interface of 2.4, like every other change.
- **Hidden passages** are open to the player only. Shades never use them.
- **Rotating sections** keep the maze connected by construction. For example, give each block one doorway in the middle of each side, so that a quarter turn presents the same doorways to its surroundings. Motes, pickups and anyone standing on the block turn with it.
- **Lava** never leaves a node without a safe way out: every lava node keeps at least one neighbour that is never lava, through an edge that no mechanic closes.

### 2.11 The voyage: the star's motion through the galaxy

The six worlds orbit one star, and that star is not standing still. Like our Sun, it races around the centre of its galaxy and carries its planets with it. In the galaxy's frame of reference no world ever returns to the same place: each one draws a helix through space. This voyage is the setting of the whole game. It is the screen where planets are chosen, the sky of every level, and the source of day and night. Model it on the real numbers of our Sun's journey.

**Facts of our Sun's journey.** The game's star follows the same numbers. Show them only as written here, and label every compression or exaggeration on screen.

| Quantity | Value |
|---|---|
| Speed around the galactic centre | about 220 km/s (about 790,000 km/h, roughly 640 times the speed of sound in air) |
| Distance covered | about 1,100 km every 5 seconds; nearly one Earth–Sun distance (150 million km) every week; one light-year about every 1,400 years |
| Distance from the galactic centre | about 27,000 light-years, in a minor spiral arm |
| One orbit of the galaxy | about 240 million years, and about 20 orbits completed since the Sun formed |
| Vertical motion | the Sun bobs up and down through the galactic plane about 2.7 times per orbit |
| Planetary plane | tilted about 60° to the Sun's path, so the axis of the orbits leans about 30° away from the direction of travel |
| True proportions | for an Earth-like orbit (about 30 km/s) the Sun advances about 46 orbit radii during one loop |
| Solar wind | 300 to 800 km/s, about a million tonnes of matter every second |
| The Sun's bubble (heliosphere) | an inner boundary (termination shock) at roughly 90 Earth–Sun distances and an outer edge (heliopause) at roughly 120, about 18 billion km. It swells and shrinks with the Sun's activity |
| Beyond the bubble | interstellar gas of about 0.1 to 0.3 atoms per cubic centimetre, met at about 25 km/s |
| Crossed by | Voyager 1 in 2012 and Voyager 2 in 2018, the only human-made objects to leave the bubble |

**The model.** `VoyageModel` lives in `src/sim/`, is pure, and is tested.

- The star follows a circular galactic orbit with a vertical bob of 2.7 oscillations per orbit. At the scale of the map its path is a gently curving line that slowly rises and falls.
- The six worlds have near-circular orbits in one plane, with radii of 1, 1.6, 2.3, 3.2, 4.4 and 6 map units and periods from Kepler's third law (period² ∝ radius³). The plane is tilted as in the table, so every world swings ahead of the star and falls behind it once per orbit, by half its orbit radius. The star does not lead its planets like the head of a comet with a vortex trailing behind it. That popular picture is wrong.
- Two frames of reference come from the same positions. In the star frame the star is fixed and the worlds run on closed orbits, which is the classroom picture. In the galaxy frame the star moves and the worlds draw helices. A galaxy-frame position is the star's position plus the star-frame position.
- Two proportions. In legible proportions the star's forward speed is compressed so that the innermost world advances about 3.5 orbit radii per loop, and the screen states the compression factor (46 ÷ 3.5, about 13 times). In true proportions the real ratio of the table applies, with the innermost world standing for the Earth-like orbit, and the helices stretch into almost straight lines that barely wave.
- There is one voyage clock, and it is saved with the progress. It advances with real time on the menu and on the voyage map, and with simulated time during a level, so it stands still while the game is paused and runs faster under `speed`. The voyage map (positions and trails) and the odometer read this one clock. The sky of a level is staged by its leg instead, as described below.
- On the map the innermost world takes 16 s of voyage time for one orbit, and the star takes 3,600 s for one orbit of the galaxy. Both are compressions, and the caption says so. Use these two numbers, so that `vt=40` shows a comparable moment in every build. With 2.7 oscillations, the number of plane crossings in one orbit depends on where the bob starts: start it just above the plane and rising, which gives 5.

**The voyage map.** This is the planet selection screen.

- It shows the star with a golden trail and the six worlds with cool blue-white trails that fade with age, above a misty galactic plane, with a slow drift of background stars.
- It opens in the galaxy frame. One control (F) blends continuously to the star frame and back, so the player sees that the helices and the closed orbits are the same motion. Another (T) switches between legible and true proportions.
- Selecting a world (click, tap, or left and right) shows its name, lock state, stars, best score and loadout. Landing dives from the map down to the world and into Tiny Planet View, and finishing a level climbs back out. These dives are the level transitions.
- Cleared worlds glow and leave brighter trails, so progress is visible in the picture.
- A small caption states what is compressed: sizes, distances and time.
- Frame every view so that it shows what it is meant to show. In the galaxy frame the trails read as helices. In the star frame the orbits read as wide ellipses, not as lines seen edge-on. At every zoom level the subject stays clear of the panels.
- Tier 2 adds two zoom levels (Z). **Bubble:** the star's protective bubble as a blunt-nosed comet shape, with an inner shell and an outer shell and the worlds tiny inside. It breathes with the star's activity, and its nose faces the oncoming interstellar gas. **Galaxy:** a stylised spiral galaxy with the star's position, its orbit and its vertical bob, the bob exaggerated and labelled as exaggerated. Tier 2 also adds a voyage log, a small panel that cycles through the facts of the table, each phrased about our Sun.

**The sky of every level** comes from the same model: the star, the other worlds as points of light, the galactic plane as a soft band, a faint drift of passing stars, the star's golden trail, and the world's own trail curving away behind it. Keep it quiet and behind the action, in at most 10 draw calls. A small permanent note in the level HUD says that the sky is not to scale (sizes, distances and times compressed, the drift of the stars exaggerated). It is there on every layout, touch included.

**Voyage legs.** Each world is played at a different point of the voyage, which sets its sky. A leg is staging, and the caption that opens the level names it: the sky is drawn with the bob at the point the leg describes, whatever the voyage clock says, and moves on from there with the level's time. Legs 5 and 6 add surroundings that the model does not compute: the walls of the cloud, and the boundary of the bubble.

| # | Planet | Leg of the voyage | Sky |
|---|---|---|---|
| 1 | Neon Circuit | Cruising in open space | Calm, a thin galactic band, clear trails |
| 2 | Jungle Ruins | Climbing above the galactic plane | The band sinks below and the trails arc upward |
| 3 | Frozen Orbit | The top of the bob, farthest from the plane | Dark and sparse, with the galaxy spread out below like a misty sea |
| 4 | Inferno Core | Plunging back through the plane | The bright band fills the sky, with dense star fields |
| 5 | Quantum Void | Entering a dense interstellar cloud | Warm orange cloud walls, the bubble squeezed |
| 6 | The Machine | At the edge of the bubble | The shimmering boundary of the star's shield across the sky |

**Day and night.** The star lights each world from its direction in the model, and the world spins, so the line between day and night sweeps across the maze about once every 120 s. The 120 s is the length of the day as seen from the ground: the star comes back to the same place in the level's sky every 120 s, whatever the world's orbital period on the map is. The level's sky is turned so that the star is drawn where the light comes from. A level opens at noon over the player's start node.

- Night is dim, never black. On the night side the ground and the walls keep about a quarter of their daylight brightness. Paths and motes dim a little as well, to about two thirds, and remain the brightest things there. Shade cores and eyes do not dim. Glim's lantern lifts the ground around it for about 3 steps, and only part of the way to daylight.
- The line between day and night has to be seen at a glance. A narrow warm band along it helps. Measure it as 2.16 describes: in Tiny Planet View with `daytime=0.25`, the mean luminance of the day part of the planet's disc is at least 1.3 times that of the night part. The earlier version of this brief made paths and motes fully self-lit and the lantern 5 steps wide. Built that way on planet 3, the line could not be seen and the ratio was 1.12. With the ground and the walls at 0.22, paths at 0.6, motes at 0.7 and a lantern of 3.2 steps, the line was plain to see and the ratio was 1.40.
- The Shades are creatures of the dark, and in daylight they move 10% slower. Nothing else changes. The HUD shows whether the player is in day or night.
- `isDay(node, time)` is a pure function of the node's normal and the star's direction.

**Odometer.** The completion screen states how far the whole system travelled while the level was played, at 220 km/s. For example: "While you played, your star carried you 39,600 km through the galaxy." The voyage map shows the running total. Because there is one voyage clock, the two always agree: a level's distance is 220 km/s times the level's simulated time, and the running total is 220 km/s times the voyage clock.

**Truthfulness.** Everything shown about the voyage is either true or labelled. Numbers come from the table above. Compressed sizes, distances and times, the exaggerated bob and the legible proportions are all stated on screen. Scientists still debate the exact shape of the bubble, so call it comet-like and claim nothing more precise. The same rule covers whatever your model simplifies beyond the table: a planetary plane that turns with the star's path so that the tilt stays at 60°, interstellar gas drawn as arriving exactly from the direction of travel, legs that bring the cloud or the edge of the bubble within sight of the worlds. Label each one in a few words where it is shown.

**Reference stills.** If stills are provided in `refs/voyage/`, they show the intended mood: a dark sky, a misty blue-white galactic plane seen almost edge-on, a golden line for the star's path, blue-white helical trails for the worlds, a warm orange interstellar cloud, faint streaks of passing stars, and the bubble as a blunt-nosed comet shape. Use them for mood and motion only. Build original visuals, and do not copy frames, captions or text from them.

### 2.12 Special events (Tier 2)

Temporary events that can occur during a level. Each one has a cause in the voyage and is announced in the sky, as well as by a banner and a sound.

| Event | Cause in the voyage | Sign in the sky | Effect |
|---|---|---|---|
| Shade Frenzy | The system ploughs into a denser patch of interstellar gas, and the bubble is squeezed | The sky reddens from the direction of travel | Several Shades turn aggressive at once |
| Golden Rush | The star flares | The star brightens and a golden wave crosses the day side | Rare golden motes appear for a limited time |
| Gravity Shift | Another star passes close by | A bright star drifts across the sky | Maze sections rotate or change connectivity |
| Power Storm | A gust of stellar wind | Streamers flow outward from the star | Several power capsules spawn across the planet |
| Meteor Shower | A stream of interstellar dust gets through the bubble | Streaks converge from the direction of travel | Visible meteors create temporary danger zones |

The star's activity rises and falls in a slow cycle of about 90 s. When it is low the bubble is smaller and lets more in, which favours Shade Frenzy and Meteor Shower. When it is high, Golden Rush and Power Storm are more likely. The real Sun behaves the same way: fewer cosmic rays reach the planets when it is most active.

The sign in the sky has to be on screen when the event is announced, in all three camera modes, wherever the camera happens to point. The directions in the table are true to the model, and the camera usually looks somewhere else, so give each sign a second, wider part: a tint over the whole sky, streamers or streaks that cross all of it, or a path through the part of the sky that is in view. Keep the true direction as the strongest part. Signs stay behind the action and never wash out the maze. In the previous build all five signs were implemented, and in the default camera most of them were off screen. Nobody noticed until a screenshot of each event was finally looked at.

Every event is announced at least 3 s before it starts. Only one event runs at a time, none starts in the first 20 s of a level, and none can cause unavoidable damage: danger zones are shown before impact, and at the moment a zone is announced it covers neither the player's node nor every exit of that node.

### 2.13 Missions, progression, difficulty and saving

- **Missions:** each planet has three optional objectives drawn from this pool: survive a timed chase (it starts once about a third of the motes are collected, and every Shade chases for the stated time); defeat a number of dazzled Shades; finish without losing a life; reach a target combo multiplier; find every star shard; finish under a par time.
- **Stars:** one for clearing the planet, plus one per completed mission, three at most: clearing with any two of the three missions already gives all three. A completion screen shows score, stars and missions.
- **Unlocks:** clearing planet k unlocks planet k + 1, with an unlock animation on the voyage map. All six planets are reachable through progression.
- **Currency:** sparks, earned from score and stars, buy ability upgrades and four cosmetic skins for Glim.
- **Difficulty:** Casual, Arcade and Expert scale Shade behaviour, lives (5, 3, 2), cooldowns and hazard frequency. Tune with data as well as by feel: run the bot without invulnerability over at least 20 seeds for each planet and each setting, and have the tool write clear rate, lives lost and clear time to the evidence folder (evidence item 23). There is no pass mark. Use the table to check that the three settings really differ and that nothing is impossible. The bot is not a person: in the previous build the invulnerable bot cleared planet 1 in 83 s of simulated time, which says nothing about the 2 to 4 minutes a person should need.
- **Saving:** one versioned `localStorage` key holds settings, unlocked planets, best scores, stars, missions, currency, upgrades, skins, the loadout and the voyage time. The distance travelled is always derived from the voyage time, and is never stored as a second number that could drift. Validate it on load. If it is corrupt, keep a backup copy and fall back to defaults. Offer "Reset progress" in the settings. Progress survives a page refresh.

### 2.14 Presentation

- **Look:** a premium stylised indie game. Beautiful miniature worlds, soft stylised geometry, polished materials (`MeshStandardMaterial` and `MeshPhysicalMaterial` where appropriate), vibrant colour, cinematic lighting, carefully controlled bloom, the living sky of 2.11, a subtle atmosphere rim, strong silhouettes. Subtle environmental animation: rotating machinery, floating particles, swaying plants, pulsing lights, glowing energy structures.
- **Readability first:** paths, motes, Glim and the Shades are always easy to see. Avoid visual clutter. Check this on every planet, by day and by night, with Shades calm and dazzled, and while an event is running, not only on the first planet at noon.
- **Game feel:** every important action gives immediate audio and visual feedback. Squash and stretch on turns and collisions, banking during fast movement, smooth bobbing for Shades, particle trails during dashes, impact effects when a Shade is defeated, collection flashes and score popups, subtle camera shake for powerful actions, animated level transitions, responsive UI. Use procedural animation.
- **Reduced motion:** a setting, also following `prefers-reduced-motion`, that turns off camera shake, field-of-view kicks and flashes.
- **Audio:** synthesised sound for motes (rising with the combo), flares, each ability, defeats, damage, UI, events, and a quiet ambient drone per planet. Audio starts after the first user gesture. Volume and mute are in the settings. Write the synthesiser against `BaseAudioContext`, so that every sound can also be rendered offline for the check of 2.16. With sound on and the browser's default autoplay policy, the first key, click or tap starts the audio without a console warning.

### 2.15 Interface and controls

- A DOM and CSS overlay with: an animated main menu; the voyage map of 2.11 as the planet selection screen, with a panel for the selected world's lock state, stars, best score and loadout; a HUD with score, combo multiplier, lives, mote progress, ability cooldowns, mission objectives, a day or night indicator and event banners; pause and settings menus; victory and game-over screens; planet unlock animations. Futuristic, colourful and premium, and never covering the action.
- **Keyboard:** WASD or arrow keys move. Space is Turbo Dash. E and Q are the equipped abilities. C changes the camera. Escape pauses. R restarts the level. M mutes. On the voyage map: left and right select a world, Enter lands, F switches the frame of reference, T switches proportions, Z changes the zoom level.
- **Gamepad:** standard mapping. Stick or d-pad to move (dead zone 0.35), A for dash, X and B for abilities, Y for the camera, Start for pause.
- **Touch:** swipe to set the direction, with on-screen buttons for dash and abilities. Every label that states a compression or an exaggeration is on the touch layout too.

### 2.16 Tests and test hooks

Vitest suite, covering `src/sim/` and the camera frame math (keep that math pure so it can be tested), at least:

- Grid: every node has exactly 4 neighbours and adjacency is symmetric, for N = 8, 9 and 10.
- Maze: for each of the 6 planets and 50 seeds, the maze is connected, dead ends are at most 5%, and the same seed reproduces the same maze.
- Pathfinding: A* returns valid shortest paths (compare with breadth-first search), including through portals.
- Navigation: 10,000 steps of random input never leave the graph or cross a closed edge, positions stay on the sphere, and orientation stays normalised and continuous across cube edges and corners.
- Camera: along a path that crosses all 12 cube edges and passes all 8 corners, the transported camera frame never rotates by more than a small bound in one step.
- Dynamic mechanics: after any mutation, every remaining mote is reachable from the player.
- Shades: over 5 simulated minutes of the invulnerable bot playing each planet, with the level restarting whenever it is cleared, no Shade stays on one node for more than 3 s unless it is stunned, frozen or inside a portal. Shades that wait in the pen pace about in it.
- Abilities: each of the eight changes simulation state as specified.
- Bot: with invulnerability on, the built-in bot clears each of the 6 planets and the mote count ends at zero. With invulnerability off and no input, the lives run out and the state becomes game over. Restart restores the initial state.
- Saving: a save and load round trip, and the corrupt-data fallback.
- Voyage model: star-frame orbits close after one period. A galaxy-frame position equals the star's position plus the star-frame position. Periods follow Kepler's third law. Each world's offset along the direction of travel swings between plus and minus half its orbit radius. The bob crosses the galactic plane 5 times in one galactic orbit. In true proportions an Earth-like orbit advances 46 ± 1 radii per loop. The odometer gives 1,100 km for 5 s and 198,000 km for 15 minutes.
- Day and night: about half of the nodes are in daylight at any time, the day line returns after one spin period, and the Shade speed factor applies only in daylight.
- Combo: the multiplier rises at its thresholds and multiplies the mote score, holds while motes keep coming, and decays after 1.2 s without collecting.
- Difficulty: the three settings give 5, 3 and 2 lives, and differ in cooldowns, Shade speed and hazard rate.
- Events: each of the five is announced at least 3 s ahead, none starts in the first 20 s, only one runs at a time, and at the moment it is announced a danger zone covers neither the player's node nor every exit of that node.
- Input: one press, one turn, with the view turning behind the player as the follow cameras turn. The first move from rest starts on the next step.
- Voyage clock: a level's distance and the running total agree with the one clock, across a pause and under `speed`.
- Level sky: the star is drawn in the level's sky in the direction the light comes from, and the angles between the star, the galactic plane and the direction of travel in that sky are the ones the voyage model gives for the level's staged time.
- Quality governor: long frames lower the level one step at a time, sustained headroom raises it, and it never flickers between two levels.

Test hooks in the running game. A browser agent cannot play a fast arcade game reliably and may be unable to run scripts in the page, so expose state like this:

- URL parameters: `planet` (1 to 6), `seed` (1 when it is not given), `difficulty`, `cam` (`tiny`, `orbit`, `chase`), `god=1`, `autoplay=1` (the built-in bot plays the level through the real simulation), `speed` (simulation speed multiplier for autoplay, 1 to 8), `unlock=all`, `event` (force one; it still waits for the first 20 s), `debug=1`, `mute=1`. `unlock=all` and `mute=1` apply to the session only and are never saved, so a reload shows the real progress.
- Voyage parameters: `view=voyage` (open the voyage map), `frame` (`star`, `galaxy`), `scale` (`legible`, `true`), `zoom` (`system`, `bubble`, `galaxy`), `vt` (freeze voyage time at this value), `daytime` (0 to 1, freezes the world's spin: 0 is noon at the player's start node and 0.5 is midnight there). With `daytime` set, the day line stands still. `vt` and `daytime` change what is drawn and are never saved.
- Staging for screenshots: `stage=lineup-calm` and `stage=lineup-dazzled` place every Shade of the planet a few steps around the start node, calm or dazzled, and pause the level. `stage=hidden-shade` places one hostile Shade where the current camera cannot see it (behind the planet in Tiny Planet View, behind the camera in the follow cameras) and pauses the level. `slowframes=1` feeds the quality governor long frame times, whatever the real ones are, so that it can be seen to act. `quality=max` pins the quality at the top level and switches the governor off.
- `debug=1` shows a DOM readout (fps, draw calls, node count, motes left and total, player node, Shade states, quality level) and a toggle for a graph overlay. It also exposes the engine object on `window`, under a name given in the README, for the scripts in `tools/`.
- Console lines: `READY {…}`, `LEVEL_START {…}`, `LEVEL_COMPLETE {"planet":1,"score":0,"stars":0}` with the real values, `GAME_OVER {…}`, `SAVE_OK`, and `VOYAGE {"frame":"galaxy","scale":"legible","km":0}` with the real values when the voyage map opens. Also `EVENT_ANNOUNCE {…}`, `EVENT_START {…}` and `EVENT_END {…}` with the event's id, and `QUALITY {…}` when the governor changes level.
- Runs started with test hooks still save progress, so unlocks can be checked after a reload.

Browser checks. These live in `tools/` and run with `npm run verify`. That command starts its own server: it clears the dev server's cache, starts the server on a free port, prints the address, and stops the server at the end. It can also be pointed at a server that is already running, for work in progress. `npm run evidence` does the same. Both repeat the console check against `npm run preview`, so that the build in `dist/` is checked as well. Each check prints what it checked and what it found, and exits with an error when it fails.

- **Console:** from a cold start, with sound on and the browser's default autoplay policy, play a level to the end with the bot. Once the voyage map exists (phase 5), take the whole path instead: from the menu to the map, land, play the level, and climb back to the map. Zero errors and zero warnings.
- **Keys:** C cycles the three cameras, Escape pauses and resumes, R restarts the level, M mutes.
- **Hold:** in each camera mode, from rest, hold Left for 3 s, and in a second run Right, on a seed and a start where Glim, after its first move, passes at least one node with an open exit on that same side of its heading. The check asserts that it did pass one: otherwise it proves nothing. After its first move, Glim leaves every node by the exit that is straight on from the edge it arrived by, or stops ("one press, one turn"). Keep the route clear of the cube corners, where straight on is itself a bend.
- **Markers:** with `stage=hidden-shade` a marker is shown in each camera mode, and with the Shade in view there is none.
- **Touch:** real touch events (a swipe) move Glim, and the layout at 390×844 has no horizontal overflow.
- **Gamepad:** with `navigator.getGamepads` replaced by a standard-mapping pad, the stick moves Glim, A dashes, X and B use the abilities, Y changes the camera and Start pauses.
- **Reduced motion:** with `prefers-reduced-motion` emulated, shake, field-of-view kicks and flashes are off.
- **Saving:** complete a level and change a setting, then reload: the unlock, the best score and the setting are still there. Tier 2: buy an upgrade and a skin, reload, and they are still owned.
- **Lost context:** lose the WebGL context with the `WEBGL_lose_context` extension and restore it. With the level paused, a screenshot taken after the restore differs from one taken before the loss by less than 2% on average per colour channel, and no error or warning is logged other than the browser's own message about the lost context.
- **Governor (Tier 2):** with `slowframes=1` the console logs `QUALITY` with falling levels, and the size of the drawing buffer or of the bloom targets really shrinks. With `quality=max` the level stays at the top, whatever the frame times are.
- **Launch:** the test described in `<handoff>`.

Measurements. These also live in `tools/`, and each one writes a text file into the evidence folder.

- **Frame timing (H2).** Use a visible browser window of 1600×900 at device pixel ratio 1 with hardware WebGL, the bot playing at speed 1 with `quality=max`, for at least 10 s on each planet once the level has settled, and one more run that starts at `EVENT_START` and lasts as long as the event does. First measure an empty page the same way: that is the ceiling of the display on this machine, and it is not always 60 Hz. Just before each run the tool records how busy the GPU is with other programs, if the system lets it find out, and says so if it cannot. For each run it records fps, the median, the 95th and 99th percentile and the longest frame interval, the number of frames over 20 ms, the draw calls, and the time per frame spent in your own code. It runs the whole series twice. The target interval is the display's, but never shorter than 16.7 ms. The measurement passes when, on every planet and in both series, the median interval is no more than 5% above the target and the 99th percentile is under twice the target. If the medians of the two series differ by more than 10% on any planet, the measurement is not valid: report both series and the likely cause. Name the GPU. A desktop GPU here means a discrete graphics card. On integrated graphics, on software WebGL or without a visible window, report the numbers you have and leave H2 unverified.
- **Day line (J5).** Load the `daytime=0.25` view of evidence item 12 again with `debug=1`, so that the tool can read the camera and the star's direction, and hide the interface for this capture. Sort every pixel of the planet's disc into day or night with the model, not by eye: cast the pixel's ray onto the sphere and test that point against the star's direction, as `isDay` does. Leave out the points close to the line (the dot product of the surface normal and the star's direction between -0.1 and 0.1) and the outermost rim of the disc (the cosine of the angle between the surface normal and the direction to the camera below 0.2). Luminance is 0.2126 R + 0.7152 G + 0.0722 B on the 8-bit values of the screenshot. Report the mean of the day part, the mean of the night part and their ratio.
- **Sound (H3).** Render every sound of the game through an `OfflineAudioContext`, and check that it is not silent, does not clip and lasts about as long as intended, and that the mote sound rises in pitch along a combo chain. This does not say whether it sounds good. Only a person can.
- **Bot table (2.13).** Clear rate, lives lost and clear time without invulnerability, for each planet and each difficulty.

## 3. Acceptance checklist

This list defines "done". It is also the scorecard used to compare builds. Items marked (revised) or (new) differ from the earlier version of this brief. The others are unchanged, and no id has moved. The marks are for whoever compares builds made from different versions. For you every item counts the same. Section 3.1 says what counts as proof for each item.

**A. Builds and runs**

- A1. On a clean checkout, `npm install`, `npm run typecheck`, `npm run test` and `npm run build` all succeed with zero errors.
- A2. (revised) `npm run dev` serves the game with zero console errors and zero console warnings, and no missing assets, from a cold start with sound on. At the phase 2 gate this covers a whole level started from its address. In the final pass it covers the whole path: menu, voyage map, landing, a level played to the end, and the climb back to the map.
- A3. The README gives working startup instructions and lists the controls and test hooks.
- A4. (new) I can start the game from a fresh shell in another directory with the start block that opens the README, which the final report quotes together with the folder's path, and the launcher works.
- A5. (new) `npm run verify` and `npm run evidence` run from the repository, and the evidence set was produced by them from the final commit.

**B. World, movement and camera**

- B1. The player can travel all the way around a planet in every direction, across cube edges and corners, with no movement glitch and no camera flip.
- B2. Every generated maze is connected and solvable (proved by the test suite).
- B3. Movement never passes through a wall, and buffered turns work at intersections.
- B4. All three camera modes work, switch with C, never clip the planet and never flip. Tiny Planet View is the default.
- B5. (revised) Every hostile Shade that is not visible on screen is marked, in all three camera modes, and a visible Shade is not.
- B6. (new) One press, one turn: holding a direction never makes Glim turn twice, in any camera mode.

**C. Core loop**

- C1. Motes are collected and counted exactly, and collecting the last one completes the level.
- C2. Lives, damage, invulnerability, game over and restart (R) all work.
- C3. Flares dazzle the Shades, and dazzled Shades can be defeated for a chain bonus.
- C4. The combo multiplier rises and decays as specified.
- C5. With `autoplay=1&god=1` the bot completes planet 1 and the console logs `LEVEL_COMPLETE`.

**D. Shades**

- D1. Shades follow valid paths, never cross walls and never get stuck.
- D2. The six roles behave visibly differently, as described in 2.7, and can be told apart by silhouette.
- D3. All seven states of the state machine are implemented and reachable.

**E. Abilities**

- E1. All eight abilities have a working gameplay effect, not just a visual one.
- E2. Cooldowns are shown in the HUD, capsules refill them, and at most two timed powers run at once.
- E3. Abilities unlock progressively and can be equipped on E and Q.

**F. Planets**

- F1. All six planets are playable and reachable through progression, and the transitions between planets work without errors.
- F2. Each planet's mechanic works as specified and is announced before it takes effect.
- F3. No mechanic can leave a mote unreachable or cause unavoidable damage.
- F4. Each planet has its own distinct look, lighting and ambience.

**G. Progression**

- G1. Missions, stars and the completion screen work.
- G2. Progress, settings and best scores are restored after a page refresh.
- G3. The three difficulty settings change behaviour, lives, cooldowns and hazards.

**H. Presentation and feel**

- H1. Main menu, voyage map, HUD, pause, settings, victory and game-over screens are all present and polished.
- H2. (revised) A steady 60 fps on a desktop GPU on every planet, measured as 2.16 describes, with your own code within 4 ms per frame and at most 200 draw calls. Without a desktop GPU, report what you measured and mark the 60 fps claim unverified.
- H3. (revised) Synthesised audio covers motes, flares, abilities, defeats, damage, UI and events, can be muted, and every sound passes the offline check of 2.16. How it sounds to a person is unverified unless a person listens.
- H4. The reduced-motion setting works.
- H5. (revised) The game is readable at a glance: paths, motes, Glim and the Shades are never lost in effects, on every planet, by day and by night, with Shades calm or dazzled, and during events.
- H6. (new) The game recovers from a lost WebGL context.
- H7. (new, Tier 2) The quality governor lowers the quality under load and restores it afterwards.

**I. Tier 2**

- I1. (revised) The five special events work, are announced by banner and by a sign in the sky that is on screen in every camera mode, and never cause unavoidable damage.
- I2. The upgrade shop and the four skins work and persist.
- I3. (revised) Gamepad and touch controls work: touch with real touch events, the gamepad at least through a stubbed standard-mapping pad. A physical controller is unverified unless a person tries one.
- I4. The Titan has announced special attacks and three vulnerability phases.

**J. The voyage**

- J1. The planet selection screen is the voyage map: the star and the six worlds move, each world draws a helical trail in the galaxy frame, a world can be selected and landed on, and finishing a level returns to the map.
- J2. F blends continuously between the galaxy frame (helices) and the star frame (closed orbits), and the positions agree in both.
- J3. The helices are right: the orbital plane is tilted about 60° to the star's path, worlds pass ahead of and behind the star, and outer worlds draw longer waves. T switches to true proportions, where the trails are almost straight, and the screen states the compression used in legible proportions.
- J4. In every level the sky comes from the voyage model and matches the planet's leg, the star lights the planet from its direction in the model, and the sky stays behind the action.
- J5. (revised) The line between day and night sweeps across the maze and is seen at a glance (the day part of the disc at least 1.3 times as bright as the night part, measured as 2.16 describes), the night side stays readable, Shades are 10% slower in daylight, and the HUD shows day or night.
- J6. (revised) The completion screen states the distance travelled during the level at 220 km/s, the voyage map shows the running total, and the two agree because there is one voyage clock.
- J7. (Tier 2) The bubble zoom level shows the inner and outer shells, the blunt nose and the tail, and breathes with the star's activity.
- J8. (Tier 2) The galaxy zoom level shows the star's position, orbit and bob, with the bob labelled as exaggerated, and the voyage log cycles through the facts.
- J9. (revised) Every number shown about the voyage matches the table in 2.11, and every compression or exaggeration is labelled on screen, on every layout.

### 3.1 How each item is proved

A pass needs the proof named here. Reading the code is never proof of something that a test or the browser can check.

- **T**: a Vitest spec that would fail if the item were broken.
- **B**: a browser check in `tools/`, run by `npm run verify`.
- **S**: a screenshot of the evidence set that you have opened and looked at.
- **M**: a measurement written to the evidence folder.
- **P**: only a person can confirm it. You cannot pass it yourself: report it as unverified, and say what the person has to do.

An item that has a P part is `passing` when its other proofs pass, and its P part is listed in the report as unverified. H2 is the exception, because its P part is the claim itself: it is `passing` only when the frame timing was measured on a discrete graphics card and met the thresholds of 2.16, and `unverified` otherwise.

| Item | Proof |
|---|---|
| A1 | A fresh clone of the final commit in an empty folder: `npm install`, typecheck, test and build, with the transcript kept as evidence item 1 |
| A2 | B (console) |
| A3 | Follow the README from its first line in a fresh shell |
| A4 | B (launch), with the transcript kept as evidence item 14 |
| A5 | Both commands run on the final commit, and the manifest names that commit |
| B1 | T (navigation, camera) and B (console: a whole level without errors) |
| B2, B3 | T |
| B4 | T (camera), B (keys) and S (items 2 and 4) |
| B5 | B (markers) and S (item 15) |
| B6 | T (input) and B (hold) |
| C1 | T (bot) |
| C2 | T, B (keys: R) and S (item 6) |
| C3 | T and S (item 17) |
| C4 | T (combo) |
| C5 | The console line and S (item 5) |
| D1, D3 | T |
| D2 | T and S (item 17, with the greyscale copies) |
| E1 | T |
| E2 | T and S (the HUD in item 2) |
| E3 | T and S (item 7: the unlock and the loadout on the map) |
| F1 | T (the bot clears all six) and B (console: the transitions) |
| F2, F3 | T |
| F4 | S (items 2 and 3) |
| G1 | T and S (item 5) |
| G2 | T, B (saving) and S (item 7) |
| G3 | T (difficulty) and M (item 23) |
| H1 | S (items 5, 6, 7 and 8) |
| H2 | M (item 18). The 60 fps on a desktop GPU: P, unless you are running on one |
| H3 | M (item 19) and B (console, with sound on). How it sounds: P |
| H4 | B (reduced motion) |
| H5 | S (items 2, 3, 12, 16, 17 and 25) |
| H6 | B (lost context) |
| H7 | T (quality governor) and B (governor) |
| I1 | T (events) and S (item 16) |
| I2 | T and B (saving: the purchases) |
| I3 | B (touch, gamepad) and S (item 9). A physical controller: P |
| I4 | T and S (the Titan in item 17) |
| J1 | B (console: land and climb back) and S (items 7 and 10) |
| J2 | T and S (item 10) |
| J3 | T and S (items 10 and 11) |
| J4 | T (level sky) and S (items 2 and 3) |
| J5 | T, S (item 12) and M (item 22) |
| J6 | T (voyage clock) and S (item 5) |
| J7, J8 | S (items 13 and 26) |
| J9 | Item 24, checked line by line against the table of 2.11, and S (the labels in items 2, 9, 10, 11 and 13) |

## 4. Milestones

Work in this order. Each phase has a gate. At the end of each phase, run the whole test suite and `npm run verify`, and confirm that everything from earlier phases still works. Where an item depends on something that a later phase builds (A2 and F1 need the transitions of phase 5, for example), check at its gate the part that exists, and the whole item in the final pass.

| Phase | Scope | Gate |
|---|---|---|
| 1. Core foundation | Project structure, cube-sphere graph, maze generation, navigation, motes, stable camera, one planet, the launcher, the first browser checks in `tools/` | A1, B1 to B4, B6, C1 |
| 2. Arcade gameplay | Two Shade roles, pathfinding, markers for hidden Shades, scoring, lives, win and lose states, HUD, the bot and its hooks | A2, B5, C2 to C5, D1 |
| 3. Abilities | The eight abilities, cooldowns, capsules, effects | E1, E2 |
| 4. Planet variety | All six planets with their mechanics, the remaining Shade roles, the voyage model, the sky of each level, day and night | D2, D3, F1 to F4, J4, J5 |
| 5. Progression | Missions, stars, unlocks, loadout, difficulty, saving, menus, the voyage map as planet selection, the odometer | E3, G1 to G3, H1, J1, J2, J3, J6 |
| 6. Polish | Animation, lighting, sound, UI, performance, recovery from a lost context, then Tier 2 | H2 to H7, I1 to I4, J7, J8, J9 |
| 7. Final pass | Every item of section 3, the README, the evidence set produced from the final commit, the launch check and the report | every item, A4 and A5 included |

## 5. Evidence set

Produce these as the final evidence. They are the same for every build, so results can be compared side by side. Screenshots at 1600×900. Items 1 to 13 are unchanged from the earlier version of this brief. Items 14 to 26 are new.

1. The full output of `npm run typecheck`, `npm run test` and `npm run build`.
2. `/?planet=1&cam=tiny&debug=1&mute=1` (screenshot).
3. `/?planet=2&unlock=all&cam=tiny&mute=1`, and the same for planets 3, 4, 5 and 6 (five screenshots).
4. `/?planet=1&cam=orbit&mute=1` and `/?planet=1&cam=chase&mute=1` (two screenshots).
5. `/?planet=1&autoplay=1&god=1&speed=4&mute=1`: wait for the console line `LEVEL_COMPLETE`, then capture the victory screen.
6. `/?planet=1&mute=1` with no input: wait for the console line `GAME_OVER`, then capture the game-over screen.
7. Reload after step 5: the voyage map shows planet 2 unlocked (screenshot).
8. Main menu, pause and settings screens (three screenshots).
9. At 390×844: the touch layout, with no horizontal overflow (screenshot).
10. `/?view=voyage&frame=galaxy&vt=40&mute=1` and `/?view=voyage&frame=star&vt=40&mute=1`: the same moment in both frames (two screenshots).
11. `/?view=voyage&frame=galaxy&scale=true&vt=40&mute=1` (screenshot).
12. `/?planet=3&unlock=all&daytime=0.25&cam=tiny&mute=1` and the same with `daytime=0.5`: the day line across the maze, and the night side (two screenshots).
13. `/?view=voyage&zoom=bubble&mute=1` and `/?view=voyage&zoom=galaxy&mute=1` (two screenshots, Tier 2).
14. The launch check of `<handoff>`: its transcript, with the directory it started from, the start block as the README gives it, and the `READY` line.
15. `/?planet=1&stage=hidden-shade&cam=tiny&mute=1`, and the same with `cam=orbit` and `cam=chase`: the marker for a Shade that cannot be seen (three screenshots).
16. `/?planet=1&autoplay=1&god=1&event=frenzy&cam=tiny&mute=1`, captured when the console logs `EVENT_ANNOUNCE`, and the same for `golden`, `gravity`, `storm` and `meteor`. Then all five again with `cam=orbit`, and again with `cam=chase` (fifteen screenshots, Tier 2).
17. `/?planet=1&stage=lineup-dazzled&cam=tiny&mute=1`, and the same for planets 2 to 6 with `unlock=all` (six screenshots). Then `/?planet=6&unlock=all&stage=lineup-calm&cam=tiny&mute=1` and the same with `cam=orbit` (two screenshots), each of these two with a greyscale copy.
18. The frame timing table of 2.16.
19. The sound report of 2.16.
20. The output of `npm run verify`.
21. `evidence/manifest.json`: for every file of the evidence set, the command or address that produced it, the commit, the date and time, and one line saying what you saw in it.
22. The day line report of 2.16.
23. The bot table of 2.16.
24. The voyage texts: a file, written by a tool, with every sentence, number and label about the voyage that the game can show (captions, HUD notes, the voyage log, the completion screen).
25. `/?planet=1&daytime=0.5&cam=tiny&mute=1`, and the same for planets 2, 4, 5 and 6 with `unlock=all`: the night side of the other five worlds (five screenshots).
26. The two views of item 13 again, five seconds later, so that the breathing of the bubble and the turning of the voyage log can be seen (two screenshots, Tier 2).

Rules for all of it:

- "The final commit" in this brief means the last commit that changes anything except the evidence folder, `PROGRESS.md` and `checks.json`. The evidence is made from it and committed after it, and the manifest names it.
- The final evidence set is produced in one run of `npm run evidence` from the final commit, against a freshly started server. Evidence made before the last change to the code is stale, and stale evidence is not evidence.
- Item 1 is taken from a fresh clone of the final commit in an empty folder, not from your working folder, and includes the output of `npm install`.
- Items 5 and 7 share one browser profile: for item 7, open `/?view=voyage&mute=1` in the profile in which item 5 was completed.
- Item 9 is `/?planet=1&mute=1` in a touch-enabled viewport of 390×844.
- Once the quality governor exists, the evidence run adds `quality=max` to every address, so that the screenshots do not depend on the speed of the machine. Otherwise the addresses are used exactly as written.
- Open every screenshot and look at it. If it does not show what the item claims, it is not evidence: fix the game or fix the capture. Capture after the level's title card and other passing overlays have gone, unless they are the subject.
- Never edit an evidence file by hand. The one exception is the line of the manifest that says what you saw in each file: you write that after looking.

</specification>

<working_protocol>
**Order of work.** Finish and verify Tier 0 of 2.2 before Tier 1, and Tier 1 before Tier 2. If something is not reliable yet, finish and validate the foundation first, hide the unfinished part, and say so in the report. Do not stop at an outline, a plan or pseudocode: produce runnable code and clear startup instructions.

**Ground the code in what is installed.** After `npm install`, read the installed versions from `package.json` and code against their types and documentation, not against memory.

**Test as you go.** Run `npm run typecheck` and the relevant Vitest files after each change, and the whole suite at each phase gate. Tests and the bot exist to verify the game, so write general solutions: when a test fails, fix the cause, and do not delete or loosen a test or special-case the simulation to make it pass. If a test itself is wrong, fix the test and say why.

**Verify in a real browser.** Passing unit tests do not prove that a WebGL game renders. Write the browser checks of 2.16 in phase 1 and extend them as you go: they are part of the product, not scratch work. At each phase gate run `npm run dev` and `npm run verify`, load the game, read the console, capture screenshots and look at them yourself. Use whatever browser tooling you have: a connected browser, Playwright, or headless Chrome from the shell (software WebGL flags such as `--use-angle=swiftshader --enable-unsafe-swiftshader` are enough for screenshots, but not for frame timing). Do not try to play in real time: use `autoplay=1`, `god=1`, `speed` and the console lines of 2.16 to prove that levels complete. If you truly cannot run a browser, say so plainly and mark the visual items as unverified instead of passing.

**Look at what you capture.** A screenshot that nobody has looked at proves nothing. In the previous build, looking is what found a white blot on the planet at midnight, meteor streaks drawn as giant wedges, event signs that were off screen, and dazzled Shades that could not be seen on ice. Every one of them had passed its tests.

**Check the console from a cold start.** After you edit files, a dev server's hot reload can print errors that a fresh start would not. Before a console check counts, stop the server, clear its cache, start it again and load the page fresh.

**Track state on disk.** Keep `PROGRESS.md` (phase status, decisions taken, known gaps) and `checks.json` (one entry per checklist id with `not_started`, `failing`, `passing` or `unverified`, plus the evidence). Initialise git and commit at each phase gate. If your context is compacted or you resume in a new session, start by reading this brief, `PROGRESS.md`, `checks.json` and the git log, then run the test suite before you change anything. `unverified` means that the item could not be checked here, and it comes with the reason and with what would settle it. It is not a soft pass. Use it for what only a person or other hardware can confirm (the P entries of 3.1), and for nothing that you could have tested.

**Tie every claim to something that ran.** Three habits spoiled the previous build's report, and none of them is allowed here. The first is calling something verified because the code looks right, when a test or the browser could have checked it. The second is quoting a number from the configuration file or from your notes instead of from the code that runs: that build's configuration said the lantern lit 5 steps while its shader used 3.2. The third is keeping a pass that was earned before later changes. When in doubt, run it again.

**Stay inside the specification.** Build everything it asks for, completely. Where it is silent, choose the simplest option that serves the priorities in 2.2 and record the decision in `PROGRESS.md`. Do not add features it does not ask for.

**Keep going until it is finished.** Do not pause for plan approval or between phases, and do not end a turn with a list of remaining work or an offer to continue: do the next part. Work through ordinary obstacles (an error, a timeout, a failing tool) by diagnosing them and trying another route. Stop only for a real blocker that needs me, such as a permission you cannot obtain. A contradiction in this brief is not a reason to stop: take the reading that best serves the priorities of 2.2, record both readings and your choice in `PROGRESS.md` and in the report, and carry on. A progress note is not a stop either: send it and carry on.

**Delegating.** If you can hand work to helper agents, give them self-contained modules behind an interface that you have fixed first. The audio synthesiser was built that way in the previous build and fitted in, though nobody has judged it by ear. Keep the integration, the verification and the report yourself. A helper's report is a claim, not a proof: check its work as you check your own.

**Review before you finish.** Before the report, have the work reviewed by someone who is not anchored on your view of it: a fresh helper agent with no context if you have one, otherwise yourself, starting from the checklist and the running game and not from your notes. Hand over the checklist, the evidence folder and the address of the running game, not your conclusions, and ask what a sceptical judge would reject. Fix what comes back, then produce the evidence again.

**Clean up.** Before the final report, remove scratch scripts, temporary files, browser profiles and anything else that is not part of the deliverable. Keep `tools/` and the evidence set. Stop every process you started, and check that it is really gone (its port is free), except the server you leave running for me under `<handoff>`.
</working_protocol>

<handoff>
The previous build could not be started by the person it was built for. Its report said `npm run dev` and gave an address. By then the server had been stopped during clean-up, and the project sat in a temporary folder made by the agent's environment, whose path the report never gave. The address answered with a refused connection. Make sure that cannot happen again.

- **Say where it is.** The report gives the absolute path of the project folder, and says whether the folder is temporary.
- **One source for the instructions.** The start block that opens the README (2.3) is the only place where the launch commands are written. The report quotes it, and puts the absolute path of the project folder in front of it.
- **Test them.** The launch check takes the path of the project folder as its argument. For each shell that is native to the system it runs on (PowerShell and cmd on Windows, bash or zsh on macOS and Linux), it opens a fresh one in another directory, changes to the project folder, runs that shell's line of the start block exactly as the README gives it, with `GLIM_NO_BROWSER=1` set, checks that the page loads and logs `READY`, and stops what it started. It runs once more in the fresh clone of evidence item 1, where the dependencies are not installed yet. Its transcript is evidence item 14. The launcher for an operating system you are not on cannot be run here: report it as unverified. A change to the README or to the launcher is a change like any other: commit it and produce the evidence again.
- **Leave it running if you can.** If your environment lets you leave a process running where I can see it and stop it, such as a terminal tab, end with the game running, and give the address and how to stop it. If it does not, say plainly that nothing is running and that I have to start it with the launcher.
- **Say what is running.** The instructions in the report end with one line on what is running right now, and on which port.
</handoff>

<notes_from_a_previous_build>
These notes come from the agent that built the game from the earlier version of this brief. They are advice, not requirements: where they differ from the specification, the specification wins. None of that build's files exist in your workspace.

**Approaches the previous build used.** They passed that build's tests, and that is all this list claims.

- One traversal predicate for everything that moves: "can this kind of agent cross this edge now", over per-edge flags (open, hidden, marked for Phase Shift, Stalker gate, one-way lane, gate, vanishing, part of a rotating block). Hidden passages, marked walls and lanes then become data instead of special cases, and the bot, the Shades and the validator all agree.
- Portals as extra links with "departure states": standing on a portal node means departing from its partner. Breadth-first search, the shared distance field and A* all used that one model, so every planned path could be walked.
- An A* heuristic of the great-circle angle divided by the largest edge angle (admissible in steps), with a term for portal shortcuts, and re-opening of nodes so that paths stay optimal.
- One distance field from the player's node, shared by all chasers and cached by target, by kind of agent and by a version number of the graph that every mutation increases.
- Neighbours across cube edges found by folding the unwarped cube coordinates, with the equal-angle warp applied to positions only.
- Maze braiding aimed at 1.5% dead ends (the limit is 5%), followed by breaking every corridor longer than 6 nodes.
- A cap on the turn rate of an entity's orientation (about 21 rad/s), so that even an instant reversal turns over a few frames instead of snapping.
- A bot that walks to the nearest mote by breadth-first search over the same predicate, never reverses before it reaches a node that still holds a pickup (otherwise it oscillates), and steers around Shades and hazards when it is not invulnerable.
- Walls, paths and decorations as instanced meshes bent onto the sphere by a small vertex-shader patch, and day and night as one more patch that shares its uniforms across all the planet's materials.
- The Titan with three announced attacks (a shock ring, a line charge and a call for help), its core exposed for a few seconds after each, one armour plate lost per hit, and the shock ring used only when Glim can reach a safe node in time.
- The voyage model in co-moving axes (x along the direction of travel, y toward galactic north). Every orbit closes exactly in that frame, and a galaxy-frame position is the star's position plus the same offset turned into galaxy axes. The planetary plane leans 30° from the local direction of travel at every moment.
- The galactic orbit compressed to one hour of voyage time and the bob drawn at 2% of the galactic radius, both labelled, so that the path visibly curves and rises during play. The innermost world's period on the map was 16 s.
- Each level's sky computed at a fixed point of the bob that matches its leg, plus the level time. The planet spins about the normal of its orbit, so the sky and the lighting agree.

**Starting values the previous build ended with** (Arcade unless stated; speeds in nodes per second). With them the invulnerable bot cleared every planet. No person has played them, so treat how they feel as unproven.

| What | Values |
|---|---|
| Shade speeds | Hunter 5.35, Interceptor 5.2, Stalker 5.05, Trickster 5.0, Guardian 4.9, Titan 3.3. Dazzled ×0.55, returning to the pen ×2.4 |
| Difficulty (Casual / Arcade / Expert) | Shade speed ×0.86 / 1 / 1.07. Reaction delay 0.6 / 0.25 / 0 s. Interceptor look-ahead 2 / 4 / 6 steps. Flanking 0 / 0.5 / 1. Patrol and chase rhythm 9 and 11 s / 6.5 and 18 s / 4.5 and 26 s. Cooldowns ×0.8 / 1 / 1.15. Hazard rate ×0.7 / 1 / 1.3. Pen release every 5 / 3.5 / 2.2 s. Chance of a random exit while chasing 22% / 8% / 0 |
| Combo | ×2 at a chain of 6 motes, then 16, 30, 48, 70, 96 and 126 for ×3 to ×8. After 1.2 s without collecting it loses one level, then one more every 0.45 s |
| Score | Mote 10 times the multiplier, golden mote 60, flare 50, shard 500, capsule 100. Dazzled Shade 200, doubling along the chain up to 6,400. Titan hit 1,500, Titan defeated 5,000. Clearing 1,000 plus 300 per life left, and 15 per second under par |
| Per planet (1 to 6) | Flares 4, 4, 5, 5, 5, 6. Capsules 2, 2, 2, 3, 3, 3, each returning 35 s after it is taken. Par times 140, 150, 180, 190, 230 and 260 s |
| Mechanics | Lanes: 6 lanes of 4 nodes, off for 4 s and on for 6 s, with a 2 s warning before each switch. Gates: 8, open for 5 s of every 9, plus 4 hidden passages. Lava on 16% of the nodes on a 7 s cycle, and 7 vanishing edges gone for 3 s of every 8. Portals: 4 pairs. Rotating blocks: 4, every 11 s. Marked walls for Phase Shift: 9 per planet. Stalker gates: 8 on planet 5 and 6 on planet 6 |
| Titan | An attack every 11, 9 and 7 s in its three phases, announced 1.6 s ahead, with the core exposed for 4.5 s |
| Events | The first one after 20 s, then 16 to 34 s apart, announced 3.2 s ahead. Frenzy 9 s. Golden Rush 12 s with 14 golden motes. Power Storm 4 capsules. Meteor Shower 10 strikes, each with a 1.6 s warning |
| Economy | 1 spark per 100 points, and 15 per new star. Upgrades cost 40, 90 and 160. Skins cost 80, 120, 160 and 220 |
| Missions | The timed chase starts when 35% of the motes are collected |
| Cameras (planet radius 10) | Tiny Planet View: field of view 40°. Orbit Follow: about 7.2 behind and 9.5 above, field of view 55°. Dynamic Chase: about 3.9 behind and 5.4 above, field of view 59° rising to 66° with speed |
| Day and night | Ground and walls ×0.22 at night, paths ×0.6, motes ×0.7, the lantern reaching 3.2 steps and lifting the ground at most 35% of the way to daylight |
| Bloom | Strength 0.42, radius 0.35, threshold 0.86 |

**Traps it fell into**

- The sky came out grey because sRGB colour values were written into a shader that works in linear space.
- At midnight, with the star exactly behind the planet as seen from the camera, a white blot appeared on the planet and bloom spread it. A zero-length specular half vector was suspected, but guarding it did not remove the blot. Tilting the light slightly in that one configuration did. The cause was never pinned down, so look at the `daytime=0.5` screenshot.
- The angle of the meteor streaks was taken from two raw components of a vector instead of from a proper basis around the direction of travel. In parts of the sky the streaks became huge wedges.
- A shader patch added a uniform without declaring it in the fragment shader, and the material failed to compile. Materials patched in different ways also need different program cache keys, or they can end up sharing one compiled program.
- Self-lit paths and motes, together with a wide lantern, hid the line between day and night completely.
- The first Golden Rush glow flooded the whole sky and had to be toned down. In the star frame the map camera looked at the orbits edge-on until it was moved ahead of the star and to one side.
- Several constants in the configuration file were read by nothing, and the notes quoted one of them as a fact.
- The odometer had two clocks at first, so the distance of a level and the running total disagreed.
- Some frame-rate runs were taken while another program was using the same integrated GPU. The numbers ranged from about 12 to 56 fps for the same kind of scene, while the game's own code took 2 to 4 ms per frame throughout. The display there topped out near 56 Hz, which an empty page showed at once.
- Headless Chrome once reported a lost WebGL context during an automated run, and it did not happen again. Recovery had never been tested.
- After stopping a server, check that its port is free. Twice the stop was reported as done while the server was still listening.
- Write scripts to a file and run the file. Scripts passed inline through the shell, with quotes and backslashes in them, arrived mangled.
- Screenshots taken too early showed the level's title card over the HUD.
- Evidence went stale more than once: screenshots from before a change of size or colour, a clean-clone check older than the last four commits, and a results file that still carried the verdict of a first, wrong measurement. Each was caught only in review.
</notes_from_a_previous_build>

<definition_of_done>
You are done when all of this is true:

1. From a fresh clone of the final commit, `npm install`, `npm run typecheck`, `npm run test` and `npm run build` succeed with zero errors.
2. Every item of the acceptance checklist in section 3 is `passing` with the proof that 3.1 names, or is listed in the report as failing or unverified, with the reason and with what would settle it.
3. The running game shows zero console errors and zero console warnings, from a cold start with sound on.
4. `/?planet=1&autoplay=1&god=1&speed=4&mute=1` ends with the console line `LEVEL_COMPLETE`.
5. `/?view=voyage` shows the voyage map in both frames of reference, with zero console errors and warnings.
6. The evidence set of section 5 exists, was produced in one run from the final commit, and has its manifest. You have looked at each screenshot, and the manifest says what each one shows.
7. The launch check of `<handoff>` has passed on the README's start block, the report quotes that block with the folder's path, and the game is running for me, or the report says plainly that it is not.
8. Everything is committed, scratch files are gone, and no process that you started is still running except the one the report names.
</definition_of_done>

<final_report>
Finish with a report in Spanish, written for someone who did not watch the run. Lead with the result. Straight after it, say how to run the game: the folder, the start block of the README and the address, as `<handoff>` describes, and what is running right now. Then give a table of every checklist item with pass, fail or unverified and the evidence for it (test name, browser check, screenshot or measurement). After the table, list what stays unverified and what a person has to do to settle each item (listen to it, plug in a controller, run it on a desktop GPU, play a level). Then the decisions you took where the specification was silent, deviations and why, and known gaps. A short list of things that truly work is worth more than a long one that I cannot reproduce.
</final_report>
