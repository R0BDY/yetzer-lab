# Anti-gravity combat racer — brief v3

<context>
You are building a complete, playable 3D high-speed anti-gravity combat racing game, delivered as one self-contained `index.html`.

You start with an empty folder. There is no earlier code, document or asset to read: this brief is everything you get. It is the third version of the brief. An earlier build exists, I played it, and what it taught me is written into this version. `<previous_build>` below says what that build was and where it fell short. Three things have to come out clearly better this time: the game itself, the world behind the track, and the craft.

The result will be compared with builds of the same brief by other coding agents, and with that earlier build. It is judged on three things: the acceptance checklist in section 3, how fast and how good it feels to drive for one race, and how original and striking it looks. Feel and real verification therefore matter more than speed of delivery.

The specification fixes the game's contract (controls, craft, race rules, checks) and leaves the art to you. This is meant to be a showpiece, and I want to be surprised: go well beyond a basic implementation, take creative risks with the world, the track and the presentation, and put real effort into how the game feels.

I will judge the result by opening the file, playing a race with each craft and reading your report, not by reading the code. So the report has to tell me the truth about what works: an honest `unverified` is worth more to me than a `pass` I cannot trust.
</context>

<previous_build>
You cannot see the earlier build, so this is what you need to know about it. It is the bar to beat, not a design to copy.

**What it was.** UPFALL: a race along a magnetic ribbon strung between an ocean that hangs a kilometre overhead and the dry abyss of its old bed. One 8.7 km circuit with a glass tunnel through a hanging drop of sea, a 341 m dive, a loop, a corkscrew and a 140 m jump. Three craft, five rivals, and a surprise on the last lap, when the hanging drop tears loose and falls into the abyss. Native WebGL 2 without a library, in one file of about 335 KB.

**How it scored** on the 32 checklist items it shares with this version: 22 pass, 3 fail and 7 `unverified` (the items that need a person). The failures:

- A3: 59.1 fps on average instead of a steady 60 at 1920×1080 on my laptop, with 1.5 % of the frames late. Pixels seemed to limit it, not geometry, but the cost of each pass was never measured (2.4).
- A4: the budgets held (37 draw calls and 268,000 triangles), but the frame loop still allocated about 0.6 MB/s.
- F1: in tight corners the opponents stayed 4 to 8 m away from their own racing line.

**What I said after playing it**, in my own words:

- "las luces del camino molestan si es posible disminuir su intensidad";
- "los modelos de las naves son muy simples si es posible mejorar";
- whether "se pueden hacer mapas con mas detalles";
- and, after the lights were lowered and the craft were rebuilt from parts, I still asked for a version "que mejore el juego, el fondo y las naves".

**Where it fell short.**

- *Light.* The whole curb glowed as a wide strip, the barriers were glowing sheets, and bloom spread over the road. Gates that passed close to the camera were smeared by the speed blur into bright bands along the edges of the screen. Section 2.16 has the numbers.
- *Craft.* They began as single lofted hulls of 300 to 500 triangles. Rebuilt from parts they reached 1,650 to 2,822 triangles, with moving flaps and painted-on damage, and they were still plain where the chase camera looks: the rear and the top. There was no pilot and no racing number, two racers of the same type differed only by tint, and the panels of the title screen covered the craft the player was choosing.
- *World.* From the road it read as smooth dark columns in fog under a bright ceiling. About 95 rock spires were copies of one column, and 260 floating rocks were copies of one rock. The sea above and the abyss below were flat patterns on planes, which showed whenever the camera looked up or down. Nothing structural stood near the road except a pylon every 48 m and a gate every 360 m, and the sectors differed mostly by neon colour.
- *Game.* Laps took 38 to 41 s. The road widened to 44 m where the shortcut joined. Glow could be changed only through the URL. Wall sparks were hard to see. In one tunnel the speed blur turned the bright ribs into a pink haze that filled the frame. Only Chrome was tested, and nobody ever listened to the audio.
</previous_build>

<how_we_communicate>
Write to me in Spanish (questions, progress notes, the final report). Code, comments and all in-game text are in English.

The run is long and I will not be watching it. Before your first tool call, tell me in a line or two what you are about to do. At each milestone gate, send a short note: what passed, what did not, what comes next. Write each note so that it makes sense to someone who has not seen your tool calls.
</how_we_communicate>

