<context>
You are building Florisuga Mechanica, an interactive Three.js anatomical study of a mechanical hummingbird, delivered as one self-contained `index.html`.

This is one side of a head-to-head comparison between coding agents. Another model receives the same specification, and the two results are judged on three things: the acceptance checklist in section 3, how the piece looks in a five-second screen recording, and whether the mechanisms are true to how a hummingbird really works. Visual craft and real verification therefore matter more than speed.

This is meant to be a showpiece. Go well beyond a basic implementation: build every mechanism and interaction the specification describes, and put real effort into how it looks and moves.

This is the third build, and it starts from nothing. No code, screenshots or notes from earlier builds are available, and you should not look for them: what those builds learned is written into this brief, in notes that begin "In the first build" or "In the second build". Treat those notes as measurements to build on.

The second build met the checklist it was given. The person it was made for then asked for three things. They are requirements here, they change the design in many places, and the checklist marks them (new) or (changed):

1. **The feathers cover the whole hummingbird.** The second build left porcelain showing through cutaway windows in the plumage, at the shoulders and wrists, and between rows of plates on the neck.
2. **Every part can be seen, and the bird comes apart properly.** The second build had ten systems that moved apart as ten blocks, a plumage that could not be taken apart, and a selection that left everything else half visible behind a pattern of dots. Now every part belongs to a named tree; any part or group can be shown while the rest turns transparent; the exploded view goes down to single parts; and the plumage comes apart in feather groups, not feather by feather.
3. **The backdrop comes in other colours.**
</context>

<how_we_communicate>
Write to me in Spanish (questions, progress notes, the final report). Code, comments, UI text and in-scene labels are in English.
</how_we_communicate>

<environment>
- If you have a filesystem and a shell (for example Claude Code), work in the current directory and create `index.html` at its root.
- If you are in a chat-style environment without access to my folder, the deliverable is the `index.html` file itself: I will download it and open it locally in Chrome. Preview or publish it as well only if it loads unchanged there.
- If your environment cannot reach the CDN, install the same Three.js version from npm and test against that local copy, but keep the pinned CDN URLs in the delivered file.
- Reference images may be attached to this message or stored in `refs/`. Look at them before you model anything.
- If this brief is a file in the workspace, it is the source of truth: re-read the relevant section at the start of each milestone. If you received it only as a chat message and you have a filesystem, save it verbatim as `BRIEF.md` first.
- Keep scratch tooling (screenshot and measurement scripts, their dependencies, their output) in a single folder, either git-ignored inside the project or the temporary folder your environment provides, and never write anywhere else on the disk.
</environment>

<specification>

## 2. Specification

### 2.1 What this is

Florisuga Mechanica is an interactive Three.js anatomical study of a mechanical hummingbird. It is not a robot shaped like a hummingbird. Every biological structure of the real animal is translated into a functional mechanism, and its three signature abilities (colour that is built from stacked mirrors inside its feathers and shows only at the right angle, a forked tongue that pumps nectar fifteen times a second, a wing that unfolds from a narrow blade and beats 28 times a second, lifting the bird off its perch) are each rebuilt as a machine that really works on screen.

Materials: ivory porcelain for the carrier shell, polished titanium for the skeleton and the feather shafts, brushed titanium for frames and actuator bodies, rose gold for joints, pivots and bezels, brass for gear trains, cams and tags, black enamel for the bill, the claws and the perch, smoked sapphire glass for optics, jewel bearings and the nectar line, etched photonic glass for every feather (the only source of colour), amber glass for the heart.

Mood: a lost scientific instrument from an impossible museum. Compact, exact, restless, fearless: still as a jewel on its perch and airborne a tenth of a second later. It should feel like a collaboration between a natural-history museum, a Swiss watchmaker, a thin-film optics laboratory and a luxury scientific-instrument maker. First reaction: "That's beautiful." Second reaction: "Wait… that's actually how a hummingbird works." Any five seconds of screen recording, from any angle, should be worth posting.

### 2.2 Priorities

When time, performance or complexity force a trade-off, protect these in order:

1. It reads as a hummingbird: silhouette, proportions, posture, and feathers over the whole animal with no shell showing (2.6).
2. It runs clean: no console errors or warnings, smooth frame rate.
3. Every part can be reached: the part tree, isolation with the rest transparent, separation down to single parts (2.16).
4. The three signature mechanisms work and are truthful.
5. The five modes work end to end, and the backdrop can be changed (2.4).
6. Macro-scale detail.

Cut from the bottom. Never ship a stub: if something is not finished, leave it out of the scene and the HUD and list it in the report. Full plumage, the part tree with its isolation and separation, and the choice of backdrop are what the second build was sent back for: they are not candidates for cutting, and nothing below them in this list ships before they are verified.

### 2.3 Deliverable and technical constraints

- One self-contained `index.html` (inline CSS and one inline `<script type="module">`). It must run when opened directly from disk and when served by a static server. You may develop in separate source files and generate `index.html` with a small build script, as long as the delivered file is self-contained and the sources and the script stay in the repository.
- Three.js r187 through an import map, pinned exactly:
  `"three": "https://cdn.jsdelivr.net/npm/three@0.187.0/build/three.module.js"` and `"three/addons/": "https://cdn.jsdelivr.net/npm/three@0.187.0/examples/jsm/"`.
- No other libraries. No external models, textures, fonts or HDR files. All geometry is procedural and all textures are generated on canvas.
- `WebGLRenderer` (WebGL 2), not WebGPU, so the post-processing addons below apply as they are.
- Use the API of this exact version, not memory. A deprecation warning counts as a console warning. Found in the first build on r187: use `iridescenceThicknessMinimum` and `iridescenceThicknessMaximum` (not `iridescenceThicknessRange`), `THREE.Timer` (not `THREE.Clock`), and `PCFShadowMap` with a shadow radius (not `PCFSoftShadowMap`). The alternatives in brackets are deprecated. When unsure, read the r187 documentation or source.
- `MeshPhysicalMaterial` for every visible surface of the animal.
- Performance budget: 60 fps target at 1920×1080 on Intel UHD integrated graphics, the laptop that judged the first build (say in the report which GPU you actually measured on). Pixel ratio capped at 2. At most 300 draw calls and 1.5 million triangles in Museum mode. Repeated parts are instanced (covering elements, gear teeth, fasteners, and anything else that appears more than a few dozen times). Transmission on at most 6 hero meshes (lens elements and the glass of the heart, for example). No geometry or object allocation inside the frame loop.
- Quality governor: if the average frame time stays above 20 ms for 2 s, step quality down in this order instead of dropping frames: ambient occlusion off, pixel ratio 1.5, pixel ratio 1, then transmissive glass replaced by equivalent plain transparent glass. Before the last step, the wing exposure samples of 2.9 drop from 24 to 16. Then one last step is allowed, pixel ratio 0.75, and nothing lower: below that the feather barbs and the wing blur turn to mush. If 0.75 still misses the target, stay there and report the measured frame rate.
- What the first build measured, on Intel UHD integrated graphics at 1920×1080: 17 to 19 fps at full quality, about 29 fps after every governor step, 60 fps at pixel ratio 0.5. It was bound by fill rate, not by draw calls or script time. So measure on the target GPU from M0 and make every full-screen pass earn its place. Treat the transmission pre-pass as the most expensive feature in the scene: it draws the opaque scene again, and keeping instanced sets out of it removed about 1.2 million triangles per frame. It also shows only opaque objects through glass, so a transmissive part placed behind another one will not be seen.
- What the second build measured, on Intel UHD integrated graphics through ANGLE on Direct3D 11, in a headed Chrome window with a 1920×1024 drawing buffer and vsync off: 67 to 77 fps in Museum at full quality (dropping to about 35 for a moment during a sally), 62 fps through the flight cycle at real time, 58 fps in the worst frozen slow-motion frame, 70 to 75 fps in Anatomy and Exploded; 127 to 203 draw calls; 609,000 triangles perched and 1.43 million at the worst moment of the event. The macro presets were the exception: 23 fps at `cam=macro-plumage` at full quality, 39 fps with ambient occlusion and transmission switched off, about 35 fps after the governor had stepped down four levels. When the animal fills the frame, ambient occlusion alone cost about 16 ms and the iridescent plates most of the rest. So measure the three macro presets at every gate, not only the Museum default, and budget every full-screen pass for the frame the animal fills. A3 now sets a floor there.
- Found in the second build on r187, under ANGLE and Direct3D 11:
  - A program can use at most 16 vertex attributes. The instanced plates already used all 16, a seventeenth failed to link, and a new flag had to be packed into an attribute that already existed. Count attributes before you design the instancing.
  - The stock FXAA shader logs HLSL warnings (X3595, X4000), and three.js reports them as console warnings. Fetching with an explicit level of detail and returning once removed them.
  - `GTAOPass` on its depth-only path rebuilds the normal again for every tap of its denoiser, about 176 fetches per pixel: 50 fps that way, 124 fps once the normals were reconstructed once per pixel in a small pre-pass. Ambient occlusion also ran at half resolution and only inside a scissor rectangle around the animal.
  - Compile every material variant before the first visible frame, against the render target it will be drawn into, meshes that start hidden included; otherwise the first take-off stalls on shader compiles. Even then three.js parses a program's uniforms the first time the program is used, which a heap profile shows as a one-off allocation.
  - A transmissive mesh anywhere in view makes three.js draw the opaque scene a second time. Keeping the glass of the heart and the crop as plain transparent glass until the camera came within about 1.3 BU of the thorax took Museum from 58 to 71 fps.
- Fully responsive, designed first for 1920×1080. Handles resize, pauses when the tab is hidden, and shows a readable message if WebGL 2 is unavailable.
- A minimal, elegant loading state while the procedural build runs.
- An inline SVG favicon as a data URI, so a static server never logs a 404.

### 2.4 Rendering and lighting

- A museum photography studio. A seamless cyclorama backdrop whose colour can be changed. The default, `studio`, is a neutral dark warm grey. Four more are always one click away: `charcoal` (near black), `ivory` (a light warm white), `slate` (a muted blue-grey) and `moss` (a deep green); and `bg` also accepts any hex colour. A backdrop sets the colour of the wall, a slightly darker floor, and the colour the vignette falls toward. A soft raking key light that moves slowly, so highlights travel across metal, glass and the carrier shell and the colour of the covering breathes. A soft fill, a rim light, and soft contact shadows on the support and the backdrop, on every backdrop (on `charcoal` they may be faint).
- The backdrop does not light the animal. Reflections and image-based lighting come from the studio environment of the next point, which is the same whatever the backdrop, so the plumage, the porcelain and the calibration strip of 2.7 measure the same on all of them (self-test). What does follow the backdrop is the HUD: its ink switches between a light set and a dark set, so that text keeps a contrast ratio of at least 4.5 against what is behind it.
- Image-based lighting is required for metal and glass to read. Build a small procedural studio environment (softbox panels) and convert it with `PMREMGenerator`.
- Post-processing, restrained: scene render, subtle ambient occlusion (`GTAOPass`), bloom on emissive components only, `OutputPass`, then SMAA or FXAA, plus an extremely faint vignette. No chromatic aberration, no film grain, no lens flares. Bloom must be truly selective: the one emissive component (2.11) blooms, and specular highlights on metal and on the covering do not. The chain may be wired by hand instead of through `EffectComposer` when that saves full-screen passes. In the first build, ambient occlusion from depth only at half resolution was enough, and bloom was made selective by rendering the emissive layer into its own depth-tested mask.
- Tone mapping and exposure chosen so that porcelain reads as ivory and the white belly and tail feathers read as clean white beside it, neither grey nor blown out, on every backdrop. The first build settled on `NeutralToneMapping`.
- Material character: ivory porcelain, glazed, with a soft clearcoat, for every shell panel; polished titanium, mirror-bright, for bones, feather shafts and push-rods; brushed titanium, satin with a visible grain direction, for frames, the keel plate and actuator bodies; rose gold, warm and polished, for every joint, pivot, bezel and window frame; brass, lightly brushed, for gear trains, cams, racks and engraved tags; black enamel, deep gloss, for the bill, the claws and the perch; smoked sapphire glass, clear with a cool grey tint, for lens elements, jewel bearings, the tongue tubes and the nectar line; etched photonic glass, with fine barb lines in its surface, for every feather plate and vane; amber glass, thick and slightly cloudy, for the four chambers of the heart. Tiny bevels, machined edges, screw heads, jewel bearings, seams, engraved measurement marks.
- Not steampunk. No random gears: every gear belongs to a named gear train with a driver and a load, meshing gears counter-rotate, and speeds follow tooth counts.

