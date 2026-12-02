<context>
You are building Chamaeleo Mechanica, an interactive Three.js anatomical study of a mechanical chameleon, delivered as one self-contained `index.html`.

You start with nothing but this message: no earlier code, no reference images and no other files. An earlier model already built this piece once, from the first version of this brief. You cannot see that build, so what it measured, what worked in it and where it fell short are written into this brief. Your job is to build it again from zero and make it clearly better.

The result is judged the same way as the first build, and against it, on three things: the acceptance checklist in section 3, how the piece looks in a five-second screen recording, and whether the mechanisms are true to how a chameleon really works. Visual craft and real verification therefore matter more than how fast you finish.

Five kinds of text were added to this brief after the first build, and each one is labelled. Text that carries no label is the original brief.

- "Corrected after the first build" marks a correction the first build proved. Follow it.
- "New in this version" marks a requirement added to define what better means. Follow it.
- "First build" marks a fact about that build: what it measured or how it was made. Where it describes a convention, such as the camera presets, match it so that the two builds can be compared.
- "Observed" marks something seen in the first build's pictures or in photographs of the real animal. Use it to judge your own pictures. It does not override a number in this brief.
- "Suggested" marks advice you may ignore.

Sections A to H of the checklist and evidence shots 1 to 12 are word for word those of the first build's brief, so the two builds can be compared item by item. Section I and shots 13 to 16 are new.

This is meant to be a showpiece. Go well beyond a basic implementation: build every mechanism and interaction the specification describes, and put real effort into how it looks and moves.
</context>

<how_we_communicate>
Write to me in Spanish (questions, progress notes, the final report). Code, comments, UI text and in-scene labels are in English.
</how_we_communicate>

<open_decisions>
Three decisions were left open by the first build, and they are mine to take. Each has a default, which is what this brief already says. Ask me about all three once, in your first message, and start work without waiting. If I answer later, apply the answer then. In the final report, say which defaults you used.

1. Which machine judges the frame rate? Default: what A3 says, "a laptop GPU". Measure on the real GPU you have and name it. Evidence: the first build was measured on Intel UHD integrated graphics (Comet Lake) at 1920×1080 and reached 17 to 19 fps at full quality and about 29 fps after its quality governor. A3 asks for 55.
2. May the quality governor go below pixel ratio 1? Default: no. It stops at 1, as 2.3 says. Evidence: that test already ran at device pixel ratio 1, so the governor's two pixel-ratio steps had nothing to lower. Forced to pixel ratio 0.5, a quarter of the pixels, the page reached 60 fps. Nothing between 1 and 0.5 was measured.
3. Keep the stance of 2.5, or lower the animal? Default: keep it, with the top of the branch 0.33 below the spine line, ±10%. Evidence: built to 0.33, the belly of the first build rode 0.176 SVL above the branch, a little over three branch diameters, and its limbs read as stilts. (SVL, snout tip to vent, is the unit of 2.5.) In three photographs of resting males (section 7) the belly sits close to the branch with the limbs folded. No photograph of a walking male was found, so the photographs do not settle it. Under the default, the shape of the limbs has to cure the stilts on its own (I2).
</open_decisions>

<environment>
- If you have a filesystem and a shell (for example Claude Code), work in the current directory and create `index.html` at its root.
- If you are in a chat-style environment without access to my folder, the deliverable is the `index.html` file itself: I will download it and open it locally in Chrome. Preview or publish it as well only if it loads unchanged there.
- If your environment cannot reach the CDN, install the same Three.js version from npm and test against that local copy, but keep the pinned CDN URLs in the delivered file.
- No reference images come with this brief. Section 2.5 gives every number in words, and section 7 describes what photographs of the real animal show, with links to them. If your environment can open web pages, look at those photographs before you model anything. Download a file only after I say yes. If I do attach images or put them in `refs/`, look at them first.
- If this brief is a file in the workspace, it is the source of truth: re-read the relevant section at the start of each milestone. If you received it only as a chat message and you have a filesystem, save it verbatim as `BRIEF.md` first.
- Keep scratch tooling (screenshot and measurement scripts, their dependencies, their working output) in a single folder, either git-ignored inside the project or the temporary folder your environment provides, and never write anywhere else on the disk. The evidence of section 5 is not scratch.
- New in this version: if the working folder already holds an `index.html`, a `PROGRESS.md` or a `checks.json` from another build, do not adopt them and do not overwrite them. Tell me, and work in a new empty subfolder.
</environment>

<specification>

## 2. Specification

### 2.1 What this is

Chamaeleo Mechanica is an interactive Three.js anatomical study of a mechanical chameleon. It is not a robot shaped like a lizard. Every biological structure of a real chameleon is translated into a functional mechanism, and the animal's three signature abilities (photonic colour change, independent turret eyes, the ballistic tongue) are each rebuilt as a machine that really works on screen.

Materials: ivory porcelain, polished and brushed titanium, rose gold, brass, black enamel, smoked sapphire glass, ultra-thin etched photonic glass, amber glass.

Mood: a lost scientific instrument from an impossible museum. Patient, precise, uncanny, capable of sudden violence in a single frame. It should feel like a collaboration between a natural-history museum, a Swiss watchmaker, a photonics laboratory and a luxury scientific-instrument maker. First reaction: "That's beautiful." Second reaction: "Wait… that's actually how a chameleon works." Any five seconds of screen recording, from any angle, should be worth posting.

### 2.2 Priorities

When time, performance or complexity force a trade-off, protect these in order:

1. It reads as a chameleon: silhouette, proportions, posture, skin over the whole animal.
2. It runs clean: no console errors or warnings, smooth frame rate.
3. The three signature mechanisms work and are truthful: photonic skin, turret eyes, ballistic tongue.
4. The five modes work end to end.
5. Macro-scale detail.

Cut from the bottom. Never ship a stub: if something is not finished, leave it out of the scene and the HUD and list it in the report.

### 2.3 Deliverable and technical constraints

- One self-contained `index.html` (inline CSS and one inline `<script type="module">`). It must run when opened directly from disk and when served by a static server. Corrected after the first build: the file may be generated from separate source files by a small build script, as long as the delivered file is self-contained and the sources and the script stay in the repository.
- Three.js r187 through an import map, pinned exactly:
  `"three": "https://cdn.jsdelivr.net/npm/three@0.187.0/build/three.module.js"` and `"three/addons/": "https://cdn.jsdelivr.net/npm/three@0.187.0/examples/jsm/"`.