<environment>
- If you have a filesystem and a shell (for example Claude Code), work in the current directory and create `index.html` at its root. The folder is empty when you start. If it sits inside a git repository that holds other work, stage only your own files by explicit path, never push, and leave every other folder alone.
- If you are in a chat-style environment without access to my folder, the deliverable is the `index.html` file itself: I will download it and open it locally in Chrome. Preview or publish it as well only if it loads unchanged there.
- If your environment cannot reach the CDN, do not try to get around the block. Install the same library version from npm and have your test browser answer the pinned CDN URL from that local copy (for example with Playwright's `page.route`), so that the file you test is byte for byte the file you deliver. Only if you cannot intercept requests, swap the URL for testing, restore it, and confirm with a diff that nothing else changed.
- If this brief is a file in the workspace, it is the source of truth: re-read the relevant section at the start of each milestone. If you received it only as a chat message and you have a filesystem, save it verbatim as `BRIEF.md` first.
- I play and test on a Windows 11 laptop with an Intel UHD integrated GPU, in Chrome. A3 is judged on that machine (2.4). If you are working on another machine, measure on the GPU you have, name it in the report, and leave headroom: an integrated GPU has little to spare.
</environment>

<specification>

## 2. Specification

### 2.1 What this is

An anti-gravity combat racing game: a complete, playable race for one player against five AI opponents, delivered as a single HTML file. It should feel like an arcade racer from the future: ridiculously fast, aggressive, loud with colour and light, and so short and intense that the player hits restart the moment the race ends.

It belongs to the anti-gravity racing genre that games such as Wipeout and Redout made famous. Take the genre's handling ideas (hovering craft, air-brakes, boost pads, weapon pads) and nothing else. Every name, craft, team, track, logo, interface element and sound in this game is original.

Speed is the product. The player must feel it in the gut, not read it on a speedometer.

### 2.2 Creative freedom and its limits

This brief fixes the game's contract: controls, craft, race rules and checks. It leaves the art to you. Invent the world, the track, the craft, the effects and the interface style, and add one surprise of your own that makes the race better (J1). Make bold choices and take creative risks. Surprise me: the obvious answer is the wrong one.

- Invent an unusual, original setting high above a strange world, and give it a name and a one-sentence premise. Generic futuristic city streets, a plain starfield and a glowing grid are not acceptable answers.
- Give the track a name and at least three signature moments that a player would describe to a friend.
- Avoid anything that looks like a template: generic assets, flat layouts, weak effects, simplistic gameplay.
- Numbers in this brief are starting values for mechanics. Tune them by testing. The thresholds of the checks in 2.14 are the exception: they are fixed. Numbers marked *previous build* were measured on that build and are given as a reference. Numbers marked *target* are goals: if you miss one, report what you measured.
- If something is technically hard, find a convincing equivalent instead of dropping the idea.
- Start from a blank slate. Do not reuse code, assets, names or decisions from earlier conversations, from memory or from other projects. That includes the previous build: it is described above so that you do not arrive at the same world, track or craft.

### 2.3 Priorities

When time, performance or complexity force a trade-off, protect these in order:

1. It runs clean at a steady frame rate.
2. One craft on the track feels fast and good to drive: handling, camera, speed cues.
3. The full race works: three craft, five opponents, three laps, combat, HUD, start and finish screens.
4. Spectacle and surprise.

Cut from the bottom. Never ship a stub: if something is not finished, leave it out of the game and the menus and list it in the report.

This version raises the bar for 3 and 4: the game around the race, the world and the craft. It does not move 1 and 2. A prettier build that drops frames or dazzles is a worse build.

### 2.4 Deliverable and technical constraints

- One self-contained `index.html` with inline CSS and JavaScript. It runs when opened directly from disk and when served by a static server.
- You choose the graphics stack: native WebGL 2, or a library loaded from a CDN, whichever gives the best performance and visual impact. Say what you chose and why in the report. Conditions:
  - It works on WebGL 2 in current desktop Chrome, Edge, Firefox and Safari without flags. A WebGPU path is allowed only with an automatic WebGL 2 fallback.
  - A library is loaded with an exact pinned version, and you code against that version's API, not memory. Check the library's current stable release when you start instead of trusting your memory of it, and name the version in the report.
  - No external assets: geometry, textures and audio are all procedural, and text uses system fonts or glyphs you draw yourself, not web fonts.
  - Procedural includes generated. Models and textures may be built at load time, or generated by a script that you write and keep next to the game (for example a headless Blender script in `tools/`) and embedded in the file as data, provided the script reproduces the embedded data exactly. Nothing made by others: no downloaded models, textures, fonts or sounds.
- Complete code: no placeholders, no TODOs, no omitted sections.
- Performance: a stable 60 fps at 1920×1080 on a modern laptop. Budget: at most 200 draw calls and 800,000 triangles, instancing for repeated scenery, pooled particles, trails and projectiles, no allocation inside the frame loop, pixel ratio capped at 2, starting at 1 and rising only while there is headroom. Use dynamic resolution: if the average frame time stays above 18 ms for 1 s, lower the render scale in steps (down to 0.6) before dropping frames, and raise it again when there is headroom. Compile the shaders and fill the pools before the countdown, so that the first boost or the first explosion does not cause a hitch.
- Target machine: 60 fps at 1920×1080 on the integrated GPU of `<environment>` is what A3 means. Design for it from the first rendering milestone, and measure it as the working protocol says.
- Pixels are probably the scarce resource, and triangles are not (*previous build*). Its frame used 37 of the 200 draw calls and 268,000 of the 800,000 triangles, and its own readout, taken headless at 1600×900, showed under 1 ms of CPU per frame. Yet at 1920×1080 its render scale sat at 0.7 to 0.9 and A3 failed at 59.1 fps. It drew into a 4× multisampled floating-point target, then ran a bloom chain and a full-resolution composite with radial blur. The cost of each pass was never measured, so this is an inference: measure yours from the first rendering milestone and report it (*target*: all post-processing under 3 ms at 1080p on that GPU). Until you know better, spend geometry freely and keep the cost of a pixel low: prefer geometry, instancing and textures generated at load to heavy shader maths per pixel, choose a cheap path for anti-aliasing and HDR, and keep full-screen passes and large transparent layers few.
- Dynamic resolution, in detail: allocate the render targets once and change the scale by drawing into a part of them. Never reallocate a render target during a race (*previous build*: each reallocation stalled the game for 380 ms). Raise the scale in small steps, undo within half a second a step that costs frames, and wait longer before each new attempt.
- "No allocation inside the frame loop" is measured, not assumed: use the browser's sampling heap profiler, with collected objects included, over 15 s after 60 s of racing. *Target*: under 50 KB/s, and garbage-collection pauses under 2 ms (*previous build*: about 620 KB/s and pauses of 6 to 11 ms, because its simulation state lived in objects and the engine boxed the numbers). What helps: simulation state in typed arrays, small hot functions that always see the same types, no `Math.hypot` in hot code, uniforms sent from reused typed arrays, HUD strings built once, and a warm-up of a few thousand simulation steps before the countdown.
- Simulation: a fixed timestep of 120 Hz, independent of the frame rate, with render interpolation, and deterministic for a given seed. At these speeds a craft covers more than 2 m per step even at 120 Hz. When a frame arrives late, catch up by running more steps (up to 0.25 s of real time per frame) instead of slowing the race down: a software-rendered test browser draws only a few frames per second, and a race has to take its normal time there too.
- Input: prevent the browser's default action for every game key (arrows and Space scroll the page otherwise), and never leave keyboard focus on a button. Read keys by `event.code`, so that Caps Lock, Shift and the keyboard layout cannot change what a key means. Ignore auto-repeat on the toggle keys, and release every key when the window loses focus.
- Handle resize and fullscreen (F11), pause when the tab is hidden, show a readable message if WebGL 2 is unavailable or the library cannot be loaded, and include an inline SVG favicon so a static server never logs a 404.

### 2.5 Track

- One closed circuit, 7 to 9 km long and 26 to 30 m wide (1 unit = 1 m), for lap times of about 40 to 55 s. Settle the length and the top speeds in M1 and M2 and aim for the middle of that range (*previous build*: 38 to 41 s with the autopilot, because its top speeds were raised late).
- Required features: long acceleration straights; tight corners; dramatic banking; big elevation changes with at least one vertiginous drop; at least one vertical transition (a loop, a corkscrew or a wall ride); at least one jump across a gap; one risky shortcut that is faster but narrower or hazardous; at least one environmental hazard. Neon emissive borders run along the whole track.
- Pads on the surface: at least 8 boost pads and at least 8 pickup pads, placed to reward good lines.
- High-frequency detail, so that speed is readable: lane stripes, chevrons, seams, regularly spaced pylons, arches or gates, tunnels, close scenery that streaks past and distant scenery that barely moves.
- Geometry: build the circuit from a closed spline with rotation-minimising (parallel-transport) frames plus an explicit bank angle. Do not use Frenet frames: they snap at inflections and twist the road. Parallel transport leaves a leftover twist where the lap closes, so spread that twist around the lap.
- Shortcut: build it as a branch with its own centre line that leaves the main road and rejoins it. Map distance along the branch onto the stretch of main-line `s` that it replaces, so that laps, checkpoints, positions, bolts, opponents and rescue keep working on both paths. Where the branch leaves and rejoins, the road does not widen beyond 30 m (*previous build*: a junction lane 44 m wide for 400 m).
- Sectors, new in this version: divide the lap into at least eight named sectors, each with its own colour and character (2.15). List them in the report with the `at` value where each one begins.

### 2.6 Physics and handling

Recommended simulation (choose another only if it passes every check of section 3): simulate each craft in track space, as distance along the centre line `s`, lateral offset `u` and hover height `h`, with heading and velocity relative to the track, and map to world space for rendering. This keeps craft on the road through loops and crests, makes walls, laps, positions, pads, projectiles and AI simple, and cannot fall through the floor. On jump sections the craft goes ballistic and re-attaches on landing.

Target behaviour:

- **Hover.** Craft float about 1.2 m above the surface on a soft spring, pitch and roll with the road, and compress on landings.
- **Thrust.** Reaching top speed takes 5 to 8 s, depending on the craft. Speed is shown in km/h.
- **Steering** alone gives wide, stable arcs at speed. A steering key ramps in and out over about a tenth of a second, so that a tap makes a small correction and a hold makes a full one.
- **Air-brakes** (Q or J left, E or L right) are the heart of the handling. One air-brake swings the nose into the turn and makes the craft bite. At the same speed the turn radius is at least 35% tighter than with steering alone, and holding it costs no more than 10% of speed per second. The craft visibly slides and then grips. Both air-brakes together brake hard.
- **Drift.** Velocity and heading are separate: the craft slides, then lines up again within about a quarter of a second, more slowly for heavy craft.
- **Walls.** Scraping a wall costs speed and a little shield and throws sparks. It never stops a craft dead and never traps it. Scraping alone never destroys a craft: it cannot take the last tenth of the shield.
- **Boost** (Space). A meter that fills with air-brake drifting, with slipstreaming behind another craft, and slowly with time (about 12 s for a full refill with no help). Holding Space spends it: a full meter gives about 25% more speed for 2 s. Boost pads give an instant kick without touching the meter.
- **Contact.** Craft exchange momentum by mass, and both take shield damage scaled by closing speed.
- **Rescue.** A craft that leaves the track, lands outside it, stops for 2 s or drives the wrong way for 3 s is put back on the centre line at speed, with a short penalty.

### 2.7 Camera and speed cues

- A chase camera on a spring behind and above the craft, pulling back as speed rises. Its up vector follows the road, eased, so loops and banked turns stay readable. It never clips the track or the scenery.
- Banking: the camera rolls into turns in proportion to steering and to air-brake input (up to about 12° from steering plus 8° from an air-brake), smoothly.
- The field of view widens with speed and jumps on boost, with easing (for example a vertical field of view of 62° at rest, 80° at top speed and 88° in a boost). It should feel fast without bending the picture so far that the next corner stops being readable a second and a half ahead.
- Shake in proportion to speed, boost, impacts and landings, never so strong that the road becomes unreadable.
- Speed lines or radial motion blur that grow with speed, engine trails, sparks, heat haze on boost, and wind and engine pitch that rise with speed.
- Dynamic lighting: neon borders, pads, boosts, bolts and explosions throw coloured light on the road and on the craft around them (a few pooled lights, or a cheap equivalent that reads the same).
- A second camera (C): cockpit or nose view.
- A reduced-effects toggle (V), which also follows `prefers-reduced-motion`, turns off shake, the FOV jump and blur.
- The speed blur smears anything bright that passes close to the camera into bands along the edges of the screen. Check gates, arches and tunnel ribs on `fx=speed` frames, and see 2.16.

### 2.8 Craft

Three craft that feel different to drive, not just look different. Invent their names and designs.

| Craft | Top speed | Acceleration | Handling | Shield | Collisions |
|---|---|---|---|---|---|
| Glass-cannon speeder | 10 | 7 | 6 | 3 | Light: thrown wide by impacts |
| Balanced interceptor | 7 | 8 | 9 | 6 | Medium |
| Armoured ramming tank | 6 | 5 | 4 | 10 | Heavy: deals double collision damage and is barely deflected |

- Starting conversion: top speed ≈ 150 + 11 × stat in m/s (about 260, 227 and 216 m/s). Shield points = 10 × stat. Handling sets steering rate, grip recovery and air-brake bite. The 1 to 10 stats and their order are fixed. The conversion is the part you tune: adjust its constants until the balance check of 2.14 holds, and give the final numbers in the report. (*Previous build*: it ended at 196 + 6.2 × stat, which is 258, 239 and 233 m/s, with solo laps within 3.9 % of each other.)
- Each craft needs a real way to win. The speeder wins on straights and boosts. The interceptor wins in corners. The tank wins by attrition: it loses almost no speed when hit or scraping, shrugs off the hazards on the shortcut, and punishes anyone it touches.
- The selection screen shows the stat bars, and the choice changes the physics, not only the model.

Craft detail, new in this version. The previous craft were too simple for me, and they were still on my list after being rebuilt from parts:

- **A machine someone built and raced**, not one lofted shape. A hull, a cockpit with a glass canopy and a pilot inside, two or more engines with visible nozzles and an inner glow, wings or fins with control surfaces, hover emitters underneath, bevelled edges, panel lines, vents and wear.
- **Detail where the camera looks.** The player sees the rear and the top of their craft for the whole race. Those are the faces that need the most care.
- **Moving parts.** Control surfaces and air-brake flaps follow the inputs. The engines react to thrust and to boost. The hover emitters react to height and to landings. Damage progresses with the shield (scorch marks, sparks, smoke, panels missing) and resets when the craft is rebuilt.
- **Materials** that respond to light: at least painted metal, bare metal, glass and emissive, all reflecting the sky of your world.
- **Six racers, six liveries.** Every racer has its own livery pattern and racing number, so that I can tell the six apart at 200 m, and not only by hue.
- **Triangles.** *Target*: 8,000 to 25,000 per craft at full detail, with a cheaper level for distant opponents only if you measure a need. (*Previous build*: 300 to 500 at first, then 1,650 to 2,822, in a frame with 500,000 triangles to spare.)
- **Engines.** They face the chase camera for the whole race: 2.16 limits their glow.
- **The hangar.** The selection screen shows the selected craft large, unobstructed and slowly turning, beside its stat bars.

### 2.9 Opponents

Five AI racers that use the same physics and rules as the player. No teleporting, and no hidden speed beyond a mild catch-up of at most 5%, set in the configuration.

- They follow a racing line along the track (the inside of corners, not the centre line), use air-brakes where the curvature demands it, steer onto boost and pickup pads within reach, and boost on straights.
- They race each other and the player: they overtake on the free side, defend, slipstream, ram when heavier, fire when a target is ahead and in range, and raise a shield when threatened.
- Give them five distinct temperaments (for example clean and fast, reckless, rammer, sniper, opportunist) and different skill levels, spread across all three craft types, so the pack spreads and re-forms instead of driving in a line.
- They never get stuck: the rescue rule of 2.6 applies to them too.
- The player starts last on the grid.
- Three difficulty levels, `easy`, `normal` and `hard`, change how well the opponents drive (line precision, reactions, aggression, use of boost), never the rules. On `easy` a first-time player who only steers should reach the podium about half the time; `normal` asks for air-brakes and boost; on `hard` a perfect drive is not enough to win every race. Group 13 of 2.14 measures all three.
- The racing line is measured, not assumed: group 14 of 2.14 checks how far each opponent stays from its line in tight corners. Get it right before you tune the difficulty levels, because fixing it late shifts the whole balance (*previous build*: this is why F1 failed).
- The autopilot and the opponents take the shortcut when it is the faster route for their craft. `route` (2.14) forces the choice for testing.

### 2.10 Combat and pickups

- **Shield.** Every craft has a shield bar. At zero the craft is destroyed in an explosion and rebuilt on the track 2.5 s later with half its shield and 2 s of protection, so that it cannot be destroyed again at once.
- **Pickup pads** grant one item, held until it is used (F or K). The HUD shows the held item. There are exactly two items:
  - Offensive: a plasma bolt that travels along the track (in track space, so it follows curves and loops), hits the first craft in its path, and costs the target shield and speed.
  - Defensive: a shield that blocks all damage for 4 s and repairs 25%.
- Combat adds excitement without stopping the race: no stun or spin longer than a second, and no one-hit kill on a full shield, from a bolt or from a ram.

### 2.11 Race loop and HUD

- **Screens.** A title screen where the player picks a craft and a difficulty with the keyboard (Left and Right for the craft, Up and Down for the difficulty, Enter to start) or with the mouse, each difficulty with one line saying who it is for, and reads clear instructions: both key sets of 2.13 are drawn, and each control lights up while it is held. Then a 3-2-1-GO countdown; the race; and a results screen with final position, total time, best lap, top speed and hits, plus a restart.
- **Race.** 3 laps and 6 craft. Positions are computed from laps and distance. A lap counts only when the checkpoints are passed in order. A wrong-way warning appears when needed.
- **Outcomes.** 1st place is a victory, 2nd and 3rd a podium, and 4th to 6th a defeat, each with its own presentation. A restart resets everything in under a second, without reloading the page: R or Enter on the results screen, R held for half a second during a race, because R sits next to E and F. Escape or P pauses.
- **HUD.** Speed in km/h, lap counter and lap times, position, shield bar, boost meter, held item, a final-lap call-out, a warning when a bolt is closing in from behind, and feedback for hits and pickups. It is readable at full speed and never covers the road ahead. On the first lap of the first race after the page loads, a one-line prompt names the air-brake keys before the first tight corner and the boost key on the first straight.
- **Settings**, new in this version. The title and pause menus hold the settings that are otherwise only keys: glow (2.16), reduced effects, volume and mute, camera and auto-thrust. They take effect at once. Remember them between visits where the browser allows it, and never fail when storage is unavailable. The settings may open as a panel over the title.
- **Legibility**, new in this version. HUD text never sits bare on a bright world: give it a backing panel or a strong shadow. Numbers that grow, such as a four-digit speed, never collide with a gauge. The key legend of the title shows each action inside its own key. Every number on the results screen matches the counters of `RACE_FINISH`, or says how it differs.

### 2.12 Audio

Procedural audio with the Web Audio API only: an engine hum whose pitch and timbre follow speed and thrust, wind that rises with speed, boost, air-brakes, collisions and scrapes, weapon fire and hits, shield, pickups, explosions, countdown beeps and a finish sting. Audio starts after the first user gesture, passes through a limiter so that nothing clips, and M mutes it. Create the audio context inside that gesture and not before, so that the browser logs no autoplay warning. With `autostart=1`, sound starts at the first key press. Optional, once everything else passes: a generative music loop that intensifies on the final lap.

### 2.13 Controls

| Action | Keys |
|---|---|
| Thrust | W or Up |
| Brake | S or Down |
| Steer | A and D, or Left and Right |
| Left and right air-brake | Q and E, or J and L |
| Boost | Space |
| Use the held item | F or K |
| Change camera | C |
| Auto-thrust on or off | T |
| Reduced effects on or off | V |
| Restart | R (held for half a second during a race) |
| Pause | Escape or P |
| Mute | M |

The keys come in two sets, so that one hand steers and the other works the air-brakes: WASD with J, K and L, or the arrow keys with Q, E and F. Steering and the air-brake on the same side are pressed together all race long, and they should not have to share a finger. Shift is left out on purpose: five taps open the Sticky Keys prompt on Windows. P pauses as well as Escape because Escape also leaves fullscreen.

Many keyboards cannot register four keys at once. Auto-thrust (off by default) holds the throttle for the player and takes one key out of every combination, and the lit controls on the title screen show the player whether a combination registers.

Optional, once everything else passes: gamepad support through the standard Gamepad API mapping (left stick steers, A thrusts, the triggers are the air-brakes, X boosts, B uses the item, Start pauses). Report it as `unverified` unless you tested it with a real or a simulated pad.

### 2.14 Test hooks

Automated browser checks can read the DOM and the console but may be unable to run scripts inside the page, and nobody can test a 900 km/h racer by typing. So expose state like this:

- URL parameters: `craft` (`speeder`, `interceptor`, `tank`; default `interceptor`), `autostart=1` (skip the title screen and the countdown), `autopilot=1` (an AI at full skill drives the player's craft, so a whole race runs with no input), `speed` (simulation speed multiplier, 1 to 8), `laps` (1 to 3), `seed` (default 1), `ai` (`easy`, `normal`, `hard`; default `normal`), `at` (0 to 1: place the player at this fraction of the lap, with the opponents in grid formation ahead of it), `freeze=1` (hold the simulation still but keep drawing), `fx` (`speed`, `boost`, `airbrake`, `hit`: draw the frame as if this were happening, for inspection; `speed` means travelling at top speed), `cam` (`chase`, `cockpit`, `flyby`; `flyby` hides the title screen and the HUD and tours the whole circuit), `reduce=1` (reduced effects on), `debug=1`, `selftest=1`, `mute=1`.
- New URL parameters in this version: `glow` (0 to 1: the Glow setting of 2.16), `hud=0` (hide every overlay, so that a screenshot can be measured), `showroom` (`front`, `side`, `rear` or `lineup`: hide the title screen and the HUD and show the craft given by `craft`, held still, from the front three-quarter, the side or the rear three-quarter; `lineup` shows the six racers of the race side by side, 200 m from the camera), `damage` (0 to 1, with `showroom`: draw the craft with that share of its shield gone), and `route` (`short` or `long`: force the shortcut choice of the autopilot).
- `debug=1` shows a DOM readout: average fps and worst frame time, draw calls and triangles (summed over the whole frame, every post-processing pass included), render scale, speed, lap, position, shield, boost, the current value of each speed cue of B1, the controls held, and the state of each opponent. In this version it also shows the glow level.
- Console lines: `READY {"stack":"…","trackLength":0,"boostPads":0,"pickupPads":0}`, `RACE_START`, `LAP {"lap":1,"time":0}`, and `RACE_FINISH {"position":1,"time":0,"bestLap":0,"events":{"overtakes":0,"rams":0,"shots":0,"hits":0,"shields":0,"destroyed":0,"rescues":0}}`, all with the real values. The events are counted over all six craft.
- `selftest=1` runs the checks below inside the page, without rendering, by stepping the same simulation code the game runs. For each group it logs what it measured, as `SELFTEST_GROUP {"group":3,"ok":true,"measured":{}}`, and at the end `SELFTEST {"passed":0,"failed":0,"failures":[]}`, all with the real results. It shows the same summary in the DOM:
  1. Track: the circuit closes, consecutive frames never snap, length and width are within range, there are at least 8 boost pads and 8 pickup pads, and every required feature of 2.5 exists as a tagged section.
  2. Craft: the three rows of 2.8 hold in the physics: measured top speed, time to top speed and shield points follow the conversion you settled on and keep the order of the stats, and collision damage keeps its order.
  3. Air-brake: at a fixed speed the turn radius is at least 35% tighter with an air-brake than without, and the speed loss is at most 10% per second.
  4. Boost: spending the meter and crossing a boost pad both raise speed, and drifting refills the meter.
  5. Laps: a full lap counts once, and driving backwards over the line or skipping a checkpoint does not count. A lap through the shortcut counts once, and progress does not jump where the branch leaves or rejoins.
  6. Rescue: a craft placed off the track, stopped or reversed is put back.
  7. Items: a bolt follows a curved section and damages the first craft in its path, the shield blocks it, a craft at zero shield is destroyed and rebuilt with its 2 s of protection, scraping alone cannot destroy a craft, and no hit takes control away for more than 1 s.
  8. Opponents: a simulated 3-lap race with six AI craft finishes, nobody is stuck for more than 3 s, and the final positions agree with the distance covered. With the default seed that race contains at least one overtake, one ram, one bolt hit and one shield use.
  9. Balance: the same AI driving each craft alone laps within 6% of the others. Over 12 seeded races between six equal-skill AI craft, two of each type, with the grid slots rotated, each craft type wins at least once.
  10. Race states: title, countdown, race, results and restart, and after a restart everything is back to its initial state.
  11. Determinism: the same seed gives the same result twice.
  12. Camera: over an autopilot lap the chase camera never goes below the road surface, and its up vector never turns more than 10° between two frames at 60 fps.
  13. Difficulty: over 8 seeded races on `easy`, a novice driver (steering only, no air-brakes, no boost, reacting 0.3 s late) finishes in the top three at least four times. Over 8 seeded races on `normal`, the same novice reaches the top three at most twice and the autopilot wins at least four. Over 8 seeded races on `hard`, the autopilot wins fewer than four.
  14. Racing line and route (new in this version): over a solo lap by the AI in each craft, at the apex of every corner with a radius under 300 m the craft is closer to the inside edge than to the centre line, and through those corners its mean lateral distance from its racing line is under 2 m. With `route` unset, the autopilot chooses for each craft type the route that gives that craft the faster solo lap, and `route=short` and `route=long` both override it. Both tests are new and no build has met them yet (*previous build*: 4 to 8 m from its line, and only 2 to 5 m from the centre line on a road 28 m wide). If yours cannot, do not loosen them: the working protocol says how to report a check you think is wrong.

Rules for every group, new in this version. They change no threshold:

- No tolerance may let an order or a rule be broken. If two values are equal by design, say so and check the equality explicitly.
- Every check exercises the behaviour it names. For example, test the shield's repair starting from a damaged shield, not from a full one.
- Equal-skill racers run the same driver code and the same route rule.
- The novice of group 13 is a real novice: clearly less skilled than any opponent of any level.
- Every measured value names its unit.

### 2.15 World detail

New in this version. The world behind the track fills most of the screen, and in the previous build it was the plainest part of the picture (`<previous_build>`).

- **All three depths carry detail.**
  - Near, within about 100 m of the road: something structural passes every 20 to 40 m, varied by sector, and it shows how the road stands or hangs in your world (*target*; *previous build*: a pylon every 48 m and nothing else).
  - Middle distance: one named landmark per sector, at least eight around the lap, each recognisable in a screenshot without the HUD.
  - Far: silhouettes with variety, and a sky and a ground, or whatever your world has in their place, with relief, depth and movement. A flat pattern on a plane is not enough wherever the camera can look straight at it: check the views up and down from the vertical section, the drop and the jump.
- **Variety.** No single shape repeats so often that the eye catches it. Build several families of the large forms and of the small ones, and mix them differently in each sector.
- **Sectors.** Each sector has its own mood within one palette: its landmark, its dressing and its light. A different neon colour is not a different sector.
- **Life.** Something moves in the world besides the racers.
- **Road surface.** The road has material detail: panels, seams, wear, decals and sector markings, not a flat colour.
- **Out of the way.** Nothing hides the road a second and a half ahead. Nothing intersects the road, the jump arc, the shortcut or the path of the camera. Check clearances in code when you place scenery, not by eye (*previous build*: a set piece ended up crossing the road).
- **Dark and calm near the road.** Detail must not mean more light near the road (2.16).
- **Affordable.** Use instancing and levels of detail. The budgets of 2.4 hold, and geometry is the cheap part.

### 2.16 Light and glare

New in this version. The neon guides the eye and must never dazzle: glare was my first complaint about the previous build.

- **Road edges** are thin, sharp lines, about 0.2 to 0.5 m wide, on a dark curb. They are not wide glowing strips.
- **Barriers** are faint, translucent fields. A barrier beside the camera is darker than the road markings, never a glowing sheet.
- **Bloom.** Only engines, boost flames, bolts, explosions and a sun bloom. Set the bloom threshold above the brightest road element at the default glow.
- **Near the camera.** Emitters on gates, pylons, arches and tunnel ribs fade as they approach the camera, because the speed blur smears anything bright there (2.7). Give every emitter a dark base colour: on a white base it still reads as a lit panel when its emission is off.
- **Engines.** The player's engines face the chase camera for the whole race. Keep their glowing area small, and their brightness at rest below the bloom threshold.
- **No strobing.** Nothing flashes more than three times a second, and no flash fills the screen at full brightness.
- **A Glow setting** from 0 to 100 %, in the title and pause menus and as `glow=0..1` in the URL. It scales every emissive element on and around the road, and the bloom with them. At 0 nothing on the road looks lit. The default meets the limits below, and reduced effects lowers it further.
- **Measured limits**, at the default glow and with `hud=0`, on four frames: the `fx=speed` and `fx=boost` frames of the evidence set, the grid, and a frame at top speed just before the nearest gate, arch or tunnel mouth.
  - At most 1 % of the pixels are above 90 % luminance, and at most 0.2 % are above 95 %.
  - Method: luminance is 0.2126 R + 0.7152 G + 0.0722 B of the 8-bit values of a 1600×900 screenshot, divided by 255. The picture keeps moving under `freeze=1`, so each figure is the mean of three captures: give the range as well.
  - Capture the same frames at `glow=0`. The difference is what the road lights add. The limits apply to the whole picture, so a sky, a sun or engines that break them at `glow=0` are too bright as well: the twin tells you which of the two to fix.
- **Where the limits come from** (*previous build*, measured this way). Its first version, the one I found tiring, had 2.5 to 13 % of the pixels above 90 % luminance on those frames, and 0.3 to 1.2 % above 95 %. After it was toned down it had 0.3 to 0.8 % and at most 0.1 %. I have not judged the toned-down version yet, so treat the limits as the least you must do.

## 3. Acceptance checklist

This list defines "done". It is also the scorecard used to compare builds.

Most items can be settled by something you can measure or see: a `SELFTEST_GROUP` line, a console line, the debug readout or a screenshot. A few depend on a person at the keyboard: how the speed, the boost and the air-brakes feel (B1, B2, C2), whether the world impresses, combat keeps the flow and the surprise improves the race (D1, G3, J1), how everything sounds (I1), and whether the world, the light and the craft look right to me (D5, D6, E3). For those, verify the part that can be measured, report the rest as `unverified`, and tell me in the report what to try so that I can judge it.

**A. Runs clean**

- A1. Opens from disk and from a static server with zero console errors and zero console warnings. Messages that the browser or the GPU driver writes on its own under software rendering (for example `GL Driver Message … GPU stall due to ReadPixels`) do not count: list them once in the report. Do not silence or filter the console to get there, because I need to see what the page really logs.
- A2. `selftest=1` reports `"failed":0` across the 14 groups of 2.14.
- A3. Holds 60 fps at 1920×1080 on a laptop GPU through a whole race. Report the average and the worst frame. If your test browser renders in software, say so, report A3 as `unverified`, and do not lower quality to chase the number.
- A4. The budgets of 2.4 are respected: draw calls, triangles, no allocation inside the frame loop.
- A5. One file, no external assets, no placeholders. Resize works, and the game pauses when the tab is hidden.

**B. Speed and feel**

- B1. Speed is felt: at top speed at least five cues are active at once (field of view, camera pull-back, shake, speed lines or blur, streaking scenery, wind and engine pitch).
- B2. Boost is an event: the field of view jumps, the trail flares, the sound hits, and the craft visibly surges.
- B3. The camera banks with steering and air-brakes, stays stable through the vertical section, and never clips.
- B4. The reduced-effects toggle works.

**C. Handling**

- C1. Controls respond within one frame, the page never scrolls, and every input of 2.13 works in both key sets.
- C2. Air-brakes allow sharp cornering with little loss of speed, and feel like a drift that bites.
- C3. Craft hover and follow the road through drops, crests, the vertical section and the jump, and never fall through or get trapped.
- C4. Walls scrape without stopping the craft, and rescue works.

**D. Track and world**

- D1. The setting is original, named and unusual, and it reads as enormous and dangerous. It is not a city, a plain starfield or a grid.
- D2. Every required feature of 2.5 is on the track, with at least three signature moments.
- D3. Neon borders, boost pads and pickup pads are present and readable at speed.
- D4. The road never twists or snaps, and the scenery gives parallax at three depths.
- D5. New: the world carries real detail at all three depths, with one landmark per sector, variety and life (2.15).
- D6. New: nothing on or near the road dazzles. The measured limits of 2.16 hold at the default glow, and the Glow setting works from 0 to 100 %.

**E. Craft**

- E1. Three craft with the stats of 2.8, visibly different designs and different physics.
- E2. Each craft can win a race in capable hands (group 9 of the self-test is the measurable part).
- E3. New: each craft is a detailed machine as 2.8 describes, with a pilot, moving parts, materials that respond to light and visible damage, and the six racers can be told apart at 200 m by livery and number.

**F. Opponents**

- F1. Five AI racers complete the race on a racing line, and use pads, boost and air-brakes.
- F2. They fight: overtakes, rams, shots and shields all happen during a race, and the order changes (the `events` of `RACE_FINISH` show it).
- F3. They never get stuck, and they obey the same rules as the player.
- F4. The three difficulty levels are really different: group 13 of the self-test holds.
- F5. New: the opponents hold their racing line in tight corners and choose the faster route: group 14 of the self-test holds.

**G. Combat**

- G1. The bolt follows the track and hits, the shield blocks and repairs, and the HUD shows the held item.
- G2. Destruction and rebuilding work for the player and for the AI.
- G3. Combat never interrupts the flow of the race.

**H. Race loop**

- H1. Title with craft and difficulty selection, countdown, three laps, results and restart all work, and a restart resets everything in under a second.
- H2. Laps and positions are always right, including after a rescue and through the shortcut.
- H3. The HUD shows speed, lap, position, shield, boost and held item, and stays readable at speed.
- H4. With `autopilot=1&autostart=1` a race completes and logs `RACE_FINISH`.
- H5. New: the settings of 2.11 are in the title and pause menus and take effect at once, and the selection screen shows the selected craft large and unobstructed.

**I. Audio**

- I1. Engine, wind, boost, air-brake, collision, weapon, shield, pickup, explosion, countdown and finish sounds are all present and procedural. Nothing clips, and mute works.

**J. Surprise**

- J1. The game contains at least one mechanic, track element or presentation idea that this brief did not ask for and that makes the race better.

## 4. Milestones

Work in this order. Each milestone has a gate. Verify the gate in a real browser before starting the next one. Write each self-test group in the milestone that builds what it checks, and at every gate re-run everything that already exists (the self-test, the autopilot race once there is one, the earlier screenshots), so that a later milestone cannot quietly break an earlier one.

| # | Milestone | Gate |
|---|---|---|
| M0 | Stack choice, page, renderer, fixed-step loop, test hooks | A1 |
| M1 | Track: spline, frames, surface, borders, fly-by camera | D4. Do not continue until the road is free of twists |
| M2 | One craft: hover, handling, air-brakes, chase camera, speed cues | B1, B3, C1 to C4. Do not continue until the `fx=speed` frame looks fast and the readout shows the cues of B1 |
| M3 | Race loop: checkpoints, laps, countdown, HUD, results, restart | H1, H2, H3 |
| M4 | Opponents | F1, F3, H4 |
| M5 | Three craft, boost meter, pads, items, shields, destruction | E1, E2, G1 to G3, F2, F4, B2 |
| M6 | World, effects, audio, screens, performance, the surprise | D1, D2, D3, I1, J1, A3, A4, A5, B4 |
| M7 | Full pass over section 3, then the report | every item |

The new items join these gates: F5 at M4, E3 at M5, and D5, D6 and H5 at M6. From M1 on, at every gate, measure the frame time as the working protocol says and take the glare measurements of 2.16, and log both in `PROGRESS.md`. A road that dazzles or drops frames at M1 will still do so at M6.

## 5. Evidence set

Capture these at 1600×900 as the final evidence. They are the same for every build, so results can be compared side by side. Save them as `evidence/NN-name.png` in the order below, and save the console output of items 1 and 8 as text files next to them.

1. `?selftest=1&debug=1`
2. The title and craft selection screen (no parameters)
3. `?autostart=1&craft=interceptor&at=0&freeze=1&mute=1` (the grid)
4. Your three signature moments, plus the vertical transition if it is not one of them: `?autostart=1&at=X&freeze=1&mute=1`, with the values of X listed in the report (three or four screenshots)
5. `?autostart=1&at=0.1&freeze=1&fx=speed&mute=1`, and the same with `fx=boost`, `fx=airbrake` and `fx=hit` (four screenshots)
6. `?autostart=1&cam=cockpit&at=0.3&freeze=1&mute=1`
7. `?cam=flyby&mute=1` (the whole circuit in its world)
8. `?autostart=1&autopilot=1&speed=4&mute=1`: wait for the console line `RACE_FINISH`, then capture the results screen
9. `?autostart=1&autopilot=1&craft=tank&debug=1&mute=1` when the race clock passes 20 s (the HUD and the debug readout during a race)

New in this version, numbered from 10:

10. Reduced effects: `?autostart=1&at=0.1&freeze=1&fx=speed&reduce=1&debug=1&mute=1`, and the `fx=hit` frame with `prefers-reduced-motion` emulated
11. Glare: the four frames of 2.16 with `hud=0`, each at the default glow and at `glow=0`, and a text file with the measured percentages
12. Craft: `showroom=front`, `showroom=side` and `showroom=rear` for each of the three craft, one craft with `damage=0.5` and with `damage=0.9`, and `showroom=lineup`
13. World: one frozen frame per sector, `?autostart=1&at=X&freeze=1&mute=1`, with the values of X listed in the report, and frames from the vertical section, the drop and the jump that show what lies above and below the road
14. The surprise, as it happens
15. A boost pad and a pickup pad at top speed (`fx=speed`)
16. The text output of the performance runs, and of a sound check: which sounds played, the peak level after the limiter, and mute

</specification>

<working_protocol>
**Verify in a real browser.** A 3D game that passes its logic tests can still render a blank or broken picture, so screenshots are part of the work. After every milestone, serve the folder (for example `python3 -m http.server 4173`), load the page with the URL parameters of 2.14, read the console, capture screenshots, and look at them yourself against that milestone's gate. Use whatever browser tooling you have: a connected browser, Playwright, or headless Chrome from the shell (software WebGL flags such as `--use-angle=swiftshader --enable-unsafe-swiftshader` are enough for screenshots). Do not try to drive in real time: use `autopilot=1`, `at`, `freeze=1`, `fx` and the console lines. Scripted key presses are fine for checking that each control of 2.13 changes what the debug readout shows. If you truly cannot run a browser, say so plainly and mark the visual items as unverified instead of passing.

**Make verification one command.** If you can script the browser, write the verification as a single script at M0 and extend it at every milestone: it serves the folder, opens each URL, collects the console, fails on errors and saves the screenshots. Software rendering is slow, a few frames per second, and that says nothing about A3. If a run seems stuck, check that the tab is visible and not throttled before you debug the game.

**Look, do not glance.** For every screenshot, note in one line what is actually in it and the worst defect you can see. A black or single-colour frame, a missing craft, a camera inside geometry, a road that disappears a few metres ahead, and HUD text that overlaps or is cut off are failures, not style choices.

**Treat the self-tests as checks, not as the target.** `?selftest=1` is this project's test suite. When a check fails, fix the cause. Do not delete or loosen a check, and do not special-case the simulation for a check or for the autopilot, because that would hide a real defect. If a check seems wrong, or cannot hold together with another requirement, do not bend the game or the check to hide it: report the item as failing, with your measurements and the threshold you think is right.

**Measure performance the way the game is played.** A3 is measured in a visible window at 1920×1080, over a whole three-lap race started the way a player starts it: title screen, Enter, countdown, race. Headless and software-rendered timings do not count. One run proves nothing: the last four runs of the previous build, of four nearly identical versions, ranged from 58.8 to 59.3 fps on average and from 34 to 67 ms in the worst frame. Take at least three runs of the final build and report the range of each figure: average frame time, worst frame, share of frames over 20 ms, and render scale.

**Report numbers from the final build.** Regenerating the evidence overwrites it. After your last change to the code, regenerate all of it, then re-read from the files every figure you quote. For readouts that depend on timing, give a range or name the file.

**Judge light and detail at speed and up close.** A frozen frame at rest hides what the speed blur does to bright things, so judge the road lights on `fx=speed` frames. In most frames a craft is about 200 pixels wide, so crop and enlarge before you judge its detail.

**Build one file you would be happy to maintain.** The code is yours from the first line, and its design is up to you. When a later milestone shows that an earlier system has the wrong shape, reshape that system and re-run its checks instead of patching around it. Change the file with targeted edits. Do not regenerate the whole file from memory: a file this size loses sections that way. After each batch of edits, reload the page and read the console before you go on.

**Track state on disk.** Keep `PROGRESS.md` (milestone status, decisions taken, known gaps) and `checks.json` (one entry per checklist id with `not_started`, `failing`, `passing` or `unverified`, plus the evidence). If git is available, commit at each milestone gate. If your context is compacted or you resume in a new session, start by reading this brief, `PROGRESS.md` and `checks.json`, then load the page once before you change anything. These files carry the state, so do not wind the work down on account of context limits.

**Decide, and record it.** Where the specification is silent on mechanics, choose the simplest option that serves the priorities in 2.3. Where it is silent on art, be bold. Record both kinds of decision in `PROGRESS.md`. Do not add gameplay systems that the specification does not ask for, beyond the surprise of J1.

**Work alone, then get a second pair of eyes.** Everything lives in one file and each milestone builds on the one before, so build it yourself: parallel agents would only collide. A subagent is worth its cost in one place, as a verifier with a fresh context, after M2, after M5 and again before the final report. Give it sections 3 and 5 of this brief, the URL and the evidence folder, but not your own conclusions, and ask it to report what it observes item by item. Fix what it finds. If you cannot start one, do the same pass yourself after re-reading section 3.

**Keep going until it is finished.** Do not pause for plan approval or between milestones, and do not end a turn with a list of remaining work or an offer to continue: do the next part. Work through ordinary obstacles (an error, a timeout, a failing tool) by diagnosing them and trying another route. Stop only for a real blocker that needs me, such as a permission you cannot obtain. A contradiction in this brief is not one: take the reading that best serves the priorities of 2.3, record it in `PROGRESS.md`, and flag it at the top of the report.

**Clean up.** Before the final report, remove scratch scripts and temporary files. Keep the evidence set and the verification script.
</working_protocol>

<lessons>
What the previous build learned the hard way, beyond what the sections above already say. None of it tells you how to write your code. It tells you where the time went.

- **Dynamic resolution.** A start-up calibration built on `gl.finish()` measured nothing in Chrome. Start at scale 1 and let the frame times decide.
- **First-use hitches.** A shader that first draws in the middle of a race (the first hazard, the first shield, the first explosion) hitches unless it has drawn once before the countdown.
- **Boxed numbers.** The simulation kept its state in objects, and the engine allocated a heap number on many calls that it did not inline. `Math.hypot` and loose numbers passed to `gl.uniform*f` did the same on every frame.
- **Self-test in the browser.** The same simulation code gave different race winners in Node and in the browser. The browser run is the evidence.
- **Walls.** With wall friction that depended on speed alone, a driver who leaned on the wall through a corner was faster than one who braked for it. Friction that grows with how hard the wall has to push fixed that, and group 13 depends on it.
- **Inspection frames.** The `fx` and `showroom` frames draw a synthetic state. Whatever animates on a craft (flaps, air-brakes, engine glow, damage) has to read the state the renderer draws from, or the evidence shows a craft that does not move.
- **Screenshots that show the moment.** Choose `at` values that show each signature moment clearly: the drop below the camera, the gap ahead, the loop rising. A frame from inside a tunnel or from just past a crest proves nothing.
- **Evidence size.** Film grain made each screenshot about 2 MB. Keep the PNGs out of git, and commit the code, the verification script and the documents.
</lessons>

<definition_of_done>
You are done when all of this is true. If a point cannot be made true after real attempts, the report says which one, what you tried and why:

1. Every item of the acceptance checklist in section 3 is verified in a browser, or is listed in the report as failing or `unverified`, with the reason.
2. `index.html?selftest=1` logs `SELFTEST` with `"failed":0`.
3. `index.html?autostart=1&autopilot=1&speed=4&mute=1` runs a whole race and logs `RACE_FINISH`.
4. The console shows zero errors and zero warnings of the game's own (see A1) on the title screen, during a race and on the results screen.
5. From the title screen, each of the three craft starts a race.
6. The evidence set of section 5 exists, and you have looked at each screenshot.
7. The delivered `index.html` is the file you tested, with the pinned CDN URL in it.
8. The measurements of 2.4 and 2.16 are in the report, with their method: three performance runs, the cost of each pass, the allocation rate and the glare percentages.
</definition_of_done>

<final_report>
Finish with a report in Spanish, written for someone who did not watch the run, and save it as `INFORME.md` too. Lead with the result. Then give the concept (world, track, craft and your surprise), the graphics stack you chose and why, a table of every checklist item with pass, fail or unverified and the evidence for it, the three signature moments with their `at` values, the final numbers of each craft (top speed, time to top speed, shield points, solo lap time), one line per screenshot saying what it shows, deviations and why, known gaps, and how to open and play the game.

Add a comparison with the previous build, using the figures of `<previous_build>`, 2.4 and 2.16: glare, the detail of the craft (triangles, parts, liveries), the detail of the world (structures near the road per sector, landmarks), and the numbers of A3, A4 and F5. Say which browsers you tested and which you did not.

A `pass` needs evidence you produced in this session: a console line, a measured number or a screenshot you looked at. Without that the item is `unverified`. If a test failed, say so and show its output.

End with a two-minute play test for me: what to press and in which order, and what I should notice if the handling, the boost and the sound are right. Then tell me what to look at to judge the world, the lights and the craft.
</final_report>