### 2.5 Anatomy: proportions and silhouette

Reference species: white-necked jacobin, *Florisuga mellivora*, adult male. The reference set in `refs/` is: `proportion_sheet.png` and `wing_sheet.png` (numeric ground truth); `photo_jacobin_hover.png` (the species, hovering, wings at the rear of a stroke); `photo_violetear_plumage.png` (another species: use it only for the scale-like contour feathers and for how a wing blurs at real time, not for colour); and `takeoff_1.png` to `takeoff_6.png` (another species again: a take-off from a twig tip, from wings folded to airborne; use it for the folded wing and the order of events). If reference images are provided (attached to the message or in `refs/`), study them before modelling. `proportion_sheet.png` is the numeric ground truth in side view. The photos show surface, posture and colour.

Unit: bill base (where the bill meets the forehead feathers) to tail base, measured along the body axis = 1.00 body unit (BU), about 57 mm in life. The bill lies in front of station 0 (negative `s`) and the tail behind station 1. Station `s` runs along the body from the bill base (0) to the tail base (1). These are starting values, ±10%, to refine by eye against the references:

| Station s | What | Depth (back to belly) | Width |
|---|---|---|---|
| −0.34 | Bill tip | 0.012 | 0.010 |
| 0.00 | Bill base, where the bill meets the forehead | 0.10 | 0.09 |
| 0.10 | Eye | 0.245 | 0.215 |
| 0.17 | Crown, the deepest point of the head | 0.275 | 0.24 |
| 0.38 | Neck, the shallowest point behind the head | 0.235 | 0.215 |
| 0.47 | Shoulder, wing root | 0.33 | 0.31 |
| 0.62 | Breast over the keel, the deepest point of the body | 0.40 | 0.34 |
| 0.94 | Vent | 0.19 | 0.17 |
| 1.00 | Tail base | 0.13 | 0.14 |
| 1.64 | Tail tip, tail closed | 0.02 | 0.16 |

- Posture: two poses on one skeleton. Perched: head level with the bill 8° above horizontal, body axis 28° above horizontal, tail in line with the body (38°). Hovering: bill 5°, body axis 45°, tail dropped to 62° and fanned. The head stays level in both, and the neck absorbs the difference.
- How those angles are measured (the brief was silent here and the second build had to decide): the body axis angle is the direction of the trunk part of the axis, from s 0.40 to s 1.00, above horizontal; the tail angle is the direction from tail base to tail tip below horizontal; the bill angle is the direction from bill base to bill tip above horizontal. On the proportion sheet the straight chord from bill base to tail base lies at about 21°, not 28°: do not measure the body axis along it.
- Trunk: rounded sections, a little deeper than wide (0.40 by 0.34 at the breast). The back is one gentle curve from crown to tail base with no step at the neck. The deepest point is the breast over the keel at s 0.62, and from there the belly rises to the vent in a straight taper. At the breast about 55% of the depth lies below the axis (the keel); at the head about 60% lies above it (the crown).
- Head: 0.30 long from bill base to nape, 0.275 deep, 0.24 wide. The forehead rises steeply from the bill base (0.10 deep at s 0, 0.245 at s 0.10). The eye sits at s 0.10, a little above the bill line, and its visible diameter is 0.065, under a quarter of the head depth. There is no visible neck: at its shallowest (s 0.38) the outline is still 0.235 deep.
- Bill: 0.34 long, straight with a barely visible downward curve in its last third, 0.052 deep at the base and 0.012 at the tip. It continues the line of the forehead. It is not a cone stuck on a ball.
- Wings: length R = 1.30 from shoulder to tip. The shoulder is at s 0.47, high on the side of the trunk (0.2 of the local depth above the axis). The arm is short and hidden under the coverts: the wrist is 0.14 R from the shoulder, so the hand wing is 0.86 R. Spread, the wing is a narrow pointed blade with a nearly straight leading edge and a curved trailing edge: widest chord 0.36 R at one third of the span, mean chord 0.27 R. It carries 10 primaries on the hand and 6 secondaries on the forearm. Folded, the hand turns back at the wrist, the ten primaries close into one blade about 0.17 R wide, and the wingtip reaches s ≈ 1.5, just short of the tail tip and a little below it. The folded wing lies on the flank and never rises above the line of the back. `wing_sheet.png` is the numeric ground truth for the planform, the fold and the stroke.
- Tail: 10 feathers, 0.64 long. Closed it is 0.16 wide. Fanned it opens sideways to 0.75 wide (about 70° between the outer feathers). In side view it stays thin (0.02 to 0.10).
- Legs and feet: tiny. Tarsus 0.09, toes 0.07, four toes per foot (three forward, one back), each with a curved claw. The feet attach at s 0.80 under the belly. Perched, only the tarsus and toes show below the belly feathers. In flight they fold flat against the belly.
- Small features: the largest contour feathers are 0.05 long (0.08 for the tail coverts), flight-feather shafts are at most 0.012 thick, the eye ring is 0.008 wide, window bezels are at most 0.012 wide. Nothing on the surface is thicker than 0.02 except the bill and the flight feathers.
- Support and setting: a perch and a flower on one base, in open air. The perch is a short black-enamel bar, 0.05 in diameter and only 0.22 long (shorter than the body is wide, so the wings can never touch it), at the top of a slender straight stem. The bird sits across the bar, whose top is 2.4 above the base plate. The flower is the target of every flight: a mechanical trumpet flower on its own curved stem, corolla tube 0.42 long with a mouth 0.09 across, facing the perch, with its mouth 2.6 in front of the perched bill tip and 0.35 higher. Nothing else stands within 1.6 of either shoulder, at the perch or at the flower, and the wings clear the perch stem, the flower stem and the corolla rim by at least 0.05 through the whole event (self-test). All camera presets follow the bird, so they frame it at the perch, in transit and at the flower. The silhouette gate below frames the bird and the top of its perch only, and applies to two poses: `?silhouette=1` shows the rest pose (perched, wings folded) and `?silhouette=1&mode=flight&t=0.2765` shows the bird hovering with its wings at the rear reversal of a stroke (at M1 this needs only the static pose of that instant, not the animation).

Known ways this brief goes wrong. Avoid all of them: 

1. A body simplified to an egg or a capsule with a ball for a head and a camera lens for an eye. The outline runs from crown to back in one line, and the visible eye is under a quarter of the head depth.
2. Wings shaped like an angel's or a songbird's: a long arm with a raised elbow and a broad rounded fan. The hummingbird wing is a stiff, narrow, pointed blade that is 86% hand; the arm is short and hidden.
3. Wings that flap up and down, or that fold on the upstroke. The stroke is a near-horizontal figure-eight and the wing stays extended, turning over on the way back.
4. Wings attached on top of the back or halfway down the body, instead of high on the side of the trunk at s 0.47.
5. Flight feathers as leaves or petals in the same pale colour as the body. Each has a shaft and two vanes of unequal width. They are dusky with a faint violet sheen; only the coverts over their bases are green.
6. Contour feathers as beads, spheres or identical petals, covering on the torso only, or feathers that glow. They are thin overlapping plates graded from 0.014 on the face to 0.05 on the belly, and they cover the whole animal: head, neck, trunk, shoulders, both faces of the wing bases and the tail base.
7. A folded wing that is just the spread wing rotated against the body, or a wing that pops from folded to spread in one frame. Folded, the fan is closed: ten primaries in one blade. It opens through real joint angles in 24 ms of animal time.
8. Legs long enough to stand on, feet hanging below a hovering bird, or feet resting on the perch instead of gripping it.
9. A bill that is short, thick or conical; a tail drawn as one paddle instead of ten feathers that fan.
10. Wings drawn at real time as one sharp pose per frame, so that they strobe or seem to beat slowly; or a blur drawn as a flat disc that never resolves into a wing when time slows down.
11. Shell showing through the plumage in the default view: cutaway windows left open in the feathers, bare shoulders or wrists, pale seams where rows of plates part as the neck bends or the body breathes, a rack or an actuator pushing out between plates. The second build had all four. A hummingbird shows its bill, its eyes and its feet, and feathers everywhere else.

Silhouette gate: `?silhouette=1` renders the animal and its support flat black on white in side view. Before adding any detail, check that at 200 px wide it is unmistakably a hummingbird and that the points above hold. Iterate until it does.

Coverage gate: `?coverage=1` renders the animal in three flat colours on white: every feather (contour plates, coverts and flight feathers) mid grey, the parts that are bare by design (2.6) black, and anything else that reaches the camera magenta. The debug readout gives the magenta share of the animal's pixels. Check it from the side, the front, the back, above and below, perched and hovering, and with the head turned (`look`). Iterate until no magenta is left.

### 2.6 Construction: one parametric skeleton, five layers

Generate everything from one parametric definition: an axial curve along the body plus the depth and width profile above. Place every part by sampling it. This keeps the layers aligned and makes the exploded view coherent. Pose every long articulated appendage from per-segment joint angles: compute its rest pose once, then animate with blend factors and targets, never by re-fitting segments to a hand-drawn curve.

Layers, from inside to outside:

1. Skeleton (polished and brushed titanium): skull frame with the two hyoid tracks; a neck chain of 14 gimballed links hidden inside the feathered outline; a rigid thorax box of six rib hoops; the keel plate, a blade 0.18 deep under the thorax that carries the flight actuators; two coracoid struts from keel to shoulders; shoulder sockets; in each wing a short humeral axle, a two-rod forearm (radius and ulna as a parallel-rule linkage), a wrist ball joint and a hand plate with ten feather sockets; a pelvis plate; the tail hub with ten feather sockets; legs of three struts each and four-toed feet.
2. Organs: the flight engine (on each side a pectoral actuator and a smaller supracoracoid actuator on the keel, a pulley at the shoulder and the tendon cable that runs over it); the wing-fold linkage with its latch; the nectar pump (tongue, hyoid chains, reel train, nectar line and crop); the two eyes; the heart of 2.11; four air-sac bellows with the rocking keel hinge; the tail-fan train; the tendon locks of the feet.
3. Actuation: the erector layer. Under every feather tract lies a comb-shaped rack whose teeth hinge the roots of the plates through slots in the carrier shell, with one actuator per zone, its brass tag, and the push-rods between them. It tilts the plates and does nothing else to their colour.
4. Carrier shell: two head half-shells with a seam along the crown; a neck sleeve of six overlapping rings that slide as the neck bends; dorsal and ventral trunk shells that meet along a breathing seam on each flank; a rump ring; a thin fairing over each arm; and rose-gold bezels around every cutaway window (one long thorax window low on each flank, below the line of the folded wing, which shows the heart in its upper half and the flight actuators in its lower half; one temple slot on each side of the head; one crown slot; one rump window over the tail-fan train). These are windows in the shell, not in the plumage: the racks of the erector layer cross each of them on slim rails fixed from bezel to bezel, the plates run over them without a break, and they are seen only when the covering is ghosted or hidden (2.16).
5. Covering: feathers of etched photonic glass: about 5,000 to 6,000 contour plates and 42 flight feathers, mounted on the carrier shell and covering all of it.

Give each layer its own band of depth under the feathered outline, at every station from forehead to rump, the neck included, and write the bands into `PROGRESS.md` before you model: where the roots of the plates sit, the band the erector layer runs in beneath them, the outer face of the shell, and the clearance inside it. Then place every part inside its band. In the second build the rings of the neck sleeve were modelled proud of the band of the shell, so the racks and tags of the neck ended up inside the porcelain, and nobody noticed until the covering was faded.