- No other libraries. No external models, textures, fonts or HDR files. All geometry is procedural and all textures are generated on canvas.
- `WebGLRenderer` (WebGL 2), not WebGPU, so the post-processing addons below apply as they are.
- Use the API of this exact version, not memory. Example: in r187 `iridescenceThicknessRange` is deprecated in favour of `iridescenceThicknessMinimum` and `iridescenceThicknessMaximum`, and a deprecation warning counts as a console warning. When unsure, read the r187 documentation or source. Corrected after the first build: two more APIs write a console warning in this version. `THREE.Clock` warns that it is deprecated, so use `THREE.Timer`. `PCFSoftShadowMap` warns that it has been removed, so use `PCFShadowMap` with a shadow radius.
- `MeshPhysicalMaterial` for every visible surface of the animal.
- Performance budget: 60 fps target at 1920×1080 on a modern laptop. Pixel ratio capped at 2. At most 300 draw calls and 1.5 million triangles in Museum mode. Repeated parts are instanced (scales, gear teeth, rivets, rib segments, perforations, bellows). Transmission on at most 6 hero meshes (lens elements, amber glass). No geometry or object allocation inside the frame loop. If the average frame time stays above 20 ms for 2 s, step quality down (ambient occlusion off, then pixel ratio 1.5, then 1) instead of dropping frames. Corrected after the first build: after pixel ratio 1, a fourth step replaces transmissive glass with equivalent plain transparent glass. On a display that is already at pixel ratio 1 the two pixel-ratio steps do nothing, so the governor is not a plan for a slow GPU (see open decisions 1 and 2). New in this version: when the URL carries any parameter of 2.15, the governor waits 10 s after the `READY` line before its first step, and every evidence shot is taken inside those 10 s, so the shots always show full quality. A page opened without parameters is not delayed.
- First build, measured on Intel UHD integrated graphics at 1920×1080 and device pixel ratio 1: 17 to 19 fps at full quality, about 29 fps once the governor had turned ambient occlusion off and swapped the glass, and 60 fps when forced to pixel ratio 0.5. Script time was 5.6 ms per frame, so it was bound by fill rate, not by draw calls or script. The transmission pre-pass was its most expensive feature: it draws the opaque scene again, and keeping instanced sets out of it removed about 1.2 million triangles per frame. It also shows only opaque objects through glass, so a transmissive part placed behind another one is not seen. New in this version: treat fill rate as a design input from M0. Measure the empty studio with a first version of the post chain before you build anything else, make every full-screen pass earn its place, and decide how glass is drawn before you build the eyes and the heart.
- New in this version, how the frame rate is measured: open Museum mode at 1920×1080, wait until the governor has settled, then average over at least 10 s. Report the figure at full quality, the settled figure and the governor steps that were active. A3 is judged on the settled figure. First build: it took six samples of 2 s each, starting 2 s after load, so they spanned the governor's steps: the first gave the full-quality figure and the last the settled one.
- Fully responsive, designed first for 1920×1080. Handles resize, pauses when the tab is hidden, and shows a readable message if WebGL 2 is unavailable.
- A minimal, elegant loading state while the procedural build runs.
- An inline SVG favicon as a data URI, so a static server never logs a 404.

### 2.4 Rendering and lighting

- A museum photography studio. Seamless cyclorama backdrop in a neutral dark warm grey (not pure black, not blue). A soft raking key light that moves slowly, so highlights travel across metal, glass and porcelain and the iridescence breathes. A soft fill, a rim light, and soft contact shadows on branch and backdrop.
- Image-based lighting is required for metal and glass to read. Build a small procedural studio environment (softbox panels) and convert it with `PMREMGenerator`.
- Post-processing, restrained: `RenderPass`, subtle ambient occlusion (`GTAOPass`), bloom on emissive components only, `OutputPass`, then SMAA or FXAA, plus an extremely faint vignette. No chromatic aberration, no film grain, no lens flares. Bloom must be truly selective: the amber heart blooms, and specular highlights on metal and on scales do not. The chain may be wired by hand instead of through `EffectComposer` when that saves full-screen passes, as long as the passes are the ones named here. First build: ambient occlusion from depth only at half resolution was enough, bloom was made selective by rendering the emissive layer into its own depth-tested mask, and `NeutralToneMapping` kept the porcelain ivory.
- Tone mapping and exposure chosen so that porcelain reads as ivory, neither grey nor blown out.
- Material character: porcelain with a subtle clearcoat. Black enamel deep and glossy. Rose gold and brass for joints, linkages, springs and precision parts. Brushed titanium for load-bearing structure. Smoked sapphire for optics. Amber glass for the heart. Tiny bevels, machined edges, screw heads, jewel bearings, seams, engraved measurement marks.
- Not steampunk. No random gears: every gear belongs to a named gear train with a driver and a load, meshing gears counter-rotate, and speeds follow tooth counts.

### 2.5 Anatomy: proportions and silhouette

Reference species: the panther chameleon (Furcifer pardalis). The numbers below are the numeric ground truth in side view. Section 7 describes what photographs show of surface, posture and colour. If I provide reference images (attached to the message or in `refs/`), study them before modelling.

Unit: SVL (snout tip to vent) = 1.00. First build: this brief sets no real-world size, and its self-tests treated one thousandth of SVL as a millimetre. Station `s` runs along the body from the snout tip (0) to the vent (1). These are starting values, ±10%, to refine by eye against the photographs of section 7:

| Station s | What | Depth (back to belly) | Width |
|---|---|---|---|
| 0.00 | snout tip, blunt | 0.05 | 0.04 |
| 0.16 | eye centre | 0.20 | 0.13 (0.19 across the turrets) |
| 0.27 | casque apex, a low wedge 0.08 above the brow | 0.30 | 0.11 |
| 0.34 | nape (no thin neck: the head merges into the shoulders) | 0.24 | 0.11 |
| 0.60 | deepest point of the trunk | 0.36 | 0.15 |
| 0.92 | pelvis | 0.20 | 0.10 |
| 1.00 | vent and tail base | 0.14 | 0.08 |

The spine line is the horizontal reference line of the side view, at about the height of the mouth line. It is a drawing reference, not the titanium spine of 2.10. First build's reading, which the outline of section 6 follows: at the deepest point of the trunk the back is 0.206 above the spine line and the belly 0.154 below it.

- Trunk: laterally compressed like a leaf (about 2.4 : 1), back arched with its peak at s ≈ 0.58, belly gently convex.
- Head: 0.30 long. Eye turrets 0.10 in diameter, bulging 0.03 beyond the cheek. The mouth line runs from the snout tip back to below the eye. A small gular crest under the chin. New in this version: the gular crest is a low row of small cones on the midline under the chin, none taller than the teeth of the dorsal crest. The "tines hanging from the jaw" of the list below are long prongs on the jaw rim, and they stay forbidden.
- Tail: 1.35 long measured along its curve, so longer than the body. It is the continuation of the body, not an attachment. It leaves the pelvis in line with the back, 0.14 deep at its base (about 0.38 of the deepest trunk), and tapers smoothly to 0.012 at the tip. Rest pose: the first ~36% is a sweeping lead-in arc heading back and down. The rest is a flat coil in the sagittal plane, each turn nested inside the previous one with a gap of about 20% of the local thickness, roughly 0.28 across, hanging beside the branch and below it. Corrected after the first build: a coil lying exactly in the sagittal plane would pass through the branch. The first build rolled the coil plane 17° about the tail base and hung the coil on the side that `cam=side` looks at. Do the same.
- Limbs: four, slender but not wire-thin. Upper and lower segment ≈ 0.19 each, ≈ 0.05 thick at the top tapering to 0.03. Shoulders at s ≈ 0.40 and hips at s ≈ 0.90, low on the flank. Limbs are held under the body, elbows pointing back and knees pointing forward.
- Feet: two opposed toe bundles that clasp the branch like tongs. Fore feet have 3 inner and 2 outer toes, hind feet 2 inner and 3 outer. Each toe ends in a small claw.
- Dorsal crest: a low serrated row, teeth ≈ 0.015 tall at the shoulders and shrinking toward the tail.
- Perch: a slim branch, 0.055 in diameter, its top 0.33 below the spine line, on a discreet brass stand. It extends at least 1.8 ahead of the snout (room for the strike) and 0.3 behind the hind feet (room for the tail to wrap). See open decision 3.