Coverage: the feathers cover the whole animal. Contour plates clothe crown, face, chin, throat, neck, back, shoulders, rump, flanks, breast, belly and vent without a gap. Coverts clothe the arm, the wrist and the feather sockets of the hand on both faces of each wing: three rows above and two below, the greater coverts lying over the bases of the flight feathers and the spreader. Upper and lower tail coverts clothe the tail hub and its sockets. The flight feathers are the rest of the wings and the tail. Bare by design, and nothing else: the bill with its nostril slits (and the tongue when it is out), each eye with a ring no wider than 0.008 around it, and the tarsi and feet. Everything else that the second build left in the open now lies under feathers and is reached through the part tree of 2.16: the cutaway windows and their bezels, the shoulder sockets with their pulleys and protractors, the wrist joints, the arm fairings, the tail hub seen from below. It should read as a living bird made by a watchmaker. The machine is found by opening it, not by looking through holes in its feathers.

This is measured, not judged by eye. In the coverage gate of 2.5, the bare share (the pixels of the animal that are neither feather nor bare by design) is at most 0.5% in each of 18 views: from the right, the left, the front, the back, above and below, each in three poses (perched in `calm`; perched in `alarm` with the head turned 60° to one side; hovering at `t=1.0`). No bare patch is larger than one plate of the face. The second build reached 85 to 91% by the looser count of its brief, and what was missing is what its owner saw first.

What keeps the plumage closed while the animal moves:

- Overlap: in the rest pose every point of the surface lies under at least two plates (the row and side overlaps are given below), and the plates are longer where the surface stretches: on the neck, around the shoulders and at the base of the tail.
- Plates that follow two bones: a plate whose root and tip lie over different bones rides the bone under its root and leans toward the bone under its tip, with a weight that grows from root to tip. In the second build each row of the neck rode one neck link rigidly, and a turned head opened ivory seams between the rows. Blending every plate from its root bone to its tip bone and making the neck plates a third longer closed them, although a sliver still showed at the joint between head and neck at macro distance. Build the blend into the first plate you draw.
- A layer under the plates that bends with them: anything that spans more than one link of a chain (a rack on the neck, a rail, a sleeve) is jointed, or blended between bones in the same way. In the second build every part of a zone was rigid to one bone, and on a turned neck an actuator came out through the collar.
- Plates under the folded wing lie flatter than their zone asks, so they never push through it (the second build gave them 45% of the zone's tilt).
- If a gap can still open in an extreme pose, it must show dark, never ivory: the tract frames of 2.7 may be black enamel for this reason. (A proposal; the second build did not try it.)

Covering elements: two families. Contour plates, instanced by the thousand: thin shield-shaped plates with a rounded tip, about 1.5 times as long as wide and about 4% of their length thick, with a raised midrib and barb lines etched at about 40° to it (a canvas normal map), 16 to 24 triangles each. They lie in staggered rows like roof tiles, tips toward the tail, each hinged at its root on the erector layer, overlapping the next row by 50 to 60% and its neighbours in the row by at least 20%, so that every point of the surface lies under at least two plates. Length by region: face, crown and throat 0.014 to 0.020; neck 0.022 to 0.030; back, breast and flanks 0.035 to 0.045; belly 0.040 to 0.050; rump and tail coverts 0.05 to 0.08; wing coverts 0.02 (lesser), 0.035 (median) and 0.06 (greater). As in the living feather, colour is strongest in the outer half of each plate and fades to dark at the root (a per-vertex factor along the plate, multiplied by the plate's stack strength), so raised plates show dark bases. About 5,000 to 6,000 in all: the second build drew about 3,950 plates and 188 coverts, and they covered 85 to 91% of the animal. A living hummingbird carries only about a thousand feathers, so there is no need for more than it takes to close the surface. Flight feathers, few, large and individually articulated, each on its own bone: 10 primaries and 6 secondaries per wing and 10 tail feathers, 42 in all. Each is a polished titanium shaft with two vanes of unequal width (the front vane a quarter to a third of the total), a rounded tip and a slight camber, about 150 triangles. Laid flat they overlap like the leaves of a hand fan, so the trailing edge of the wing is one smooth scalloped line and not a saw. Whatever the shape, they are thin bevelled plates with a real overlap and a few triangles each (the first build drew 15,700 scales as 12-triangle plates). Fasteners, gauges and labels mount on the shell and the frames under the plumage, never through the covering, and are read with the covering ghosted or hidden (2.16).

Feather groups: besides its colour zone (2.7), every contour plate belongs to one tract, and the tracts are the pieces in which the plumage comes apart (2.16). There are sixteen tracts of contour plates, six groups on the wings (two fans of flight feathers and four sets of coverts) and the fan of the tail: 23 feather groups, named in 2.16. A tract is a patch of plumage with a clean outline, chosen so that lifting it off shows what lies under it; its border runs between rows and never through a plate. Tracts are coarser than zones: a tract holds several zones, and a zone lies inside one tract.

Architecture that kept the first build inside its budget (147 draw calls, 1.45 million triangles, about 20,000 instances). Keep it unless you have a measured reason not to:

- One skeleton drives everything through GPU skinning.
- Rigid parts are merged into one skinned mesh per material. Repeated parts are hardware-instanced and skinned in the vertex shader from the same bone texture. Cables are instanced tubes whose two ends ride two bones.
- One module per mechanism, with a build step and a per-frame update that receives simulation time. Modules talk to each other only through one shared state object.
- One registry, the part tree of 2.16, feeds selection, the parts list, labels and the exploded view, and every part names its leaf when it is created.
- Write these contracts into `PROGRESS.md` before the first module, and before any work is split between parallel agents.

What the second build added to this architecture, and kept its budget with (about 136 draw calls, 609,000 triangles and 4,000 instances with the bird perched in Museum):

- Geometry is authored in bind space, which is the perched rest pose in world coordinates. The bone palette is one float texture, and each slot holds the bone's current world matrix times the inverse of its bind matrix. One shader patch injects this skinning into every material variant (physical, depth, flat colour for the gates, picking), asserts that every string replacement really changed the shader source, and gives each variant its own program cache key.
- Every pose is a pure function of simulation time and of the time-stamped history of commands (mode, state, light). No `Math.random`, nothing integrated from frame to frame; lags are closed-form per command. The same URL then always gives the same frame, and a self-test can ask for the skeleton at any time without rendering. The self-tests run in one fixed context (`calm`, no commands), so that a state given in the URL cannot hide a mechanism from them.
- Every vertex carries the id of its leaf in the part tree (2.16) from the first triangle built. The second build registered its whole plumage as two parts (contour plates and wing coverts). The id is baked into merged and instanced geometry, so the leaves have to be decided before that geometry is built.
- Anything that spans two bones (cables, sleeves, racks on the neck, every contour plate) carries a second bone and a weight.
- Internal parts that move with the stroke are drawn at their exposure mean (2.9) from the same clock as the wing samples, which are extra blocks of the same bone texture.

Rules for every mechanism in 2.7 to 2.11:

- Each one names what stores its energy, what releases it, what transmits it and what limits it. Each of those parts is a leaf of the part tree (2.16), thick enough to read at the default framing when it is shown alone, and those that sit behind a window of the shell show through it as soon as the covering is ghosted. In the second build the supracoracoid pulley sat under the neck sleeve and the plates, as the canal it stands for does in the animal, and could not be seen during the event at all until the flight engine could be isolated.
- States are geometric. "Locked", "latched", "gripping" or "on target" is true only when the parts are in that position, and nothing fires or releases unless its interlock is satisfied in geometry.
- Where something must open (a jaw, a bill, a lid, a hatch), the shell and the covering follow the moving bone.
- Anything that coils, wraps or folds keeps clearance from itself and from the support, checked by a self-test.

### 2.7 The colour engine (centrepiece)

**Real mechanism.** A hummingbird's colour is not pigment. The barbules at the tip of each feather hold a stack of about ten flat, air-filled melanin platelets, and the stack reflects one band of wavelengths by interference. Which band is set by the optical path through one layer: its thickness, and the angle at which light crosses it. The stack is fixed when the feather grows, so the living bird cannot retune it. What it controls is the angle: it raises, flattens and turns its feathers and its head, and because each barbule is a tiny flat mirror, a patch goes from near black to brilliant when light, feather and eye line up. The melanin under the stack absorbs what is not reflected, which is why the colour is pure and why the same feather looks black off-angle. White feathers have no platelets at all.

**The parameter.** The optical path of one layer, as the thin-film model computes it from the film thickness in nanometres and the angle between plate and viewer. Thickness is etched once per plate and never animated. The angle is live: it changes when a plate tilts, when the bird turns, when the camera orbits and when the key light moves. The calibration strip therefore has two rows: thickness from 180 to 420 nm in steps of 10 at zero tilt, and the green of the back tilted from 0° to 70° in steps of 5°.

**Driver.** The feather muscles become the erector layer of 2.6. Each zone actuator slides its rack, and the rack tilts every plate of the zone about its root hinge, from 2° (sleeked flat) to 38° (fully raised), like louvres. A raised plate faces forward, so raising the hood throws its flash toward whoever the bird is facing.

**Parts.** Etched plate (the barbule mirror: photonic glass with its film thickness etched in); dark backing (the melanin: the absorbing underside of a plate, absent on the white ones); root hinge (the follicle); rack (the muscle sheet of one feather tract); zone actuator with its brass tag; push-rod through the carrier shell; tract frame (the skin of the tract, fixed to the shell).

**Behaviour.** Each zone follows its actuator with a lag of 0.12 s (ease-out, no overshoot). A change of state starts at the crown and travels to the rump at 2.5 BU/s, so it crosses the animal in about 0.4 s. Between changes the plates rise and settle by about 1.5° with each breath.

**Visible.** In any frame the tilt of the plates of a zone equals the rack travel shown on its tag. In the middle of a change there is a clear front across the body: ahead of it the plates are raised and catching the light, behind it they are still flat.

**Checklist.** C1 to C5. **Self-test.** In every zone, plate tilt read back from the shader state equals rack travel times the lever ratio within 2%, and a change reaches the zones in order of their distance from the crown.

Fixed rules, whatever the mechanism:

- The hue comes only from that parameter, through a physically based material model. The base colour of the covering is one neutral value, emissive is zero, no hue is ever written into a colour, and there is no bloom on the covering.
- A second channel may scale brightness and effect strength, as the first build's shutter did. It can never add hue.
- Keep what the physics gives for free. If the hue depends on the viewing or lighting angle, it must visibly change as the camera orbits. Do not fake it and do not suppress it.
- Calibration: `?calib=1` shows a strip of covering elements stepping through the working range of the parameter. Build the parameter-to-colour table from the actual shader output, and choose every state, pattern and swatch from that measured table. (In the first build some of the intended colours were not reachable inside the working range; the measured table is what decides.)
- Distribution in space and time: at least 16 zones per side on the head and neck, 24 per side on the trunk, 4 per side on the wing coverts and 4 on the tail coverts. Every plate belongs to one zone and follows that zone's actuator with a 0.12 s lag. A change of state travels from crown to rump at 2.5 BU/s and is never a global switch. Inside a zone the plates differ by a fixed jitter of ±1.5° in tilt and ±3 nm in etched thickness, so no patch is perfectly flat in colour.
- Pattern: the adult male jacobin, written as etched thickness, stack strength and brightness per plate and chosen from the measured table. Hood (crown, face, throat and breast down to s 0.55): blue. A white crescent across the nape. Back, rump, upper flanks, wing coverts and the long upper tail coverts: green. Belly, vent and under tail coverts: white. Tail feathers: white with a dark band at the tip and dark outer edges, the central pair green. Flight feathers of the wing: dusky with a faint violet sheen. White is a plate with no stack (strength 0) at high brightness; dusky is a weak stack (strength about 0.35) at low brightness. Measured for this brief on r187 with the starting values below: face-on, 220 nm reads blue, 260 nm green (saturation about 0.5) and 400 nm a more saturated green of the second order, and plates without a stack read neutral. The second channel needs three more replacements in the same `onBeforeCompile`, also verified on r187: inside the same chunk, `material.iridescence = iridescence * vStack;` in place of `material.iridescence = iridescence;`; `metalnessFactor *= vStack;` after `#include <metalnessmap_fragment>`; and `diffuseColor.rgb *= vTone;` after `#include <color_fragment>`.
- What the second build chose from its own measured table (face-on, in a uniform white environment): hood 228 nm (azure face-on, deep blue obliquely), back 402 nm (the second-order green, saturation 0.49), flight feathers 335 nm at stack strength 0.35 (dusky violet), white with no stack. Measure your own table before you rely on these.
- States: 
  - `calm`: perched and alert. Plates at 10°, head scanning, tail closed. Heart 8 Hz, breathing 4.2 Hz.
  - `display`: hood, crown and throat raised to 32° and facing forward, the rest at 16°, tail fanned to 0.75, wings held a little away from the body. From the front the hood is at its brightest; from the side it darkens and turns toward violet. Heart 15 Hz, breathing 5.5 Hz.
  - `alarm`: every plate pressed flat at 2°, the body crouched 0.03 lower on its legs, bill raised 12°, tail closed. The plumage reads as one tight glossy sheet, darker than in `calm`. Heart 12 Hz, breathing 5 Hz.
  - `torpor`: the night state. Every plate raised to 38°, so the outline grows by about 6% and the colour breaks into dull scattered points over dark bases; eyes shuttered, bill tilted up 30°, feet locked. Heart 0.8 Hz, breathing in bursts of three breaths with pauses of 4 to 8 s. No flight starts from torpor.
  - In flight (2.9) the plates are at the `calm` angles, the heart beats at 20 Hz and breathing runs at 5.5 Hz.
- Readouts: an etched brass tag on each zone actuator with the zone number, the etched thickness of the zone in nanometres and the live plate tilt in degrees (for example `Z14 · 262 nm · 11.8°`), and a pointer on each rack against an engraved degree scale. Legible at macro distance with the covering ghosted, and matching the shader value. Use canvas-texture labels, refreshed at most 10 times per second and only near the camera. In the second build the text was set on one line as in the example, overflowed its canvas and was clipped at both ends; its texture was mirrored on one flank; and the label floated 0.0002 above its tag and was hidden by the tag itself. No self-test failed. Lay the text out so that it fits (two lines did: `Z14 262 nm` above `tilt 11.8°`), keep it upright and unmirrored on both flanks, give it 0.001 of clearance, and test it (2.15).

If the colour is produced by interference, this starting point is verified on r187: `metalness: 1`, a neutral base colour at about 30% linear reflectance, `roughness` ≈ 0.2, `iridescence: 1`, `iridescenceIOR: 2.0`. With these values a film of 220 nm reads blue, 240 to 250 teal, 260 green, 280 yellow, 290 orange and 300 to 310 red. Outside 220 to 310 nm the cycle repeats through magenta and violet. A mirror-bright base washes the colour out, and a plain dielectric base makes it too dim. Per-instance thickness is not built in, because `MeshPhysicalMaterial` reads it from a uniform. This pattern works:

```js
material.onBeforeCompile = (sh) => {
  sh.vertexShader = sh.vertexShader
    .replace('#include <common>', '#include <common>\nattribute float aFilm; varying float vFilm;')
    .replace('#include <begin_vertex>', '#include <begin_vertex>\nvFilm = aFilm;');
  sh.fragmentShader = sh.fragmentShader
    .replace('#include <common>', '#include <common>\nvarying float vFilm;')
    .replace('#include <lights_physical_fragment>',
      THREE.ShaderChunk.lights_physical_fragment.replace(
        'material.iridescenceThickness = iridescenceThicknessMaximum;',
        'material.iridescenceThickness = vFilm;'));
};
```

Recommended data flow: static per-instance attributes (zone id, phase inside the zone, jitter) plus a small per-zone state array that is updated each frame and read in the shader. A colour change then costs about a hundred uniform writes, not thousands of attribute writes.

### 2.8 The second ability: the nectar pump, and the rest of the head

**Real mechanism.** A hummingbird does not suck nectar, and its tongue is not a capillary straw. The tongue is forked at the tip, and each half is a thin wall rolled into a groove and fringed with flaps. As the tongue leaves the bill, the bill tip squeezes it flat, which stores elastic energy in the collapsed grooves. When the tip touches nectar the grooves spring open and pull the fluid in, and the fringes unroll; on the way back they roll shut and trap what they caught, and inside the bill the tongue is squeezed again and the load is swallowed. One lick takes about 67 ms (15 licks per second). The tongue is pushed out by the hyoid, two long rods that slide in sheaths around the back of the skull and forward over the crown. Energy is stored in the flattened groove walls, released by contact with the nectar, transmitted by the hyoid, and limited by the travel of the hyoid and by how fast the grooves refill.

**Parts.**
- Squeeze gate (the inner edges of the bill tip): two rose-gold rollers on leaf springs just inside the tip.
- Tongue shaft: two parallel sapphire-glass tubes, each a slit tube that can lie flat.
- Forked tips with fringes: each tube ends in a tip with 12 hinged flaps.
- Hyoid chains (the hyoid horns): two bead chains in titanium tracks that run from under the jaw, around the back of the skull and forward over the crown.
- Hyoid reel (the muscle that wraps the horns): a brass sprocket on each side, driven by the reel train: lick motor pinion (12 teeth), idler (36), sprocket gear (24). It shows through the temple slot.
- Nectar line and crop: a sapphire capillary from the bill base down the neck to a glass crop beside the heart, with an engraved level scale.

**Behaviour.** One lick, 66.7 ms: protrusion, 22 ms (ease-out; the tongue passes the gate flat); expansion, 12 ms from the moment the tip meets the nectar (a spring curve with 15% overshoot: tubes round, tips splay 14°, flaps unroll from tip to base); dwell, 6 ms; retraction, 20 ms (ease-in-out; flaps roll shut from base to tip, tips close); unloading, 6.7 ms (the gate flattens the tongue again and a bead of nectar moves up the line). Fifteen licks per visit, reaching 0.25 beyond the bill tip. The tongue cannot leave the bill unless the bill tip is inside the corolla, within 0.01 of its axis, and the head has held still for 20 ms.

**Visible.** Protrusion: tongue flat, twice as wide as it is thick. Expansion: tubes round, tips apart, flaps open, the level in the flower's chamber one step lower. Retraction: flaps closed, tips together. Unloading: the crop level one step higher.

**Checklist.** D1 and D2. **Self-test.** Hyoid chain travel equals tongue protrusion within 2%, and the tongue tip is never outside the bill while its interlock is false.

In the second build the docked bill and the working tongue were hidden inside the corolla. The lick could be watched only after the corolla was given a bezel-framed viewing window on the side facing the camera and the nectar was placed where the tongue reaches (its surface 0.41 from the mouth of the flower). Decide how the lick will be seen before you build the flower.

The head shell is ivory porcelain in two halves that meet along the crown. Under the plumage of the face and crown it has three narrow windows, seen when the covering is ghosted (2.16): a temple slot behind each eye, 0.09 long and 0.025 high, that shows the hyoid reel train and sprocket of that side; and a crown slot along the midline, 0.10 long and 0.015 wide, that shows the two hyoid chains running forward in their tracks. Engraved on the skull frame inside: the species name, the serial `FM-001`, a hyoid travel scale from 0 to 0.25 BU beside the crown slot, and the label `HYOID` on each track.

The mouth is the bill. The upper bill is fixed to the skull frame, apart from a spring hinge at its base that lets it lift 3°. The lower bill hinges at the jaw joint and opens 6° at most (0.035 at the tip); while feeding it opens only 0.006 at the tip, enough for the tongue to pass. Its edges are thin black enamel with a rose-gold lining, and the squeeze gate sits in the last 0.03. The shell and the plates of the chin follow the lower bill.

Each eye is a real lens stack in a rose-gold barrel set in the side of the head: a smoked sapphire dome (the cornea), an iris of eight brass blades, a second lens, and a retina disc engraved with a central pit. The eyes do not turn in their sockets. As in the living bird, the gaze moves because the head moves, in quick jumps of 20 to 40 ms with stillness between them. The iris stops down when the key light faces that eye and in `display`. A thin shutter (the third eyelid) sweeps across from the front corner in 60 ms about every 4 s and stays closed in `torpor`. Focus is a real 0.004 slide of the second lens, driven by a pinion and a ring gear (the focus train).

Optics are real stacked geometry, so their internals shift with camera parallax. Nothing optical is emissive.

### 2.9 The signature event: take-off and the wingbeat

**Real mechanism.** A perched hummingbird holds each wing folded into a narrow blade: the hand is turned back at the wrist and the ten primaries lie stacked on one another. To fly it opens the wing once and does not fold it again until it lands. Other birds jump first and flap afterwards; a hummingbird beats its wings two to four times while its feet still hold the perch and its small legs push, and the legs give only about 60% of the take-off speed. In flight the wing stays fully extended and sweeps forward and back in a shallow figure-eight, turning over at each end so that both half-strokes lift: the downstroke (forward) carries most of the weight and the upstroke (backward), with the wing inverted, the rest. Two muscles on the keel power it. The pectoral pulls the wing forward and down. The supracoracoid lies beside it on the keel, and its tendon runs up over the shoulder through a bony pulley to the top of the humerus, so a muscle on the breast lifts the wing. Each shortens only about 11% per stroke. The humerus is a short axle nearly square to the leading edge, and twisting it about its own length through about 80° makes about half of the sweep. The elbow is a hinge that stays almost fixed in flight, and the wrist is a ball joint that turns the hand over on the upstroke. Energy comes from the two muscles once per stroke; the wing's own momentum carries it through each reversal against the stretch of the opposing tendon; humerus, elbow and wrist transmit it; the joint stops and the 11% travel of the muscles limit it.

**Parts.**
- Fold latch and extension spring (the muscles that flex and extend the wing): a hook that holds the hand against the forearm, and a spring strip along the leading edge between shoulder and wrist that opens the wing when the hook lets go.
- Parallel-rule forearm (radius and ulna): two rods that make the wrist open when the elbow opens. The wing has one fold coordinate, not three motors.
- Spreader (the elastic ligament through the quill bases): a lazy-tongs linkage through the ten primary sockets that fans the primaries evenly as the hand opens, and a shorter one for the six secondaries.
- Wrist lock: a stop and detent at the extended position.
- Humeral axle with its crest lever (the humerus and its pectoral crest), in jewel bearings in the shoulder socket.
- Pectoral actuator (pectoralis): the larger of the two linear actuators on each side of the keel plate. It pulls the crest lever through a short strap.
- Supracoracoid actuator, cable and pulley (supracoracoideus, its tendon, and the canal the tendon runs through): about half the size of the pectoral. Its cable runs up over a rose-gold pulley at the shoulder to the top of the axle.
- Wrist ball joint with two pitch stops, which set how far the hand turns over.
- Stroke stops on each shoulder socket, and a pointer on the axle against an engraved protractor, which measures the sweep.

**The stroke cycle** in steady hovering: 28 Hz, T = 35.7 ms. Stroke time starts with pronation, 2.5 ms before the tip reaches its rear reversal.

| Stroke phase | Stroke time | What must be visible | Curve |
|---|---|---|---|
| Pronation | 0 to 5.0 ms | at the rear of the stroke the wing turns leading edge forward, the chord passing from inverted through vertical; the pectoral actuator begins to shorten | tanh flip |
| Downstroke | 5.0 to 16.8 ms | the wing sweeps forward, top side up, fan fully open; the pectoral shortens 11% and the supracoracoid cable pays out over its pulley | sinusoidal sweep |
| Supination | 16.8 to 23.6 ms | at the front the wing turns over, tip first: the outer primaries are past vertical while the secondaries are still upright; the wrist turns; the forearm has already started back | softer tanh flip |
| Upstroke | 23.6 to 35.7 ms | the wing sweeps backward inverted, underside up; the supracoracoid shortens and its cable runs in over the pulley; the fan is slightly closed | sinusoidal sweep |

The numbers of the stroke. `wing_sheet.png` is drawn from these same formulas. Phase `p` = stroke time / T − 0.07, so `p` = 0 at the rear reversal of the tip and 0.5 at the front reversal.
- Sweep of the hand, in degrees forward of straight out: −60·cos(2πp). The forearm follows the same curve 0.08 T earlier, so the wing leads with its root and whips through each reversal. The sweep is 120° from end to end in hovering and 150° during take-off.
- Stroke plane: 12° below horizontal at the front in hovering. It is fixed to the body at 57° to the body axis, so it tilts when the body tilts.
- Elevation of the tip above the stroke plane: 3 + 7·sin(4πp) degrees, which draws a shallow figure-eight.
- Pitch of the chord about the span (0° is flat with the leading edge forward, 90° vertical with the leading edge up, 180° inverted) at span fraction `r`: 90 − A·g, with g = tanh(C·sin(2π(p + d))) / tanh(C), C = 3.2 + 0.4·cos(2πp), d = −0.04 + 0.11·r, and A = 6 + 62·r while g is positive (downstroke) or min(10 + 86·r, 82) while it is negative (upstroke). At mid-downstroke this gives 72° at 20% of the span, 53° at 50% and 34° at 80%; at mid-upstroke 117°, 143° and 169°. The wing is twisted like a propeller blade whose twist reverses twice per stroke: the root stays near vertical and the tip swings between about 30° and 170°. The twist is carried by the feathers, each flight feather on its own bone, not by bending one plate.
- Fan: the primaries spread 8% wider late in the downstroke and close 10% late in the upstroke.
- The section at 80% of the span crosses the vertical 0.048 T before each reversal of the sweep, and the section at 20% crosses it 0.018 T after.

Where these numbers come from: the stroke is fitted to high-speed measurements of a hovering hummingbird with wings of this length (28.8 Hz, stroke plane 11.7°, the outer wing inverted to about 170° on the upstroke while the root stays near vertical), the two to four strokes before toe-off and the share of the legs are measured, and the durations of unfolding and folding are design values.

**Visible.** As listed per phase in the two tables. **Checklist.** E1 to E3, F2 and F3. **Self-test.** As listed in 2.15.

The take-off sequence is the event of this section. Event time `t` starts when the fold latch releases, and the strokes run without a break from `t` = 0.024 s, one every 35.7 ms:

| Phase | Animal time | What must be visible | Curve |
|---|---|---|---|
| 1. Unfold | 0 to 0.024 s | the latch lets go; elbow and wrist open together through the forearm linkage; the primary fan opens from 5° to 53°; the wings swing out and back to their first rear reversal; the legs crouch | spring release, 1 − (1 − x)³, with a 6% overshoot at the wrist stop that settles in 4 ms |
| 2. Leg thrust | 0.024 to 0.131 s | three complete strokes at 150° sweep with the feet still locked on the bar; the legs extend; the body axis rises from 28° to 36°; the tail begins to fan | legs x² (slow start, fastest at the end); strokes as in the stroke table |
| 3. Toe-off | 0.131 to 0.143 s | during the fourth downstroke the tendon locks release and all eight toes open; the feet leave the bar at about 9 BU/s | toes x³, a snap |
| 4. Climb-out | 0.143 to 0.250 s | three more strokes; the feet fold against the belly; the body axis reaches 45°; the tail fans and drops to 62°; the sweep relaxes from 150° to 120°; the bird rises about 0.7 and moves about 0.6 forward, slowing into the hover | smoothstep on posture and on speed |
| 5. Hover and visit | 0.250 to 2.05 s | steady strokes of the stroke table with the head still in space: forward flight to the flower until 0.55 s, docking until 0.60 s, feeding until 1.60 s, backward flight to the perch until 2.05 s | ease-in-out on each leg of the path |
| 6. Land and fold | 2.05 to 2.24 s | the feet reach for the bar, the toes close and lock; the wings stop at a rear reversal; the fans close first, then the hand folds back and the latch engages (the last 0.045 s) | toes ease-out; fans ease-in; fold ease-out into the latch |

All motion in the scene derives from one simulation clock (`simTime += dt × timeScale`). Camera, orbit damping and HUD run on real time. At 1/200 speed a phase of 0.024 s therefore lasts about 4.8 s on screen, and every sub-event can be inspected. Moving geometry is pre-allocated and driven by the clock. Freezing the clock freezes everything, so the same URL always gives the same frame. The event cannot start unless both feet are locked on the bar (all eight claws on its surface, tendon ratchets engaged), both wings are latched folded, and the head has faced the target without moving for 20 ms, all read from the bones. Three more interlocks hold inside the event. The first power stroke waits until each wrist is on its extended stop within 2° and each primary fan is within 2° of its full 53°. No half-stroke begins unless the section at 80% of the span has already crossed the vertical. The toes cannot open before three strokes are complete. And at landing the latch cannot close while a fan is open.

Motion faster than the display can sample: 
- The wingbeat (28 Hz; its four phases last 5 to 12 ms). On a 60 Hz display the wing covers 0.47 of a cycle per frame, so one pose per frame would put the wing somewhere unrelated in every frame and beat against the refresh rate as a phantom slow flap. At real time it must read as a soft translucent fan on each side of the body, densest at the two ends of the stroke where the wing dwells, with the body, bill and tail sharp. Render the exposure, not the instant: each frame draws the wing at 16 to 24 moments spread over the animal time that the frame covers, each sample with low opacity and no depth write. As the time scale drops the samples converge, and below about 1/100 one opaque wing is drawn with every feather resolved. At 1/200 a stroke lasts 7.1 s and the turning-over of the wing can be followed feather by feather. This was verified for this brief on r187 with a 16-feather wing: 16 samples already read as a fan and 24 are smoother.
- The recipe that worked. Pose the wing K times on the CPU into K extra blocks of the bone texture, and draw the wing mesh instanced K times, each instance reading its own block. Let dp = 28 × time scale × frame time, the cycles covered by one frame. Use an exposure window E = dp, widened smoothly to a full cycle once dp passes about 0.4, so that the fan does not flicker between halves of the stroke. Sample the whole wing pose (fold and stroke together) at animal times t − (E / 28)·(i + 0.5) / K. Give each sample the opacity 1 − (1 − A)^(1/K), with A falling from 0.97 for a narrow window to 0.78 for a full cycle. Once E is a full cycle, let the comb of samples drift slowly as a function of simulation time. Use no random numbers: a frozen clock must give the same frame. Below E = 0.005 draw one opaque wing. The samples cast no shadow and are ignored by ambient occlusion.
- In the second build the samples were drawn into their own half-resolution target, depth-tested by hand against the depth of the full-resolution scene and composited in the output pass, without normal maps. That took the worst slow-motion frame from 19 to 44.6 fps.
- Everything inside the body that moves with the stroke (actuators, crest levers, cables over their pulleys, protractor pointers) and the bob of the body itself (±0.01 BU at stroke frequency): draw each at its exposure mean. For a part whose offset from mid-travel is x at the centre of the window, draw sin(πE) / (πE) · x. At real time these parts sit almost still at mid-travel and never strobe; at 1/200 they move through their full travel.
- Unfold (24 ms) and Toe-off (12 ms) each last about one frame at real time. The wing must never be drawn half open and sharp in one frame and fully open in the next: the unfolding is sampled by the same exposure rule, so at real time it reads as one streak from blade to fan. At 1/200 it lasts 4.8 s, and the linkage, the spreader and the latch can each be followed.
- The lick (15 Hz; phases of 6 to 22 ms) gets about four frames per cycle on a 60 Hz display. It may be drawn as one pose per frame, taken at the centre of the frame, and reads as a fast flicker of the tongue; at 1/200 one lick lasts 13 s.
- The heart in flight (20 Hz): see 2.11. Its glow is drawn at its exposure mean, so it never strobes.

### 2.10 Body mechanics

**Body axis.** Real: a hummingbird has 14 neck vertebrae folded into an S inside the feathers, so the head can stay where it is while the trunk moves; the thorax is a rigid box, and the tail hangs from one fused bone. Machine: a neck chain of 14 gimballed links with two tension cables, the rigid thorax box, the pelvis plate, the tail hub. Behaviour: the chain is solved every frame from the trunk to a head target (inverse kinematics), and no link bends more than 18°. Visible, with the covering ghosted: the rings of the neck sleeve slide over one another as the chain bends. With the covering in place: the plumage of the neck stays closed however the head turns (2.6). Self-test: with the head target fixed and the trunk moved 0.05, the head stays within 0.005 and no link passes its limit. In the second build a chain of 14 rigid links limited to 18° per joint could not take up 0.05 along its own length (three different solvers agreed), so the bob and wander of the trunk are applied across the axis of the neck, dorsally and sideways, as a hovering bird swings under its still head, and the self-test moves the trunk in those directions.

**Breathing.** Real: birds have no diaphragm. The keel swings down and forward, the ribs swing out, and air sacs work as bellows around rigid lungs; a resting hummingbird breathes about 250 times a minute. Machine: the keel plate rocks 3° on its hinges at the coracoid struts; four bellows (two thoracic, two abdominal) fill and empty; the trunk shells part by 0.006 along the breathing seam; the tail dips 2°. Behaviour: inhale for 45% of the cycle (ease-out), exhale for 55% (ease-in), and every fifth to eighth breath is 30% deeper; rates as in 2.7. Checklist F1. Self-test: keel angle, bellows length and seam gap peak within 10 ms of one another.

**Posture and stabilisation.** Real: a hovering hummingbird holds its head still in space while its body bobs with every stroke and drifts on the air; perched, it scans in quick head jumps. Machine: the head target of the neck chain is fixed in the world while the bird is docked or scanning. Behaviour: in flight the trunk bobs ±0.01 at stroke frequency, wanders ±0.03 over 1 to 3 s (two layered noises) and yaws ±4°; the head target moves only in jumps of 20 to 40 ms. Checklist B4.

**Flight control.** Real: thrust comes from tilting the stroke plane with the body, nose down to go forward and nose up to go backward (hummingbirds are the only birds that sustain backward flight); turns come from sweeping one wing through a wider arc than the other; the tail trims pitch. Machine: no extra parts, the flight engine does it. Behaviour: forward flight lowers the body axis from 45° to 30°; backward flight raises it to 58° with the tail swung forward and fanned; a yaw correction widens the sweep of one wing by 10° for two or three strokes. Checklist F2. Self-test: in backward flight the normal of the stroke plane leans at least 8° rearward of its hovering direction.

**Grip.** Real: a perching bird holds on without effort, because the tendons that close its toes run through a ratcheted sheath that locks when the leg bends under the bird's weight. Machine: each foot has four toes (three forward, one back) of three links each, one tendon cable per toe, and a rose-gold ratchet in the tarsus that locks the cables; a spring opens the toes when the ratchet lifts. Behaviour: locked whenever the bird is perched, released in Toe-off, closed again 0.03 s before the feet touch at landing. Visible: toes wrapped around the bar with the claws touching it, never floating above it and never passing through it. Self-test: every claw tip within 0.004 of the bar surface while locked.

**Tail fan.** Real: ten tail feathers on one bone; muscles spread them, raise and lower them and twist the whole fan. In flight the tail is a rudder and a brake, and the male jacobin fans it wide in display. Machine: ten feather sockets on the tail hub; a slotted spreader plate, turned by the tail-fan train (a pinion of 10 teeth on a sector of 40), moves all ten sockets together so that the gaps stay equal; two cables raise and lower the hub ±25° and a third twists it ±15°. Behaviour: 0.16 wide at rest, 0.45 in hovering, 0.75 in display and when braking; it opens and closes in 0.15 s (ease-in-out) and never snaps. Checklist F3. Self-test: at every fan angle the nine gaps between neighbours are equal within 1° and no two feathers intersect.

The wings are the long appendages of 2.9, and the tongue that of 2.8.

Fixed rules:

- Rhythms are irregular and layered, never a bare sine wave.
- Contact and stability: perched, the eight claws stay fixed on the bar while the body breathes, turns and crouches (inverse kinematics for the legs, no sliding, no toe through the bar). In flight, while docked or scanning, the bill tip and the eye stay within 0.01 of their targets while the trunk bobs and wanders by up to 0.03. No flight feather passes through the body, the tail, the perch, the flower or another feather at any moment of the event.
- Breathing moves several things together (the keel plate, the four bellows, the breathing seam of the trunk shells, the belly plates, which spread and close with it, and the tail), and its rate and depth change with the states of 2.7.

### 2.11 Heart: the nectar-fired four-chamber pump

**Real mechanism.** A hummingbird has one of the highest metabolic rates of any vertebrate and burns the sugar it has just drunk within minutes. For its size its heart is the largest of any bird, about 2.5% of body mass, and it beats several hundred times a minute at rest and about 1,200 times a minute in flight. At night the bird can drop into torpor: the body cools, the heart slows to less than one beat a second and breathing almost stops, which is how it lasts until morning. So this heart is a fast pump with an enormous range, not a slow oscillator. Energy is stored as nectar in the crop, released as it burns, carried by the blood, and limited by how fast the heart can turn over.

**Parts.** Four chambers of amber glass, two small atria above two larger ventricles, around a brushed titanium valve block; four rose-gold valve seats with visible leaflets; an ember core inside each ventricle, the only emissive surfaces in the scene; the nectar line from the crop, entering the valve block through a metering needle; an aortic arch of sapphire capillary; a brass tag engraved with a scale in beats per minute and a pointer that shows the live rate.

**Behaviour.** A two-stroke beat: the atria squeeze for 30% of the cycle, then the ventricles for 40%, then 30% of rest. Each squeeze is a fast ease-out with a slower release, and the embers brighten with the ventricles. Rates: `torpor` 0.8 Hz (50 per minute), `calm` 8 Hz (480), `alarm` 12 Hz (720), `display` 15 Hz (900), all flight 20 Hz (1,200). The rate changes over 0.5 s, never in a step, and waking from torpor takes 3 s.

**Visible.** With the covering ghosted, through the upper half of the thorax window of the shell on either flank, perched or flying; and from every side when the heart is selected (2.16). In Museum it lies under the plumage. At slow rates the two strokes are distinct and the glow rises and falls. From 12 Hz up the glow is drawn at its exposure mean (2.9): steady, with a ripple of no more than 10%, so it never strobes at real time. The two strokes return whenever the time scale brings the beat below about 6 Hz on screen.

**Checklist.** F4. **Self-test.** The measured beat period matches the rate of the current mode and state within 2%.

The heart sits inside the thorax box, just above the keel plate and behind the shoulders. It is seen through the thorax windows of the shell once the covering is ghosted. It is the only emissive component and the only source of bloom. Its light is deep and subtle, never neon, and nearby metal catches faint reflections of it.

### 2.12 Interaction modes

Keys 1 to 5 switch modes. Transitions take about 1.2 s and never pop.

1. **Museum** (default). The bird sits on its perch with its wings folded, breathing fast, scanning with quick head jumps, flicking its tongue now and then and trimming its tail. Every 14 to 22 s, at irregular intervals, it makes one short sally: the take-off of 2.9, 2.5 s of hovering beside the perch with its head still, and a landing with the wings folding away. The plates rise and settle with each breath. The colour drifts gently, the key light moves slowly, and the camera barely drifts when the user is idle.
2. **Anatomy.** The mode for looking at parts. The bird is held in the reference pose of 2.15 and the parts list of 2.16 is open. Hover highlights a part and names it; a click selects it (a click, not a drag). The selection stays solid and everything else turns transparent as 2.16 defines, and a card shows its anatomical name, its mechanical name, a one-sentence function and its purpose class (see 2.13). Every leaf of the part tree is selectable, at least 90 of them, and so is every group and every system. One registry, the part tree, drives selection, the card, the parts list, the labels and the exploded view.
3. **Exploded.** The bird comes apart in two steps, chosen with a two-way switch. At `Systems` the ten systems of 2.15 separate along designed axes, as ten assemblies. At `Parts` every system also opens into its leaves, each along its own designed axis, until every part of the tree stands clear of its neighbours: the plumage in its feather groups, each fan of flight feathers spread so that one feather can be told from the next, each mechanism in its parts. A slider sets the amount. With a system or a group selected, only that one opens and the rest turns transparent. The motion is staggered, eased and reversible, the arrangement still reads as a hummingbird, and labels name what has moved. No chaotic explosion: it should look like a high-end engineering visualisation.
4. **Flight: the signature event in slow motion.** The trigger is a mechanical trumpet flower in the same materials: a black-enamel stem, a rose-gold calyx, five ivory porcelain petals that open like a shutter, and at the back of the corolla a sapphire-glass nectar chamber with an engraved scale in microlitres and a brass micrometer screw that refills it. When the chamber is full the petals open. The bird detects it: its head jumps to face the flower, both irises stop down and the body crouches. Then the full cycle of 2.9 runs: unfold, leg thrust, toe-off, climb-out, forward flight to the flower, docking, fifteen licks that drain the chamber step by step, backward flight to the perch, landing and folding. The petals close, the chamber refills, and the cycle repeats every 5 s of animal time. Entering the mode sets the time scale to 1/25. A phase indicator shows the current phase. Orbit stays free while the motion continues, and an optional follow-cam (F) rides alongside the right wing: the camera sits 0.5 above and behind the wrist and looks at the middle of the hand feathers, a point 0.35 out along the exposure mean of the hand (in the second build it was first aimed along the line from shoulder to wrist, which points backward while the wing is folded, and it stared at the floor until take-off), so in slow motion the feathers stay in frame while the body swings past, and at real time it holds still at mid-stroke. The phase indicator has two rows: the phase of the flight and, under it, the phase of the current stroke.
5. **Iridescence.** The colour engine is the subject. The bird stays perched. Four state buttons (Calm, Display, Alarm, Torpor) send a change across the body from crown to rump. A light dial moves the key light around the bird through six marked positions, because in this animal the colour depends on where the light comes from: as the light comes round to the front, the hood goes from near black to full blue. A toggle ghosts the covering (2.16) to reveal the actuation layer working underneath.

Selecting, isolating and hiding parts (2.16) and choosing the backdrop (2.4) are not modes. They work in all five, so a mechanism can be shown alone while it runs at 1/200 in Flight.

### 2.13 Micro-detail

At normal distance the animal looks elegant and simple. As the camera approaches (down to 0.08 body units from the surface), detail fades in with distance: microscopic screws (bezels, tags, frames); engraved serial markings and scales (the serial on the keel plate, the protractor at each shoulder, the hyoid travel scale, the crop level scale); jewel bearings (shoulder axles, wrists, every flight-feather socket); tendon cables (supracoracoid cables over their pulleys, toe tendons, tail cables); gear teeth (hyoid reel train, tail-fan train, focus trains); live readouts (zone tags, heart-rate pointer, stroke protractor pointers); hinges (the root hinge of every plate, the jaw, the keel); lubrication channels (fine grooves around each shoulder socket and along the hyoid tracks); spring mechanisms (wing extension springs, fold latches, the leaf springs of the squeeze gate, toe-opening springs); etched anatomical labels (`PECTORALIS`, `SUPRACORACOIDEUS`, `HYOID`, `PYGOSTYLE`, and `P1` to `P10` on the primary sockets).

Nothing is random decoration. Every visible component must do one of five things, and its registry entry says which: transmit force; control movement; protect another mechanism; measure something; correspond to real hummingbird anatomy. Remove anything that cannot declare one.

With the plumage complete, most of this detail lies under feathers. It is read with the layers above it ghosted or hidden (2.16), and every label, tag, jewel and scale must stand clear of the part it sits on and of its neighbours. In the second build the `P1` to `P10` labels and the socket jewels were modelled inside the feather shafts and stayed invisible until someone went looking for them.

### 2.14 Controls and HUD

- Orbit with damping, zoom to macro distance, click to select (2.16). The camera cannot go below the floor or inside the animal.
- Keys: 1 to 5 switch modes. H hides the whole HUD for clean recording. Space pauses the simulation. The period key steps 1 ms of animal time. F toggles the follow-cam. Esc deselects. P opens and closes the parts list. X hides the selected part and A shows everything again. B steps through the backdrops.
- A time-scale slider is always available: logarithmic, from real time down to 1/200, with a numeric readout.
- The HUD is minimal and quiet: title, mode switcher, time scale, the current mode's few controls, a row of backdrop swatches, one hint line, and the parts list of 2.16 in a drawer that stays closed until it is asked for (it opens by itself in Anatomy). System font stack only.

### 2.15 Test hooks

Automated browser checks can read the DOM and the console but may be unable to run scripts inside the page, so expose state like this:

- URL parameters: `mode` (`museum`, `anatomy`, `exploded`, `flight`, `iridescence`), `mood` (`calm`, `display`, `alarm`, `torpor`), `light` (1 to 6, the position of the key light around the bird), `timescale`, `t` (freeze the signature event at this animal time in seconds, counted from the start of its first phase), `cam` (`side`, `front`, `back`, `top`, `below`, `threequarter`, `macro-plumage` (the nape, where blue, white and green plates meet), `macro-bill` (the bill tip, and the tongue when it is out), `macro-wing` (the right shoulder and wing root, and behind them the thorax window of the shell)), `explode` (0 to 1), `depth` (`1` for systems, `2` for parts), `select` (the id of a system, a group or a leaf), `hide` (ids separated by commas), `ghost` (the opacity of everything unselected, 0 to 0.4), `parts=1` (the parts list open), `bg` (`studio`, `charcoal`, `ivory`, `slate`, `moss`, or a hex colour without the `#`), `look` (turn the head this many degrees to its right and hold it, −60 to 60), `hud=0`, `silhouette=1`, `coverage=1`, `calib=1`, `debug=1`, `tree=1`, `selftest=1`.
- `cam=side` shows the animal as the proportion sheet does. Every camera preset frames its subject in every mode, including a frozen `t`. (In the second build the macro presets were framed before the bird had been posed for the first time, and missed it on load.)
- Ids are kebab-case. The ten systems are the first level of the part tree of 2.16 and use exactly these ids, as in earlier builds: `flight-engine` (keel, actuators, pulleys and cables, shoulder sockets), `wings` (arm linkage, fold latch, hand plate, flight feathers and coverts of both wings), `nectar-pump` (bill, tongue, hyoid chains, reel train, nectar line, crop), `head-shell` (skull frame, head shell, eyes), `spine-ribs` (neck chain, thorax box, pelvis, legs and feet), `covering` (all contour plates of head and body), `erector-layer` (carrier shell panels with their racks, actuators and tags), `heart`, `air-sacs` (bellows and keel hinge), `tail-fan` (tail hub, fan train, ten tail feathers). In Anatomy and Exploded modes the bird is held in a reference pose (hovering posture, wings spread flat and still, tail half fanned) so that every system can be read and selected; breathing and the heart continue.
- `debug=1` shows a DOM readout: average fps, draw calls, triangles, instance count, simulation time, the current phase of 2.9, measured proportions (the ratios of B2), the bare share of the coverage gate in percent, the number of leaves in the part tree, and a build id (a short hash of the inline script), so that a screenshot can be matched to the file it came from.
- On load, log one line: `READY {"three":"0.187.0","drawCalls":0,"triangles":0,"instances":0}` with the real numbers.
- With `tree=1`, log one more line with the part tree in order: `TREE {"systems":10,"groups":0,"leaves":0,"ids":["flight-engine","flight-engine/keel-plate"]}`, with the real numbers and every id, each leaf written as `system/leaf`.
- `selftest=1` runs in-page assertions and logs `SELFTEST {"passed":0,"failed":0,"failures":[]}` with the real results. Cover at least: proportions within the tolerance of 2.5; taper and clearance of every long appendage in its rest pose; phase order and durations of 2.9; the order in which a colour change arrives across the body; the colour table in order across the working range; gear ratios consistent inside each train; contact parts reaching the support within limb length; every selectable mesh mapped to a registry entry with a purpose class; zero emissive on the covering material; plate tilt equal to rack travel times lever ratio in every zone; hyoid chain travel equal to tongue protrusion; the tongue tip never outside the bill while its interlock is false; no power stroke while a wrist is held 5° short of its stop; the section at 80% of the span past vertical at both reversals of the sweep; chord pitch at mid-downstroke and mid-upstroke within 8° of the values of 2.9 at 20%, 50% and 80% of the span; actuator shortening between 9 and 13%; each supracoracoid cable constant in length within 1% as it runs over its pulley; every bone of the wing the same length folded and spread; folded primary fan no wider than 6° and the folded blade of primaries no wider than 0.20 R; wings, tail and tongue clear of body, perch and flower through the whole event; head within 0.01 of its target while the trunk moves 0.03; breathing parts in phase; tail gaps equal; heart period equal to the current rate. And for what is new in this brief: the bare share of the coverage gate at most 0.5% in each of the 18 views of 2.6; every triangle of the animal carrying exactly one leaf id, and every leaf belonging to one system; each leaf and each feather group drawing pixels when it is shown alone; with the separation at 1 and `depth=2`, no two leaves of one system closer than 0.6 of the sum of their bounding radii, and every offset back at zero when the separation is 0; with one part selected and `ghost=0`, nothing but that part drawn; every label, tag, jewel and scale showing at least 60% of its own pixels when its whole layer is drawn and it is viewed along its normal (nothing buried in a neighbour); the text of every label narrower than its canvas, and reading left to right from outside on both flanks and both wings; the calibration table the same within 2° of hue on every backdrop; the HUD ink at a contrast ratio of at least 4.5 on every backdrop.
- Assertions measure geometry and timing read back from the skeleton (angles, distances, clearances, arrival times), never a state flag. A test that only reads a `locked` flag proves nothing.

### 2.16 Seeing every part: the part tree, isolation and separation

The second build could show its ten systems and little else. Its registry was a flat list of 76 components, its plumage was two parts, its exploded view moved ten blocks, and a selection left everything else half visible behind a screen-door pattern of dots. This section replaces all of that.

**The part tree.** Every triangle of the animal belongs to exactly one leaf and every leaf to one system. The tree is the only registry: it feeds selection, the card, the parts list, the labels, isolation and the exploded view. It has three levels: the ten systems of 2.15; groups inside a system where they help (an eye, the reel train, the feathers of the wings apart from their linkage); and leaves. A leaf is one part as a watchmaker would name it on a drawing. It has an id, an anatomical name, a mechanical name, a one-sentence function, a purpose class (2.13), the bone or bones it rides, and a designed direction and distance for the exploded view. Leaf ids are unique in the whole tree, so `select=mantle` needs no path. A paired part is one leaf with a left and a right piece that move as mirror images. Small repeated parts are one leaf together: the fourteen neck links, the twelve flaps of a tongue tip, the screws of a bezel.

The plumage is in the tree as feather groups, never as single plates:

| System | Feather groups, each one a leaf |
|---|---|
| `covering` | sixteen tracts of contour plates: `crown`, `face` (pair), `chin` (it rides the lower bill), `throat`, `nape`, `nape-crescent` (the white band), `neck-sides` (pair), `mantle`, `scapulars` (pair, over the shoulders), `rump`, `breast`, `flanks` (pair), `belly`, `vent`, `upper-tail-coverts`, `under-tail-coverts` |
| `wings` | six groups, each a pair: `primaries` (a fan of ten), `secondaries` (a fan of six), `lesser-coverts`, `median-coverts`, `greater-coverts`, `under-coverts` |
| `tail-fan` | `rectrices` (a fan of ten) |

A single flight feather is not a leaf: the request was for groups, not for a kit of loose feathers. It still has a name. Hovering one shows `P1` to `P10`, `S1` to `S6` or `R1` to `R5` with its side, and when its fan is separated the feathers spread along the fan until each stands clear of the next.

The other leaves follow from the parts lists of 2.6 to 2.11. Each system has at least these, and the whole tree at least 90 leaves:

| System | Leaves, at least |
|---|---|
| `flight-engine` | keel plate, coracoid struts, shoulder sockets with their stroke stops, humeral axles with crest levers, pectoral actuators, pectoral straps, supracoracoid actuators, supracoracoid cables, shoulder pulleys, protractors with pointers |
| `wings` | the six feather groups; arm fairings, forearm rods, fold latches, extension springs, primary spreaders, secondary spreaders, wrist joints with their locks and pitch stops, hand plates with their sockets and jewels |
| `nectar-pump` | upper bill, lower bill, squeeze gate, tongue tubes, forked tips with their flaps, hyoid chains, hyoid tracks, reel sprockets, reel train, travel scale, nectar line, crop |
| `head-shell` | skull frame, head half-shells, eye barrels, corneas, irises with their cam rings, focus lenses with the focus train, retinas, shutters |
| `spine-ribs` | neck chain, neck cables, thorax box, pelvis plate, legs, feet, toe tendons, tarsus ratchets, toe springs |
| `covering` | the sixteen tracts |
| `erector-layer` | neck sleeve, dorsal trunk shell, ventral trunk shell, rump ring, window bezels, racks of the head, racks of the neck, racks of the trunk, zone actuators with their push-rods, zone tags |
| `heart` | atria, ventricles, valve block, valve seats with their leaflets, ember cores, metering needle, aortic arch, rate tag with its pointer |
| `air-sacs` | thoracic bellows, abdominal bellows, keel hinge |
| `tail-fan` | tail hub, spreader plate, fan train, tail cables, `rectrices` |

The base, the perch and the flower are scenery. They are not in the tree and they stay as they are.

**Reaching a part.** A click on the animal selects the leaf under the cursor: the nearest solid part, or, if only ghosted parts lie under the cursor, the nearest of those. The card shows the path of the selection (`wings / primaries`), and a click on a name in the path selects that level. Esc, or a click on the backdrop, deselects. With the plumage complete, a click from outside always lands on a feather group, so the parts inside are reached in three other ways, and all three must work: from the parts list; by hiding what is in the way (X hides the selected part and the next click lands on what was behind it; A shows everything again); and by clicking them through the transparent rest once something is selected. A hidden part is not drawn and cannot be picked.

**The parts list.** A drawer at the side of the HUD, closed until it is asked for (the P key, or `parts=1`) except in Anatomy. It lists the ten systems, and a system opens to show its groups and leaves. Hovering a row highlights that part in the scene, and hovering a part in the scene highlights its row. A click selects. Each row has one small mark that hides or shows its part, and a hidden part is listed dimmed. Nothing more: no search field, no icons beyond that mark. It scrolls inside itself and never covers the animal at 1920×1080.

**Transparent means transparent.** The brief of the second build said "slightly transparent without sorting artefacts", and what it got was a screen-door discard of half the pixels: free, unsorted, and rejected, because half of every surface was still there as a pattern of dots. The look is now defined:

- The selection keeps its full shading and stays opaque.
- Everything else in the tree becomes a ghost: one uniform opacity, 12% by default, set by a slider from 0 (the selection alone) to 40%, and by `ghost`.
- A ghost has no pattern. No dots, lines or dither can be seen at 100% zoom.
- A ghost has no sorting artefacts. At each pixel only the front-most ghost surface counts, so the veil does not grow darker with the number of layers behind it, does not depend on draw order and does not flicker as the camera orbits.
- A ghost behind the selection is hidden by it. A ghost in front of the selection veils it by the ghost opacity and no more.
- Ghosts cast no shadows, take no ambient occlusion and do not bloom (the embers of a ghosted heart glow at the ghost opacity).
- Going in and out of the ghost takes about 0.3 s and never pops.

One way to get this look, offered as a proposal that no build has measured yet: draw the ghosted parts in a second pass into their own half-resolution target with depth writing on, so that only the front-most ghost surface survives; drop the ghost pixels that lie behind the depth of the selection; and blend that target over the scene in the output pass at the ghost opacity. It costs one more pass over part of the scene, and only while something is selected. Measure it (A3), and whatever you build, compare a close-up at 100% zoom with the definition above before you move on.

**Separation.** Each leaf has a designed offset in the exploded view: a direction in the frame of its system and a distance, chosen by hand so that the result reads as a drawing. Parts move the way they would be withdrawn. Feather tracts lift off along the normal of the surface they cover. The fans slide out along the wing and the tail and then spread. Internal parts line up along one or two axes instead of scattering. At `Parts` and amount 1, no two leaves of a system overlap by more than a sliver (the self-test of 2.15 checks their bounding spheres), and at amount 0 everything is back exactly. The offsets are applied in the shader from a small table indexed by leaf, not by moving objects, so breathing and the heart continue while the bird is apart. Labels: at `Systems` each system carries its name; at `Parts`, only the leaves of the hovered or selected system are labelled, so the frame is never covered in text.

**In every mode.** Selection, the ghost, hiding and the card work in all five modes. In Flight the event keeps running around the selection, which is how the supracoracoid cable is watched on its pulley at 1/200. A selection survives a change of mode, and the card is on screen in every mode whenever something is selected. In the second build the card existed only in the Anatomy panel, and a part selected there followed the bird into Flight with nothing on screen to say what it was.

**Checklist.** G2, G3, G5 to G7. **Self-test.** As listed in 2.15.

## 3. Acceptance checklist

This list defines "done". It is also the scorecard used to compare builds. Items marked (changed) or (new) differ from the brief of the second build; every other item, and every id, is as it was.

**A. Runs clean**

- A1. Opens from disk and from a static server with zero console errors and zero console warnings.
- A2. (changed) `selftest=1` reports `"failed":0` with at least 30 assertions. The second build had 56.
- A3. Museum mode averages at least 55 fps at 1920×1080 on the target GPU of 2.3, at full quality. (new) Each of the three macro presets averages at least 30 fps once the governor has settled, and Anatomy with a part selected at least 45 fps. Report every measured number, the governor level it was measured at, and the GPU. If your test browser renders in software, say so and do not lower quality to chase the number.
- A4. At most 300 draw calls, and no allocation inside the frame loop in your own code. Check allocation with a sampling heap profiler that attributes it to call sites; total heap growth alone is misleading. (changed) What three.js allocates by itself is reported, not counted: the second build found its uniform uploads in every frame and a one-off parse of each program on first use. No shader program is created after the first visible frame.
- A5. Resizes cleanly down to 390×844 portrait with no horizontal overflow, and H hides every HUD element.

**B. Reads as a hummingbird**

- B1. The silhouette gate passes at 200 px wide.
- B2. Measured proportions in the debug readout: bill tip to bill base 0.30 to 0.38 BU; wing from shoulder to tip 1.17 to 1.43 BU, with wrist to tip at least 0.80 of it; wing length divided by widest chord 2.5 to 3.2 when spread, and the folded blade of primaries no wider than 0.20 R; head depth divided by trunk depth 0.62 to 0.76, with the visible eye no more than 0.28 of the head depth.
- B3. (changed) The feathers cover the whole animal: in the coverage gate the bare share is at most 0.5% in each of the 18 views of 2.6, and no bare patch is larger than one plate of the face. Nothing but the bill, the eyes and the feet is bare. The covering elements are plates, not beads.
- B4. Two screenshots of the perched bird a few seconds apart show every claw in the same place on the bar while the body has moved.
- B5. None of the known failure modes listed in 2.5 is present.

**C. Colour engine**

- C1. Hue comes from the optical path of the plate (etched thickness and angle) alone: neutral base colour, zero emissive, no bloom on the covering, and the calibration strip runs through its colours in order.
- C2. Orbiting the camera, or moving the key light with `light`, visibly changes the plumage: the hood goes from near black to full blue, green plates turn toward cyan and blue plates toward violet as they are seen more obliquely, and the second row of the calibration strip shows the same shift. (Measured for this brief: tilted 45° away from the viewer, 260 nm moves from green to cyan and 220 nm from blue to violet.)
- C3. The states are clearly distinct, and a frame taken 0.2 s after a change from `calm` to `display` shows the crown and hood already raised and bright while the back and rump are still flat.
- C4. (changed) The readouts are legible at macro distance with the covering ghosted, upright and unmirrored on both flanks, with no text clipped, and they match the shader values.
- C5. (changed) The covering toggle ghosts the plumage and reveals the actuation layer moving in step with the colour.

**D. Second ability**

- D1. Perched and idle, the tongue stays inside the closed bill apart from an occasional single flick. Docked at the flower it licks 15 times a second: the tongue leaves the bill flat, its tips fork and its fringes open only inside the nectar, the chamber level falls one step per lick and the crop level rises one step per lick.
- D2. Hyoid chain travel equals tongue protrusion, the tongue never leaves the bill unless the bill tip is docked, the reel train turns with it at its tooth ratios, the eyes are stacked lenses whose parts shift with camera parallax, and nothing in the head is emissive.

**E. Signature event**

- E1. Phases occur in order with the specified durations at real time, and the event cannot start without its interlock.
- E2. At 1/200 speed the shortest phase can be inspected, and each of these sub-events is visible: the primary fan opening out of the folded blade (half open at about `t=0.005`), the wrist reaching its stop, the wing turning over tip first at the front of a stroke, the toes opening, and (changed) the supracoracoid cable running over its pulley, watched with the flight engine selected and the rest transparent while the event runs.
- E3. The bird leaves the perch, reaches the flower, drinks, flies backward to the perch, lands and folds its wings, and the cycle repeats.

**F. Body**

- F1. Breathing: keel, bellows, breathing seam, belly plates and tail move together, at 4.2 Hz in `calm`, faster in `display` and `alarm`, and in bursts with long pauses in `torpor`.
- F2. Flight: in slow motion the forearm leads the hand through each reversal, the body bobs with each stroke while the head stays still (`?mode=flight&t=1.0` and `&t=1.1` show the bill tip and the eye in the same pixels), and in backward flight the stroke plane tilts rearward while the tail swings forward and fans.
- F3. Long appendages: the wings fold and unfold through real joint angles and never pass through the body, the tail or each other; the tail fans and closes with equal gaps; the tongue runs out and back without leaving its path.
- F4. (changed) The heart is seen through the thorax windows of the shell as soon as the covering is ghosted, and from every side when it is selected. It changes tempo with mode and state and is the only source of bloom.

**G. Modes and HUD**

- G1. Keys 1 to 5 switch modes with smooth transitions, and the time-scale slider works in every mode.
- G2. (changed) The part tree: at least 90 leaves, every triangle of the animal in exactly one of them, each with anatomical name, mechanical name, function and purpose class, and every leaf, group and system selectable both from the parts list and by clicking.
- G3. (changed) Exploded: at `Systems` the ten systems separate along designed axes; at `Parts` every leaf stands clear of its neighbours, the plumage in its 23 feather groups and each fan with its feathers spread; a selected system opens alone while the rest turns transparent. It stays recognisable and re-assembles.
- G4. Follow-cam and free orbit both work during the signature event, (changed) and the follow-cam keeps the feathers of the right wing in frame in every phase: folded, unfolding and beating.
- G5. (new) Transparent means transparent: with a part selected, the rest is one uniform veil at the chosen opacity (12% by default, 0 to 40%), with no pattern of dots or lines at 100% zoom and no sorting flicker while orbiting; the selection keeps its full shading; at opacity 0 only the selection is drawn. This works in all five modes, and the card names the selection in each.
- G6. (new) Every part can be reached without luck: from the parts list; by hiding what is in the way (X) and showing it again (A); and by clicking through the transparent rest. No leaf is invisible when it is shown alone.
- G7. (new) The plumage comes apart in feather groups and never plate by plate: each of the 23 groups can be selected, hidden and separated on its own, and lifting one off shows what lies under it.
- G8. (new) Backdrop: `studio`, `charcoal`, `ivory`, `slate`, `moss` and any hex colour, from the swatches, the B key and `bg`. The plumage, the porcelain and the calibration strip measure the same on all of them, and the HUD stays legible on each.

**H. Craft**

- H1. At macro distance, at least 8 of the 10 detail types of 2.13 can be found, (changed) each with the layers above it ghosted or hidden where it lies under them, and none of them buried in the part it sits on.
- H2. Every gear belongs to a working train, and nothing visible lacks a registry purpose.
- H3. (changed) The lighting reads as museum photography on every backdrop: the shell material as specified in 2.4, controlled highlights, no blown-out areas, restrained post-processing.

## 4. Milestones

Work in this order. Each milestone has a gate. Verify the gate in a real browser before starting the next one, and record fps, draw calls and triangles on the target GPU in `PROGRESS.md` at every gate, so a milestone that costs too much is fixed before the next one starts. From M2 on, record the frame rate at `cam=macro-plumage` as well.

| # | Milestone | Gate |
|---|---|---|
| M0 | Scaffold: page, renderer, studio environment, backdrop with its colours, support, loading state, test hooks (`debug`, `cam`, `bg`, the `READY` line) | A1, G8 on the empty studio, plus the frame rate of the empty studio with the full post chain |
| M1 | Skeleton and silhouette: parametric body, head masses, limbs and contact parts on the support, long appendages in rest pose, flat materials; the part tree exists from here on, and every piece of geometry names its leaf | B1, B2, B4, and every triangle built so far in one leaf (`tree=1`). Do not continue until these pass |
| M2 | Covering and colour engine: carrier shell, covering over the whole animal in its feather groups, colour material, calibration, zones, states, changes | B3 in all 18 views, C1, C2, C3, and the frame rate at `cam=macro-plumage` |
| M3 | Life: second ability, breathing, posture and locomotion, contact, appendage behaviour, heart | D1, D2, F1 to F4 |
| M4 | Signature event: trigger object, mechanism parts, phases, time scale, follow-cam | E1, E2, E3 |
| M5 | Modes and parts: Anatomy with the parts list, selection with the rest transparent, hiding, Exploded at both depths, colour mode, HUD | G1 to G7, C4, C5 |
| M6 | Craft: macro detail, post-processing, lighting, performance | H1, H2, H3, A3, A4, A5 |
| M7 | Full pass over section 3, then the evidence set in one run from the final file, then the report | every item |

If the empty studio at M0 is already under 60 fps on the target GPU, report it then: nothing added later will make it faster.

## 5. Evidence set

Capture these views at 1600×900 as the final evidence. Shots 1 to 12 are those of the earlier builds, so results can be compared side by side; shots 13 to 26 show what is new in this brief.

1. `?silhouette=1&cam=side`
2. `?cam=side&hud=0`
3. `?cam=threequarter&hud=0`
4. `?cam=macro-plumage&debug=1`
5. `?calib=1`
6. `?mode=iridescence&mood=calm&cam=side&hud=0`
7. `?mode=iridescence&mood=display&cam=side&hud=0`
8. `?mode=flight&t=0.005&cam=macro-wing&hud=0` (the right wing half unfolded: primary fan about half open, wrist halfway to its stop, latch released)
9. `?mode=flight&t=0.0622&cam=side&hud=0` (the second stroke of the leg thrust at its rear reversal: both wings raised over the back, feet still locked on the bar)
10. `?mode=exploded&explode=1&cam=threequarter`
11. `?mode=anatomy&select=wings`
12. `?selftest=1&debug=1`
13. `?coverage=1&cam=side`
14. `?coverage=1&cam=top`
15. `?coverage=1&cam=front&look=60`
16. `?coverage=1&mode=flight&t=1.0&cam=threequarter`
17. `?cam=top&hud=0` (the back, closed from crown to tail)
18. `?mode=anatomy&select=heart` (the heart alone, the rest transparent)
19. `?mode=anatomy&select=mantle` (one feather group selected)
20. `?mode=anatomy&hide=mantle,scapulars&cam=top` (two feather groups lifted off, and what lies under them)
21. `?mode=exploded&explode=1&depth=2&cam=threequarter` (every part clear of its neighbours)
22. `?mode=exploded&explode=1&depth=2&select=wings` (one system opened into its parts, the rest transparent)
23. `?mode=flight&t=0.0622&select=flight-engine&cam=macro-wing&hud=0` (the cable on its pulley during the event)
24. `?bg=ivory&cam=threequarter` (the HUD in its dark ink)
25. `?bg=charcoal&cam=threequarter&hud=0`
26. `?bg=slate&cam=side&hud=0`

For shots 8 and 9 the named sub-event is what counts. If the given `t` does not show it, move `t` and report the value used. (In the first build a time specified as mid-phase fell about 20 ms after the sub-event worth showing. In the second build `t=0.012` showed the fan already 94% open, and half open was at 0.0045.)

</specification>

<working_protocol>
**Verify in a real browser.** A 3D page that passes its logic tests can still render a blank or wrong picture, so screenshots are part of the work. After every milestone, serve the folder (for example `python3 -m http.server 4173`), load the page with the URL parameters of 2.15, read the console, capture screenshots, and look at them yourself against the proportion sheet and that milestone's gate. Use whatever browser tooling you have: a connected browser, Playwright, or headless Chrome from the shell. Software WebGL flags such as `--use-angle=swiftshader --enable-unsafe-swiftshader` are enough for screenshots, but frame rate is measured on the real GPU. If you truly cannot run a browser, say so plainly and mark the visual items as unverified instead of passing.

**Look for the failures that tests do not see.** In the first build every one of these happened while the self-tests passed: a part built in the wrong space and therefore invisible; a state flag set while the parts were not in that position; an opening that stayed shut because the shell did not follow the bone; inverted normals on revolved surfaces; detail parts punching holes in the covering; pale seams where plates overlap; a mechanism too thin or too hidden to read; an animation still running while time was frozen; a camera preset that missed its subject. Check each screenshot for them. In the second build all of these happened while 56 self-tests passed: a label whose text was clipped by its canvas, mirrored on one flank and hidden by the tag it was printed on; labels and jewels modelled inside the feather shafts; racks and tags inside the neck sleeve; a rigid part skinned to one bone of a bending chain, which came out through the plumage when the neck turned; pale seams between the rows of plates on a turned neck; a follow-cam that looked at the floor while the wing was folded; a hand-built frame that was left-handed, which turned every lathed surface of the flower inside out; a selection made in one mode that followed the bird into another with nothing to name it; and a mechanism that could not be seen at all in the mode that was meant to show it. Each was found by looking at a close-up, and most of them by going to look at one particular part. So visit every leaf of the part tree once, alone and in place, before you call a milestone done.

**Capture the evidence from the file you deliver.** In the second build the evidence set was captured and the code then changed, so for a while the screenshots in the repository did not come from the committed file; one close-up was framed while the head was in the middle of a jump, and one caught the eye in the middle of a blink. Capture the whole set in one run after the last change to the code, pause the simulation before you frame a close-up, and look at every image again. A frame rate read in a headless capture is not a measurement: measure in a headed window on the real GPU, with vsync off, and say so.

**Treat the self-tests as checks, not as the target.** `?selftest=1` is this project's test suite. When an assertion fails, fix the cause. Do not delete or loosen an assertion to make it pass, because that would hide a real defect.

**Track state on disk.** Keep `PROGRESS.md` (milestone status, decisions taken, architecture and module contracts, known gaps) and `checks.json` (one entry per checklist id with `not_started`, `failing` or `passing`, plus the evidence). If git is available, commit at each milestone gate. If your context is compacted or you resume in a new session, start by reading this brief, `PROGRESS.md` and `checks.json`, then load the page once before you change anything.

**Split work only after the contracts exist.** If you use parallel agents, start them after M1 passes: one module file per mechanism, and one integrator who owns the core, the build and the gates. In the second build three mechanisms (heart, eyes, breathing) were built by parallel agents against the written contracts and needed only small patches when they were integrated.

**Stay inside the specification.** Build everything it asks for, completely. Where it is silent, choose the simplest option that serves the priorities in 2.2 and record the decision in `PROGRESS.md`. Do not add features it does not ask for.

**Keep going until it is finished.** Do not pause for plan approval or between milestones, and do not end a turn with a list of remaining work or an offer to continue: do the next part. Work through ordinary obstacles (an error, a timeout, a failing tool) by diagnosing them and trying another route. Stop only for a real blocker that needs me, such as a permission you cannot obtain or a contradiction in this brief.

**Clean up.** Before the final report, remove scratch scripts and temporary files. Keep the evidence screenshots, the sources and the build script.
</working_protocol>

<definition_of_done>
You are done when all of this is true:

1. Every item of the acceptance checklist in section 3 is verified in a browser, or is listed in the report as not done, with the reason.
2. `index.html?selftest=1` logs `SELFTEST` with `"failed":0`.
3. The console shows zero errors and zero warnings on load and in all five modes.
4. The 26 evidence screenshots of section 5 exist, were captured in one run from the delivered file, and you have looked at each one.
5. At 390×844 there is no horizontal overflow, and H hides the HUD.
6. In the coverage gate, none of the 18 views of 2.6 shows more than 0.5% bare.
7. Every leaf of the part tree has been shown alone and looked at.
</definition_of_done>

<final_report>
Finish with a report in Spanish, written for someone who did not watch the run. Lead with the result. Then give a table of every checklist item with pass, fail or unverified and the evidence for it, the decisions you took where the specification was silent, deviations and why, known gaps, and how to open the page. Open the result with the three requests of the introduction: for each, what was built and which evidence shot shows it.
</final_report>