Known ways this brief goes wrong, seen in attempts made before the first build. Avoid all of them: an egg-shaped or dome-shaped body; a thin, short tail stuck on the lower rump; a sail-sized casque or a beak-like head; scales as beads or spheres; skin on the torso only; wire legs with bird claws standing on the branch instead of gripping it; oversized dorsal spikes; tines hanging from the jaw; glowing scales.

Observed in the first build, which marked every item of sections B to H as passing and still showed all of these. Avoid them too: eye turrets that are bare pale domes with a dark dot and read as googly eyes; limbs that are straight tubes joined by balls and read as stilts; feet that are small metal clips and shrink to knobs in the silhouette; a smooth head with no ridges and no visible gular crest; scales covering almost everything like sequins, so that porcelain, titanium and brass barely appear; cutaway windows that are rectangles with ragged edges, like stickers; a heart that is a flat rectangular orange glow, like a lit window; scale plates that turn into flat, low-polygon, almost black shapes at macro distance; a red that is only salmon; Stress blotches that look like missing colour, and open breathing seams that look like gold straps; a perch that is a plain cylinder on thin rods; a backdrop that splits into wall and floor at the branch line; even, flat light on the animal; an exploded view in which the trunk stays one closed mass. These are scored through section I. B5 covers only the list above.

Silhouette gate: `?silhouette=1` renders the animal and branch flat black on white in side view. Before adding any detail, check that at 200 px wide it is unmistakably a chameleon and that the tail, limb and head points above hold. Iterate until it does. New in this version: "200 px wide" means the 1600×900 screenshot scaled down to 200 px wide. `silhouette=1` uses the side camera unless `cam` says otherwise.

### 2.6 Construction: one parametric skeleton, five layers

Generate everything from one parametric definition: an axial curve from snout to tail tip plus the depth and width profile above. Place every part by sampling it. This keeps the layers aligned and makes the exploded view coherent. Pose the tail from per-segment joint angles: compute the rest coil once, then animate with a coil factor (0 straight, 1 rest) and a wrap target, never by re-fitting segments to a hand-drawn spiral. Section 6 describes the architecture that kept the first build inside its budget.

Layers, from inside to outside:

1. Skeleton (titanium): skull frame, vertebrae, ribs, limb bones, tail segments.
2. Organs: tongue launcher (throat), amber oscillator (chest), bellows lungs (flanks), drive trains.
3. Actuation: micro-bellows and cam followers under the skin, and a brass capillary manifold along the spine.
4. Carrier shell: porcelain carrier plates (skull shell, casque, overlapping flank plates on sliding rails), flexible mesh at the neck and gular pouch, sleeves on the limbs, rings on the tail segments.
5. Photonic skin: scale plates mounted on the carrier shell.

Corrected after the first build: read literally, layer 3 would be hidden inside the opaque carrier shell, and neither the scale fade of 2.12 nor the readouts of 2.7 could show it. First build's reading, which satisfied C4 and C5: the zone actuators, their capillaries and the manifold sit on the outer face of the carrier shell, directly under the scale plates, so fading the scales reveals them. Each zone actuator also shows through a small window in the scale layer, ringed by a collar of plates and closed by an enlarged plate that slides aside when the camera comes close enough to read the gauge.

Skin coverage: scales cover head, neck, trunk, limbs and tail, at least 70% of the visible surface in Museum mode. Deliberately bare: the casque crest and jaw rims, joints and knuckles, lens stacks, claws, cutaway windows, and the gaps that open between flank plates while breathing. Corrected after the first build: the eyelid shell of 2.8 is not in this list, so it carries scales like the rest of the head, and bare porcelain belongs only at the rim of its aperture. It should read as a skinned creature with mechanical reveals, not as a skeleton wearing a jacket. Corrected after the first build: fasteners, gauges and labels mount on bare carrier. Placed among the scales, they punched holes in the scale array. First build: coverage was measured as the share of the animal's visible pixels that are scale pixels, in the current view, and it was 78 to 80%. Observed: at that coverage its instrument materials all but disappeared. New in this version: this brief sets a floor for coverage and no ceiling, so stay near the floor and let I4 decide.

Scale plates: thin, slightly domed rounded hexagons (thickness at most 10% of the diameter), tiled with a slight overlap and oriented to the surface. About 0.014 across on the flanks and 0.007 on head, limbs and tail. Between 8,000 and 16,000 instances in total. First build: 15,707 plates of 12 triangles each stayed inside the triangle budget. Their dome was 1.8% of the width, shaped in the fragment shader, and at macro distance they read as flat octagons with bright rims.

### 2.7 Photonic skin: the colour engine (centrepiece)

Real mechanism: chameleons change colour by tuning the spacing of guanine nanocrystal lattices in their skin cells (a closely packed lattice reflects blue-green, an expanded lattice reflects yellow, orange and red), and they darken with a separate pigment layer (melanophores). Translate both.

- Colour channel: every scale carries a thin-film stack. Its hue comes only from physically based thin-film interference (`iridescence`), with per-scale film thickness in nanometres as the animated parameter. The base colour is one neutral grey for all scales, emissive is zero, and no hue is ever written into a colour.
- Shutter channel: a "melanophore shutter" under each plate, from 0 to 1, that only scales neutral reflectance and interference strength. It is needed for Stress and for dark swatches. It can never add hue. First build's reading: 0 is open and 1 is closed. A pale scale, as in the lateral stripe and the Stress blotches, has the shutter open, weak interference and a rougher, broadband reflection, so pale areas are pale scales and never missing ones.
- Verified starting point for r187 (keep it or improve on it): `metalness: 1`, a neutral base colour at about 30% linear reflectance, `roughness` ≈ 0.2, `iridescence: 1`, `iridescenceIOR: 2.0`. With these values a film of 220 nm reads blue, 240 to 250 teal, 260 green, 280 yellow, 290 orange and 300 to 310 red. Outside 220 to 310 nm the cycle repeats through magenta and violet, so keep every mood inside that one order. A mirror-bright base washes the colour out, and a plain dielectric base makes it too dim. Corrected after the first build: the hues are as stated, but with the 30% base the red end is pale. The first build read this table back from its own shader, as film thickness in nm, then hue at normal incidence, then hue at a 60° view: 200 nm, 299°, 12°; 210 nm, 251°, 338°; 220 nm, 210°, 306°; 230 nm, 196°, 263°; 240 nm, 181°, 217°; 250 nm, 166°, 203°; 260 nm, 133°, 189°; 270 nm, 83°, 174°; 280 nm, 59°, 159°; 290 nm, 40°, 117°; 300 nm, 19°, 77°; 310 nm, 354°, 57°; 320 nm, 334°, 43°. On its calibration card the swatches at 300 and 310 nm looked salmon and pink, and its Display read copper and blue. Measure your own strip before promising the saturated reds of Display, and choose every mood and swatch from your measured table.
- Per-instance thickness is not built in: `MeshPhysicalMaterial` reads the thickness from a uniform. One pattern that works in r187:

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

  Recommended data flow: static per-instance attributes (zone id, phase inside the zone, jitter) plus a small per-zone state array (thickness, shutter) that is updated each frame and read in the shader. A colour wave then costs about a hundred uniform writes, not sixteen thousand attribute writes.
- Calibration: `?calib=1` shows a strip of plates stepping through the working range. Build your thickness-to-colour table from the actual shader output, and its inverse for Camouflage. First build: its card stepped from 200 to 320 nm in steps of 10 nm, in four rows of shutter value (0, 0.40, 0.80 and 0.95), with the thickness and the measured hue printed under each plate. It read the card back at normal incidence for the table, and again averaged over all orientations for the whole-body colour that Camouflage inverts. Its moods stayed inside 226 to 297 nm.
- Grazing angles must visibly shift the hue toward blue as the camera orbits. This falls out of the physics. Do not fake it and do not suppress it.
- Zones: on each side at least 24 on the trunk (for example 12 axial bands × 2 rows), plus at least 4 on the head, 8 on the tail and 2 per limb. Each zone has an actuator, a micro-bellows and cam follower whose extension sets the lattice spacing. The displayed thickness follows the actuator with lag (time constant ≈ 0.4 s, with slight variation between zones). Colour is never set directly.
- Waves: a mood change starts at the head and travels to the tail tip at about 0.8 SVL per second. Limbs follow their attachment point with extra delay, and the left and right flanks run slightly out of phase. It is never a global tint.
- Pattern: panther-style vertical bars along the trunk, a pale lateral stripe at mid-flank, and spots on head and limbs. All of it is produced by per-zone and per-scale offsets in thickness and shutter (the pattern is a phase map), with a strength that depends on the mood.
- States:
  - Calm: cool greens and teals, slow drift.
  - Camouflage: approaches the selected background swatch. Offer six swatches inside the reachable gamut. The backdrop takes the swatch colour. First build: browns and reds were not reachable as whole-body colours inside its working range of 226 to 297 nm, so its six swatches were greens, teal, ochre and blue.
  - Display / Courtship: saturated oranges, reds and blues with strong banding and faster waves.
  - Stress: dark, desaturated, high contrast (shutters mostly closed, pale stripe and blotches), with larger and faster breathing. Observed in the first build: the pale blotches read as missing colour rather than as pattern.
- Readouts: each zone actuator carries an etched label with the live lattice spacing in nanometres, legible at macro distance and matching the shader value. Use canvas-texture labels, refreshed at most 10 times per second and only for zones near the camera.

### 2.8 Head

**Turret optical assemblies.** Two independent conical turrets, each on its own two-axis gimbal (yaw ±90°, pitch ±45°). Each has a conical porcelain-and-titanium eyelid shell with a tiny central aperture; a smoked sapphire outer lens, which is the focusing element like the real cornea; behind it a negative lens, as in the real chameleon eye; a miniature iris diaphragm; concentric brass focusing rings; and internal reflective elements. The eyes scan independently: each makes its own fast saccades and holds, never in sync. On detecting prey, both slew and converge on it, and the focusing rings twist to measure distance by focus. Show the measured range on an engraved ring scale. Internal reflections shift with camera parallax because the lens stack is real stacked geometry. The eyes never glow like LEDs. Corrected after the first build: the eyelid shell carries scales (see 2.6). Left bare, it read as a pale dome with a dot. First build: with transmission on, the negative lens could not be seen through the cornea, because the transmission pass shows only opaque objects through glass. New in this version: draw the lens stack so that every element can be seen from outside.

**Casque and cranial housing.** A thin porcelain casque over a titanium lattice. Narrow cutaway windows reveal the eye-gimbal drive train (micro-gears, jewel bearings, linkages) and the tongue-launcher mount. Tiny anatomical reference marks are engraved on the internal frame.

**Jaw.** Precision-hinged, with a fine serrated edge (micro-serration, nothing hanging), black enamel lips, and a small articulated gular pouch that inflates by a few millimetres.

### 2.9 Ballistic tongue launcher (the signature mechanism)

Real mechanism: the tongue is fired by stored elastic energy, not by direct muscle power. The accelerator muscle slowly loads elastic sheaths around a tapered hyoid rod. Release sends the tongue out to roughly two body lengths in a few hundredths of a second, and a retractor muscle reels it back.

Parts:

- a titanium hyoid rod (the entoglossal process), tapered at the tip, running through the throat
- nested telescoping sleeves of rose-gold and titanium spring wire around the rod (the elastic store)
- a cam-wound loading ratchet that compresses them (the accelerator)
- a precision sear and latch that holds the stored energy
- a hinged trigger linkage interlocked with the eye-convergence system
- a retraction spool, cable and miniature flywheel (the retractor)
- a sticky bulb tip of etched glass with a micro-lamellar adhesive pad

Behaviour is a strict state machine. Durations are in animal time, and each phase has its own non-sinusoidal timing curve:

| Phase | Animal time | What must be visible | Curve |
|---|---|---|---|
| LOAD | 1.6 s | the cam winds, the pawl advances tooth by tooth, the sleeves compress | stepped, like a ratchet |
| AIM | 0.5 s | turrets converge, rings focus, jaw opens, hyoid slides forward, latch arms | critically damped settle |
| FIRE | 0.06 s | the sear releases, the sleeves discharge and slide off the taper, the tongue extends 1.3 to 1.6 SVL to the prey | explosive start, peak speed in the first third |
| STRIKE | 0.015 s | the pad flattens and cups the prey, and a recoil ripple runs back along the tongue | impact, overdamped |
| RETRACT | 0.7 s | spool and flywheel reel in, the tongue returns with the prey, the sleeves re-seat, the jaw closes | fast start, slow finish |

All motion in the scene derives from one simulation clock (`simTime += dt × timeScale`). Camera, orbit damping and HUD run on real time. At 1/200 speed FIRE therefore lasts about 12 s on screen, and every sub-event can be inspected. The tongue is pre-allocated geometry driven by the clock. The launcher cannot fire unless both eyes are locked and the prey is in range. Corrected after the first build: freezing the clock freezes everything, so the same URL always gives the same frame, and a lock is true only when the geometry says so. In the first build an animation kept running while `t` was frozen, and the eye-lock flag was once set while the turrets were not on target, until both were fixed. First build: around the five timed phases it added two untimed states, APPROACH before LOAD and SWALLOW after RETRACT. The turrets detect the cricket and follow it from APPROACH on, and they converge and lock during AIM.

### 2.10 Body mechanics

- Spine: a chain of titanium vertebrae with ball-and-socket joints. Thin curved titanium ribs that flex and flare. Fine tension cables along the spine that visibly shorten and lengthen in bends. A dorsal ridge of small porcelain spines, each on a tiny hinge.
- Breathing: overlapping porcelain flank plates on sliding rails, with accordion bellows lungs inside. In slow, large cycles (≈ 5 s) the plates separate slightly, brass membranes show briefly in the gaps, the gular pouch and flanks inflate together, and the tail root shifts. Under Stress the cycle is larger and faster (≈ 2 s). The body can also flatten sideways to catch light.
- Sway and gait: a leaf-like rocking with an irregular rhythm, not a sine wave. Planted feet stay fixed on the branch while the body moves (inverse kinematics, no sliding). Every 12 to 20 s one limb takes a deliberate step. Only one limb moves at a time, and the other three stay locked.
- Grip: tendon-locking. On contact, tendon tension closes both toe bundles around the branch, and a ratchet pawl holds the grip with no continuous effort. To release, the pawl lifts first and then the toes open. This can be inspected in slow motion.
- Tail: tapered titanium segments, each with its own tension cable. A constant-force spiral spring (like a steel tape measure) coiled inside curls it naturally. A brass ratchet and release lever let it hold a grip. Periodically the tail uncoils, wraps at least 1¼ turns around the branch without intersecting it, takes weight (the cables tighten and the body settles slightly), then releases and coils again. It acts as a fifth limb.

### 2.11 Heart: the amber thermal oscillator

Chameleons are ectotherms, and their colour and body temperature are tightly linked. The heart is therefore a slow thermal regulator, not a fast pump. In the chest, visible through narrow honeycomb cutaway windows: translucent amber glass chambers, miniature gold valves, slow reciprocating pistons, bimetallic thermostat strips that visibly curve with temperature, and brass capillaries that join the skin manifold. It beats with a two-stroke rhythm: slow at rest (≈ 0.4 Hz), faster in Hunt and Display (≈ 1 Hz), fastest under Stress. Its light is warm, deep and subtle, never neon, and nearby metal catches faint amber reflections.

### 2.12 Interaction modes

Keys 1 to 5 switch modes. Transitions take about 1.2 s and never pop. First build: mode transitions, the explode amount, the scale fade and the Anatomy ghosting run on real time, like the camera, so they complete at any time scale.

1. **Museum** (default). The animal perches, sways and scans with both eyes independently. The skin drifts in gentle waves, the key light moves slowly, and the camera barely drifts when the user is idle.
2. **Anatomy.** Hover highlights and a click selects (a click, not a drag). The selected component stays solid, the rest becomes slightly transparent without sorting artefacts, and a label shows its anatomical name, its mechanical name, a one-sentence function and its purpose class (see 2.13). At least 30 components are individually selectable. One component registry drives selection, labels and the exploded view. First build: it had about 90 selectable components. A click selects a component, the name of a system selects the whole system, and `select=` accepts either kind of id.
3. **Exploded.** The ten systems separate smoothly along designed axes and remain recognisable as a chameleon: turret eyes; casque and skull; tongue launcher; spine and ribs; photonic skin; actuator and manifold layer; heart oscillator; flank plates and bellows; limbs and grips; tail mechanism. The motion is staggered, eased and reversible, and a slider sets the amount. No chaotic explosion: it should look like a high-end engineering visualisation. Observed in the first build: the trunk stayed one closed mass, and the spine, the ribs and the actuation layer were hard to find (see I9).
4. **Hunt: slow-motion strike.** A porcelain-and-brass mechanical cricket walks along the branch. The turrets detect it, slew and converge. The tongue loads, aims, fires, strikes and retracts with the prey, and the cycle can repeat. A phase indicator shows the current phase. Orbit stays free while the motion continues, and an optional follow-cam (F) rides alongside the tongue tip.
5. **Chromatic.** The skin is the subject. Mood buttons and background swatches drive colour waves across the body. A toggle fades the scales to transparent to reveal the actuator and manifold layer working underneath.

### 2.13 Micro-detail

At normal distance the animal looks elegant and simple. As the camera approaches (down to 0.08 SVL from the surface), detail fades in with distance: microscopic screws, engraved serial markings, tiny jewel bearings, tension cables, gear teeth, lattice-spacing readouts in nanometres, scale hinges, lubrication channels, spring mechanisms, etched anatomical labels.

Nothing is random decoration. Every visible component must do one of five things, and its registry entry says which: transmit force; control movement; protect another mechanism; measure something; correspond to real chameleon anatomy. Remove anything that cannot declare one.

### 2.14 Controls and HUD

- Orbit with damping, zoom to macro distance, click to select. The camera cannot go below the floor or inside the animal.
- Keys: 1 to 5 switch modes. H hides the whole HUD for clean recording. Space pauses the simulation. The period key steps 1 ms of animal time. F toggles the follow-cam. Esc deselects.
- A time-scale slider is always available: logarithmic, from real time down to 1/200, with a numeric readout.
- The HUD is minimal and quiet: title, mode switcher, time scale, the current mode's few controls, one hint line. System font stack only.

### 2.15 Test hooks

Automated browser checks can read the DOM and the console but may be unable to run scripts inside the page, so expose state like this:

- URL parameters: `mode` (`museum`, `anatomy`, `exploded`, `hunt`, `chromatic`), `mood` (`calm`, `camouflage`, `display`, `stress`), `swatch` (1 to 6), `timescale`, `t` (freeze the current strike at this animal time in seconds, counted from the start of LOAD), `cam` (`side`, `front`, `top`, `threequarter`, `macro-eye`, `macro-skin`, `macro-tongue`, and `macro-foot`, which is new in this version), `explode` (0 to 1), `select` (a component id), `hud=0`, `silhouette=1`, `calib=1`, `debug=1`, `selftest=1`. First build: `t` acts only in Hunt. It restarts the strike and evaluates the whole scene at exactly that animal time, so the frame is repeatable. Stills without `t` are taken a fixed time after load and are close, not identical, from run to run. `timescale` takes a factor (0.005) or a divisor (200), both meaning 1/200. `mood` and `swatch` work in any mode. Given without `mode`, `select` opens Anatomy, `explode` opens Exploded, and `mood` or `swatch` opens Chromatic; `swatch` alone also sets the mood to Camouflage. A `cam` parameter locks the camera, so the idle drift never moves an evidence shot. New in this version: adding URL parameters for testing is allowed and does not count as adding a feature.
- Component ids are kebab-case. The ten systems of 2.12 use exactly these ids: `turret-eyes`, `casque-skull`, `tongue-launcher`, `spine-ribs`, `photonic-skin`, `actuator-layer`, `heart-oscillator`, `flank-bellows`, `limbs-grips`, `tail-mechanism`.
- First build's camera presets. Match them, so that shots can be compared. Its coordinates: one unit is one SVL, the animal faces +X, its back is toward +Y, its right side is toward +Z, station s is at x = 0.5 − s, and the spine line is y = 0. The vertical field of view is 30°. `side` looks along −Z at the point (−0.16, −0.12, 0), from the distance at which a box 1.62 wide and 0.86 high just fits the frame, so it shows the right side with the snout pointing right. In Hunt, `side` looks at (0.64, −0.15, 0) and fits a box 3.08 wide and 0.86 high. `front` looks along −X at (0.2, −0.08, 0) and fits a box 0.66 by 0.66. `top` looks straight down at (−0.16, −0.1, 0.02) and fits a box 1.6 by 0.62. `threequarter` looks at (−0.1, −0.12, 0) from the direction (0.5, 0.16, 0.85), 5% further than a box 1.6 by 0.95 needs. `macro-eye` stands at (0.43, 0.085, 0.285) and looks at (0.338, 0.05, 0.075). `macro-skin` stands at (−0.03, 0.045, 0.255) and looks at (−0.095, 0, 0.07). `macro-tongue` follows the club of the tongue wherever the strike has put it. In flight it stands just ahead of the club and to its right and looks back along the shot, with the club in the foreground and the open mouth and the turrets behind. At STRIKE it stands beside the pad on the prey. Otherwise it frames the club at the lips. With no `cam`, each mode opens on its own framing, a three-quarter view shifted to stay clear of the HUD, and `calib=1` frames the calibration card.
- New in this version: every camera preset frames its subject in every mode, including a frozen `t`. `cam=macro-foot` frames one fore foot gripping the branch, close enough to count its toes.
- `debug=1` shows a DOM readout: average fps, draw calls, triangles, instance count, simulation time, tongue phase, and measured proportions (tail length / SVL, tail-base depth / maximum depth, coil width, skin coverage in percent). First build: the readout also showed depth to width at mid-trunk, measured at station 0.60, and the governor level.
- On load, log one line: `READY {"three":"0.187.0","drawCalls":0,"triangles":0,"instances":0}` with the real numbers.
- `selftest=1` runs in-page assertions on the pure logic and logs `SELFTEST {"passed":0,"failed":0,"failures":[]}` with the real results. Cover at least: proportions within the tolerance of 2.5; tail taper monotonic and rest coil free of self-intersection; phase order and durations of 2.9; wave arrival time increasing from head to tail; thickness table monotonic in hue across the working range; gear ratios consistent inside each train; feet reaching the branch within limb length; every selectable mesh mapped to a registry entry with a purpose class; zero emissive on the scale material. Corrected after the first build: assertions measure geometry and timing read back from the skeleton (angles, distances, clearances, arrival times), never a state flag. Where B2 gives a band, the band governs; elsewhere the ±10% of 2.5 does.

## 3. Acceptance checklist

This list defines "done". It is also the scorecard used to compare builds.

**A. Runs clean**

- A1. Opens from disk and from a static server with zero console errors and zero console warnings.
- A2. `selftest=1` reports `"failed":0` with at least 12 assertions.
- A3. Museum mode averages at least 55 fps at 1920×1080 on a laptop GPU. Report the measured number. If your test browser renders in software, say so and do not lower quality to chase the number.
- A4. At most 300 draw calls, and no allocation inside the frame loop.
- A5. Resizes cleanly down to 390×844 portrait with no horizontal overflow, and H hides every HUD element.

**B. Reads as a chameleon**

- B1. The silhouette gate passes at 200 px wide.
- B2. Measured proportions in the debug readout: tail length / SVL at least 1.2; tail-base depth / maximum depth between 0.33 and 0.45; coil width between 0.22 and 0.32; depth to width at mid-trunk at least 2 : 1.
- B3. Skin coverage is at least 70%, with scales on head, limbs and tail. Scales are plates, not beads.
- B4. Feet clasp the branch, and planted feet do not slide while the body sways.
- B5. None of the known failure modes listed in 2.5 is present.

**C. Photonic skin**

- C1. Scale hue comes from film thickness alone: neutral base colour, zero emissive, no bloom on scales, and the calibration strip runs from blue to red with thickness.
- C2. Orbiting the camera visibly shifts scale hue at grazing angles.
- C3. The four moods are clearly distinct, and a mood change visibly travels from head to tail (a frame taken mid-transition shows the front changed and the tail not yet).
- C4. Nanometre labels are legible at macro distance and match the shader values.
- C5. The scale-fade toggle reveals actuators and manifold moving in step with the colour.

**D. Eyes**

- D1. The two turrets move independently in Museum mode and converge on the prey in Hunt mode, and the focus rings turn while ranging.
- D2. Lens internals show parallax when the camera moves, and nothing in the eye is emissive.

**E. Tongue**

- E1. Phases occur in order with the specified durations at real time, and the launcher cannot fire without eye lock.
- E2. At 1/200 speed FIRE lasts about 12 s, and sear release, sleeve discharge, extension, pad flattening and spool retraction are each visible.
- E3. The tongue reaches the cricket, the pad flattens on it, the tongue returns with the prey, and the cycle repeats.

**F. Body**

- F1. Breathing moves flank plates, gular pouch and tail root together, and Stress breathing is visibly larger and faster.
- F2. One limb steps at a time, and the pawl-first release is visible in slow motion.
- F3. The tail uncoils, wraps the branch without intersecting it, takes weight and coils again.
- F4. The amber heart is visible through its windows, beats faster in Hunt and Display, and is the only source of bloom.

**G. Modes and HUD**

- G1. Keys 1 to 5 switch modes with smooth transitions, and the time-scale slider works in every mode.
- G2. Anatomy: at least 30 components are selectable, each with anatomical name, mechanical name, function and purpose class.
- G3. Exploded: the ten systems separate along designed axes, stay recognisable and re-assemble.
- G4. Follow-cam and free orbit both work during a strike.

**H. Craft**

- H1. At macro distance, at least 8 of the 10 detail types of 2.13 can be found.
- H2. Every gear belongs to a working train, and nothing visible lacks a registry purpose.
- H3. The lighting reads as museum photography: ivory porcelain, controlled highlights, no blown-out areas, restrained post-processing.

**I. Better than the first build** (new in this version)

- I1. Eyes: in `?cam=side&hud=0` and `?cam=macro-eye&hud=0` each turret reads as a cone of scaled skin with a small opening. No bare dome.
- I2. Limbs and feet: in `?silhouette=1&cam=side` each foot shows as a mass above and below the branch, at least as wide as the limb that carries it, not as a small knob on top of the branch. In `?cam=macro-foot&hud=0` both toe bundles of one foot are seen clasping the branch from opposite sides, with the toe counts of 2.5. The limbs are shaped and tapered, not uniform tubes joined by balls.
- I3. Head: in `?cam=side&hud=0` the head shows ridges running from the snout to the casque, and a gular crest.
- I4. Instrument: in `?cam=side&hud=0` and `?cam=threequarter&hud=0` porcelain, titanium, and brass or rose gold are each visible on the animal, and every cutaway window has a machined frame.
- I5. Heart: in `?cam=side&hud=0` and `?mode=anatomy&select=heart-oscillator` the heart reads as amber glass with depth, and its chambers, valves and pistons can be told apart. It is not a flat lit panel.
- I6. Macro: in `?cam=macro-skin&debug=1` the scale plates read as domed and keep their colour.
- I7. Colour: in `?mode=chromatic&mood=display&cam=side&hud=0` red reads as red, or the report shows the calibration measurement proving that it cannot within the rules of 2.7. In `?mode=chromatic&mood=stress&cam=side&hud=0` the animal reads as dark with a pale pattern, not as an animal with colour missing.
- I8. Scene: in `?cam=side&hud=0` the backdrop does not split into wall and floor at the branch line, and the perch and its stand look designed. In `?cam=threequarter&hud=0` the animal has a lit side and a shadow side.
- I9. Exploded: in `?mode=exploded&explode=1&cam=threequarter` each of the ten systems is seen on its own, including the spine, the ribs and the actuation layer. Where systems are labelled, no label covers the part it names.
- I10. The gaps the first build left are closed: scale hinges exist as registered parts, the negative lens can be seen through the cornea in `?cam=macro-eye&hud=0`, and five seconds of every mode have been looked at as a sheet of frames (section 5).

## 4. Milestones

Work in this order. Each milestone has a gate. Verify the gate in a real browser before starting the next one. New in this version: record fps, draw calls and triangles in `PROGRESS.md` at every gate, on the same GPU, so that a milestone that costs too much is fixed before the next one starts. If the empty studio at M0 is already under 60 fps on your GPU, say so then. Where a gate names something that a later milestone builds, check the part that exists now, with a stand-in if needed (a test sway for B4 at M1, a first version of the post chain at M0), and check the item again when the real thing arrives.

| # | Milestone | Gate |
|---|---|---|
| M0 | Scaffold: page, renderer, studio environment, backdrop, branch, loading state, test hooks (`debug`, `cam`, the `READY` line) | A1, and the frame rate of the empty studio with a first version of the post chain of 2.4 |
| M1 | Skeleton and silhouette: parametric body, head masses, limbs with inverse kinematics on the branch, tail rest coil, flat materials | B1, B2, B4, and I1 to I3 as flat shapes. Do not continue until these pass |
| M2 | Skin and colour engine: carrier shell, scales over the whole animal, thin-film material, calibration, zones, moods, waves | B3, C1, C2, C3, I4, I6, I7 |
| M3 | Life: eyes, breathing, sway and stepping, grip, tail behaviour, heart | D1, D2, F1 to F4, I5 |
| M4 | Hunt: cricket, launcher parts, state machine, time scale, follow-cam | E1, E2, E3 |
| M5 | Modes: component registry, Anatomy, Exploded, Chromatic, HUD | G1 to G4, C4, C5, I9 |
| M6 | Craft: macro detail, post-processing, lighting, performance | H1, H2, H3, A3, A4, A5, I8, I10 |
| M7 | Full pass over section 3, then the report | every item |

## 5. Evidence set

Capture these views at 1600×900 as the final evidence. They are the same for every build, so results can be compared side by side.

1. `?silhouette=1&cam=side`
2. `?cam=side&hud=0`
3. `?cam=threequarter&hud=0`
4. `?cam=macro-skin&debug=1`
5. `?calib=1`
6. `?mode=chromatic&mood=display&cam=side&hud=0`
7. `?mode=chromatic&mood=stress&cam=side&hud=0`
8. `?mode=hunt&t=2.13&cam=macro-tongue&hud=0` (mid-FIRE)
9. `?mode=hunt&t=2.167&cam=side&hud=0` (STRIKE)
10. `?mode=exploded&explode=1&cam=threequarter`
11. `?mode=anatomy&select=tongue-launcher`
12. `?selftest=1&debug=1`

New in this version:

13. `?cam=macro-eye&hud=0`
14. `?cam=macro-foot&hud=0`
15. `?cam=front&hud=0`
16. A sheet of 30 frames, six per second for five seconds of Museum mode at real time, laid out in 6 columns and 5 rows, taken from `?cam=threequarter&hud=0`

Save all 16 as PNG in a folder named `evidence`, numbered and named after the view. First build's names for shots 1 to 12, to be kept: `01_silhouette_side`, `02_side`, `03_threequarter`, `04_macro_skin_debug`, `05_calib`, `06_chromatic_display`, `07_chromatic_stress`, `08_hunt_fire`, `09_hunt_strike`, `10_exploded`, `11_anatomy_tongue`, `12_selftest_debug`. Wait for the `READY` line, then let the scene settle before each capture. First build: it waited 2.5 to 6.5 s, the longest for the two mood shots.

For I10, make the same kind of sheet for the other four modes while you work. In Hunt, slow the time scale until FIRE covers at least three frames. Keep any of these sheets that your report cites.

Corrected after the first build, about shot 8: at t = 2.13 s the tongue is in flight, and that is what this shot shows. FIRE starts at t = 2.100 s. The sleeve discharge at the mouth happens at the very start of FIRE (in the first build it was visible only around t = 2.106 to 2.111 s) and is verified under E2 at 1/200 speed, not by this shot.

## 6. The first build

You cannot see it. This section says what it measured and what worked in it. The second list of 2.5 says what it got wrong.

**Measured**

- One `index.html` of 649 KB, generated from source modules by a build script.
- Of the 31 items of sections A to H, it marked 30 as passing. The one that failed was A3. It had 58 self-tests with none failing, and a clean console from disk and from a static server in all five modes.
- Museum mode: 147 draw calls, 1,452,959 triangles and 20,392 instances, 15,707 of them scales. These are the renderer's totals for one frame, all passes included; the beauty pass alone was 127 draw calls. Skin coverage 78 to 80%.
- Other modes cost more than Museum, the only mode this brief budgets: one run logged 1,642,139 triangles in Exploded at full separation and 2,309,895 in Anatomy with a system selected.
- Proportions: tail 1.350 SVL, tail base 0.389 of maximum depth, coil width 0.245, depth to width 2.40 : 1.
- Its visual items were graded by the model that built it, from its own screenshots, and it graded them too kindly. It checked motion with single frames and numeric tests, never as continuous footage.

**What worked.** Keep the approach unless you have a measured reason not to.

- One skeleton of a few hundred bones drives everything through GPU skinning. Rigid parts are merged into one skinned mesh per material. Repeated parts are hardware-instanced and skinned in the vertex shader from the same bone texture. Cables are instanced tubes whose two ends ride two bones. That is why 20,000 instances cost 147 draw calls.
- One module per mechanism, with a build step and a per-frame update that receives simulation time. Modules talk to each other only through one shared state object. One registry feeds selection, labels and the exploded view, and every part names its registry entry when it is created, so the registry exists from M1 although the modes that use it arrive at M5. These contracts were written into `PROGRESS.md` before the first module.
- Colour: hue only from per-scale film thickness, 92 zones whose state the shader reads from a small texture, and a calibration table measured from the shader output, with its inverse for Camouflage.
- Tongue: one simulation clock, exact phase durations, a frozen `t` that always gives the same frame, and a thick mechanical tongue (coiled shaft, telescoping sleeves, glass club). The macro view of the strike was the strongest picture of the build.
- Tail: 48 segments, a rest coil computed from a curvature profile with the coil plane rolled 17° about the tail base so that it hangs beside the branch, and a wrap of 3.1 turns whose clearance from the branch was tested at every frame.
- Checking: a script that opens each evidence URL in the installed Chrome on the real GPU, waits for the `READY` line, lets the scene settle and saves the screenshot. For A4, a sampling heap profiler that attributes allocations to call sites, because total heap growth alone was misleading.
- Outline: the side-view outline below passed the silhouette gate. Each pair is station s, then height relative to the spine line for the back and the belly, or full width. Use it as a starting point and refine it against section 7.

```text
back   (0, 0.055) (0.04, 0.072) (0.08, 0.095) (0.12, 0.118) (0.16, 0.140) (0.20, 0.166) (0.24, 0.199) (0.27, 0.216) (0.295, 0.196) (0.32, 0.166) (0.345, 0.153) (0.38, 0.160) (0.45, 0.180) (0.52, 0.198) (0.58, 0.206) (0.62, 0.205) (0.68, 0.192) (0.76, 0.165) (0.84, 0.128) (0.92, 0.092) (1.0, 0.062)
belly  (0, 0.005) (0.04, -0.008) (0.08, -0.024) (0.12, -0.042) (0.16, -0.060) (0.20, -0.072) (0.24, -0.080) (0.27, -0.084) (0.30, -0.087) (0.34, -0.089) (0.38, -0.097) (0.45, -0.120) (0.52, -0.141) (0.60, -0.154) (0.68, -0.152) (0.76, -0.140) (0.84, -0.125) (0.92, -0.108) (1.0, -0.078)
width  (0, 0.040) (0.04, 0.062) (0.08, 0.090) (0.12, 0.114) (0.16, 0.130) (0.21, 0.123) (0.27, 0.110) (0.34, 0.110) (0.40, 0.124) (0.45, 0.135) (0.52, 0.145) (0.60, 0.150) (0.68, 0.147) (0.76, 0.135) (0.84, 0.118) (0.92, 0.100) (1.0, 0.080)
```

## 7. What photographs of the real animal show

No photographs come with this brief. The model that made the first build wrote these notes afterwards, from six photographs on Wikimedia Commons. They are observations to judge your own pictures by. They do not override a number in this brief, though 2.5 lets you refine its starting values by eye within ±10%.

The photographs. Each page was opened and its licence read on 2026-11-27.

- P1. Male from Nosy Be, in profile on a branch. Charles J. Sharp, CC BY-SA 4.0. https://commons.wikimedia.org/wiki/File:Panther_chameleon_(Furcifer_pardalis)_male_Nosy_Be.jpg
- P2. Male from Montagne d'Ambre, in profile, lying low along a thick branch, tail extended. Charles J. Sharp, CC BY-SA 4.0. https://commons.wikimedia.org/wiki/File:Panther_chameleon_(Furcifer_pardalis)_male_Montagne_d%E2%80%99Ambre.jpg
- P3. Male from Montagne d'Ambre on a thin branch, body curled, tail in a flat coil. Charles J. Sharp, CC BY-SA 4.0. https://commons.wikimedia.org/wiki/File:Panther_chameleon_(Furcifer_pardalis)_male_Montagne_d%E2%80%99Ambre_2.jpg
- P4. Head in profile, with part of a fore foot. Andrzej Kosiński, CC BY-SA 3.0. https://commons.wikimedia.org/wiki/File:Furcifer_pardalis_(head).jpg
- P5. Eye turret, very close. Its page does not name the species. Umberto Salvagnin, CC BY 2.0. https://commons.wikimedia.org/wiki/File:Chameleon%27s_eye.jpg
- P6. Head from the front in red, orange and green. DrPrattDatta, CC BY-SA 4.0. https://commons.wikimedia.org/wiki/File:Panther_Chameleon.jpg

No photograph was found of a walking male, of the whole animal in three-quarter front view, of dark or stressed colouration, of the whole animal from the front, or of the tongue extended.

If you can open web pages, look at P1 to P6 before M1. Download nothing without my yes. They are references only: nothing from them goes into `index.html`.

What they show:

1. Eye (P4, P3, P5). In P4 and P3 the turret is a cone covered in small rounded scales with a small opening. P5 is the closest view: scales set in rough rings, and a ring of contrasting scales round the opening. Judged by eye in P5, the opening is about a quarter of the turret's width. The species in P5 is not confirmed, so use it for texture, not for proof.
2. Feet (P1, P3). Each foot is two opposed bundles of toes that clasp the branch from both sides like tongs. In P3 one foot shows three claws above the branch and two below, and another shows two above and three below. The bundles are covered in the same scales as the limb, and in P1 the near-side bundle hangs past the underside of the branch.
3. Stance (P1, P2, P3). In all three the belly sits close to the branch and the limbs are folded. All three are resting poses. With no photograph of a walking male, they inform open decision 3 without settling it.
4. Head (P4, P6, P1). A ridge of enlarged scales runs from the snout over each eye to the casque, and the snout ends in a small projecting ridge. A row of small conical spines hangs under the chin, the gular crest, and continues along the belly. The lip carries a pale stripe.
5. Skin (P1, P5). The scales are convex, rounded granules of mixed sizes, set side by side, with larger ones scattered among small ones. This brief asks for thin overlapping plates and rules out beads. That is its design choice, so this is context, not an instruction.
6. Colour (P1, P2, P6). Dark vertical bars and a pale stripe along the middle of the flank in P1 and P2. In P6, red on the animal is a saturated brick red and orange. Colour depends on locale: P1 is from Nosy Be, P2 and P3 from Montagne d'Ambre.
7. Tail (P2, P3, P1). Extended and tapering evenly in P2. A flat nested coil of two to three turns beside the branch in P3. Hanging, with the tip curled round the branch, in P1.

</specification>

<working_protocol>
**Verify in a real browser.** A 3D page that passes its logic tests can still render a blank or wrong picture, so screenshots are part of the work. After every milestone, serve the folder (for example `python3 -m http.server 4173`), load the page with the URL parameters of 2.15, read the console, capture screenshots, and look at them yourself against the numbers of 2.5, the notes of section 7 and that milestone's gate. Use whatever browser tooling you have: a connected browser, Playwright, or headless Chrome from the shell (software WebGL flags such as `--use-angle=swiftshader --enable-unsafe-swiftshader` are enough for screenshots). Frame rate is measured on a real GPU, never in software. If you truly cannot run a browser, say so plainly and mark the visual items as unverified instead of passing.

**Start with what the eye sees first.** New in this version. The first build spent most of its effort on mechanisms that are correct and half hidden. Priority 1 is that it reads as a chameleon, and the result is judged on five seconds of screen recording. Settle I1, I2 and I3 at M1, before any detail.

**Look for the failures that tests do not see.** New in this version. In the first build each of these happened while the self-tests passed: a part built in the wrong space and therefore invisible (the cricket); a state flag set while the parts were not in that position (the eye lock); an opening that stayed shut because the shell did not follow the bone (the mouth); inverted normals on revolved surfaces; detail parts punching holes in the scale array; pale seams where plates overlap; a mechanism too thin or too hidden to read (the tongue, the grip pawl); an animation still running while time was frozen; a camera preset that missed its subject (the side view in Hunt, which left out the prey). Check each screenshot for them.

**Do not be the only judge of your own pictures.** Suggested. The first build graded its own screenshots and was too kind. At each gate, if your environment lets you, give the screenshots and the notes of section 7, and nothing else, to a second reviewer with no other context, ask for the three weakest things, and fix them before the next milestone.

**Watch it move.** New in this version. For each mode, capture five seconds as a sheet of frames and look at it before you call the mode done.

**Split work only after the contracts exist.** Suggested. If you use parallel agents, start them after M1 passes: one module file per mechanism, and one integrator who owns the shared core (renderer, rig, registry, clock), the build and the gates. That is how the first build was made.

**Treat the self-tests as checks, not as the target.** `?selftest=1` is this project's test suite. When an assertion fails, fix the cause. Do not delete or loosen an assertion to make it pass, because that would hide a real defect.

**Track state on disk.** Keep `PROGRESS.md` (milestone status, decisions taken, architecture and module contracts, fps at every gate, known gaps) and `checks.json` (one entry per checklist id with `not_started`, `failing` or `passing`, plus the evidence). New in this version: `unverified` is a fourth status, for an item you could not check in a browser. `PROGRESS.md`, `checks.json` and commit messages are project files, and they are in English. If git is available, commit at each milestone gate. If your context is compacted or you resume in a new session, start by reading this brief, `PROGRESS.md` and `checks.json`, then load the page once before you change anything.

**Stay inside the specification.** Build everything it asks for, completely. Where it is silent, choose the simplest option that serves the priorities in 2.2 and record the decision in `PROGRESS.md`. Do not add features it does not ask for.

**Keep going until it is finished.** Do not pause for plan approval or between milestones, and do not end a turn with a list of remaining work or an offer to continue: do the next part. Work through ordinary obstacles (an error, a timeout, a failing tool) by diagnosing them and trying another route. Stop only for a real blocker that needs me, such as a permission you cannot obtain or a contradiction in this brief.

**Clean up.** Before the final report, remove scratch scripts and temporary files. Keep the 16 evidence items, any other capture your report cites, the sources and the build script.
</working_protocol>

<definition_of_done>
You are done when all of this is true:

1. Every item of the acceptance checklist in section 3 is verified in a browser, or is listed in the report as not done, with the reason.
2. `index.html?selftest=1` logs `SELFTEST` with `"failed":0`.
3. The console shows zero errors and zero warnings on load and in all five modes.
4. The 16 evidence items of section 5 exist, and you have looked at each one.
5. At 390×844 there is no horizontal overflow, and H hides the HUD.
</definition_of_done>

<final_report>
Finish with a report in Spanish, written for someone who did not watch the run. Lead with the result. Then give a table of every checklist item with pass, fail or unverified and the evidence for it, the decisions you took where the specification was silent, deviations and why, known gaps, and how to open the page. Add a second table for section I, with the evidence view for each item and whether it holds. Say which of the three open decisions I answered and which defaults you used.
</final_report>
