# Post Effects

A **post effect** is a screen-space pass that runs after the world is drawn: bloom, glare, lenses, outlines, glitches, afterimages and more. Unlike a shader pack, a LootBeamsUp post effect works on one **subject** at a time: it sees only the beam, particles or item it is attached to, plus the scene behind it. So a glitch can tear just the item, and an outline can follow just its silhouette.

LootBeamsUp 5.5.0 ships 25 post effect types. Resource packs can add more; see [Resource Packs](Resource-Packs#data-driven-post-effects).

## Attaching a post effect in a graph

1. In the graph editor (see [Graph Editor](Graph-Editor)), add a **Post Effect** node.
2. Pick its **Effect Type**. The node shows that type's **Effect Parameters**, and **Effect color** for types that use a colour.
3. Wire its **Post Effect** output into the **Post Effects []** input of the subject:

| Subject | Wire into | What the effect sees |
|---|---|---|
| Beam | **Beam** node → **Post Effects []** | The beam's geometry |
| Ground | **Plane Effect** node → **Post Effects []** | The ground glow |
| Object | **Object Effect** node → **Post Effects []** | The OBJ model |
| Particles | **Particle Emitter** node → **Post Effects []** | That emitter's particles |
| Trails | **Trail** node → **Post Effects []** | The trails of that emitter |
| Item | **Effect Output** → **Item Post Effects []** | The dropped item itself, redrawn from its pose |
| Player | **Effect Output** → **Player Post Effects []** | A player's model and equipment |

- One Post Effect node can feed several inputs. Every subject kind is processed separately, so the same chain on the beam and on the item runs twice.
- An input takes any number of wires; **they run in connection order**. With two or more wires the canvas numbers them. `bloom → lens` bends the bloomed scene; `lens → bloom` blooms the bent scene.
- Right click a wire to remove one effect (later ones move up). Right click the input socket to remove all of them.
- **Player Post Effects []** needs a true Condition: either on the Effect Output, or a Gate on the wire. A player effect from a dropped item needs both the ground check and the Gate to pass. See [Conditions](Conditions).

<!-- SHOT: post-effect-node-wiring -->
![One Post Effect node (soft bloom) wired into both the Beam's and the Trail's Post Effects []: one node can feed several subjects](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/post-effect-node-wiring.png)

### Example: a player afterimage while holding a diamond

1. Connect a Target **Material** = `minecraft:diamond` to Effect Output → **Targets []**.
2. Add a Post Effect node with type **Temporal echo (hue shift)** and wire it into a **Gate**'s **Effects []** input.
3. Wire a Condition **Item in slot** set to **Main hand** and true into the Gate's **Condition** input.
4. Wire the Gate's output into **Player Post Effects []**. Switch to third person to see your own model.

For a backpack trigger use **Item in inventory** instead; for "a diamond lies within 5 blocks" use **Distance** from Item to Player `<= 5`.

## Effect color

Types marked "colour" in the catalogue show an **Effect color** control: *Choose the beam color or a custom tint and adjust its opacity.*

- **Inherit color**: follows the item's beam colour, shimmer included. On a player effect it uses the item that triggered the condition.
- **Custom color**: a fixed tint.
- Opacity scales the whole effect.

In the effect file the node stores, for example, `"color": {"mode": "custom", "color": "#703EFF", "opacity": 0.8}`.

## Catalogue

Defaults are shown first, ranges in brackets. "Per item" types centre on each item separately. "History" types replay earlier poses of the item or player and only work on **Item Post Effects []** or **Player Post Effects []**.

| Effect type (id) | What it does | Key parameters |
|---|---|---|
| **Soft bloom** (`soft_bloom`) | Glow around bright parts of the subject. The default for beams (`defaultBloom`). | **Brightness Threshold** 0 (0–1), **Exposure** 1.5 (0.1–4), **Intensity** 2 (0–8), **Downsample Rate** 2 (0–4), **Blur Radius** 4 px (0.5–128), **Blur Iterations** 1 (1–5) |
| **Star glare** (`star_glare`) | Star-shaped rays from bright pixels. | **Brightness Threshold** 0, **Exposure** 1.5, **Intensity** 2, **Downsample Rate** 2, **Ray Count** 4 (1–16), **Ray Length** 96 px (1–512), **Ray Falloff** 2 (0.1–8), **Ray Angle** 0° |
| **Anamorphic flare** (`anamorphic_flare`) | A long horizontal cinema-blue streak plus mirrored lens ghosts. | **Brightness Threshold** 0.6, **Streak Intensity** 1.2 (0–8), **Streak Length** 1.5 (0.25–6), **Coolness** 80 %, **Ghosts** 0.35 (0–2) |
| **God rays** (`god_rays`) — per item | Light shafts from a glowing disc at the item; things in front carve shadows. | **Intensity** 1 (0–6), **Brightness Threshold** 0.75, **Radius** 5 blocks (0.5–24), **Ray Length** 0.8, **Decay** 0.97 (0.8–1), **Core Size** 0.35 blocks, **Core Brightness** 1.5, **Warmth** 50 %, **Height Offset** 0.5 |
| **Gravitational lens** (`gravitational_lens`) — per item | A black hole bends the scene around it, with a warm photon ring. | **Radius** 1.5 blocks (0.25–8), **Lensing Strength** 1 (0–4), **Event Horizon** 0.22 (0–0.8), **Photon Ring** 0.8 (0–4), **Swirl** 0 (−6.28–6.28 rad), **Height Offset** 0.6, **Occlusion** on |
| **Chromatic shockwave** (`chromatic_shockwave`) — per item | A ring leaves the item every period, refracting the scene with RGB fringes. | **Radius** 3 blocks (0.5–12), **Period** 2.5 s (0.2–20), **Wave Width** 0.35, **Refraction** 0.3, **Aberration** 0.6 (0–3), **Height Offset** 0.4, **Occlusion** on |
| **Heat haze** (`heat_haze`) — per item | A column of rising hot air that ripples the scene. | **Radius** 0.6 blocks, **Height** 2.5 blocks (0.2–16), **Strength** 0.06 (0–0.5), **Frequency** 3, **Speed** 1.2, **Height Offset** 0, **Occlusion** on |
| **Glitch** (`glitch`) | Digital corruption of the subject: torn bands, RGB split, scanlines, thrown copies; idles low and bursts. | **Intensity** 70 %, **Block Size** 0.1 blocks, **Tear Distance** 0.6 (0–4), **Speed** 12/s (0.5–60), **RGB Split** 0.04, **Scanlines** 30 %, **Burst Share** 30 %, **Silhouette Spread** 4 px |
| **Prismatic aura** (`prismatic_aura`) | Rainbow glow around the silhouette, flowing around the item. | **Intensity** 1.6 (0–8), **Spread** 10 px (1–64), **Hue Speed** 0.15 (−2–2), **Rainbows Around** 1 (0–6), **Saturation** 85 %, **Shimmer** 50 % |
| **Outline** (`outline`) — colour | Soft outline outside the item's silhouette, in the **Effect color** (beam colour or a custom one). Respects walls: a hidden item has no outline. Replaces the old item glow. | **Width** 3 px (1–32), **Opacity** 100 %, **Hardness** 30 % (0–95 %), **Depth Tolerance** 0.75 blocks (0–4), **Beam Occlusion** 100 % |
| **Surface echo** (`surface_echo`) — per item | A spherical pulse expands and traces floors, steps and walls; optional dimming and grid. | **Maximum wave radius (blocks)** 4 (0.25–12), **Pulse period (s)** 2.5, **Wave width (blocks)** 0.12, **Intensity** 0.9, **Hue** 184°, **Dim ahead of the wave** off, **Background dimming** 65 %, **Show grid inside the wave** off, **Grid spacing (blocks)** 0.5, **Vertical offset (blocks)** 0 |
| **Liquid merge** (`liquid_merge`) | Nearby silhouettes join with liquid bridges that bend the background. | **Merge radius (px)** 12 (1–32), **Density threshold** 0.17, **Opacity** 92 %, **Rim highlight** 66 %, **Flow speed** 1 (0–3), **Refraction strength** 0.75 (0–2) |
| **Color drain** (`color_drain`) — per item | Desaturates the world around the item; the subject keeps its colour. | **Radius (blocks)** 2.6 (0.25–12), **Desaturation** 100 %, **Edge softness** 50 % |
| **Star window** (`star_window`) | Moving stars, a nebula and star glare show through the silhouette. | **Opacity** 94 %, **Star density** 145 (20–300), **Star drift speed** 1, **Twinkle** 82 %, **Nebula brightness** 1, **Star glare** 1.2 |
| **Cosmic** (`cosmic`) — colour | The classic LootBeamsUp Cosmic material on the silhouette. | no parameters; **Effect color** |
| **Arc discharge** (`arc_discharge`) | Forked lightning joins bright contacts, with narrow and wide glow. | **Endpoint brightness** 0.15, **Pulse period (s)** 0.53, **Active fraction** 70 %, **Bolt width (px)** 1.15, **Intensity** 1.2, **Bolt glow** 1.8 (0–5) |
| **Engraving** (`engraving`) | A metal relief following the silhouette and its colour boundaries. | **Opacity** 94 %, **Tool width (px)** 4 (2.5–24), **Raking light angle** 125°, **Relief depth** 1.25 (0–3), **Patina** 42 % |
| **Glass fracture** (`glass_fracture`) — per item, colour | An irregular tear in space with refracting glass faces and loose splinters. | **Radius (blocks)** 1.4, **Fracture density** 17 (3–32), **Refraction offset (blocks)** 0.16, **Seam highlight** 90 %, **Reform period (s)** 3.5 (0 keeps the pattern), **Vertical offset (blocks)** 0.2, **Fracture seed** 0, **Crack width (blocks)** 0.017, **Rift opening** 42 %, **Rift elongation** 2 (1–4), **Edge glow** 1.2, **Loose glass fragments** 1 (0–2), **Void opacity** 93 % |
| **Underwater caustics** (`underwater_caustics`) — per item | Moving bands of focused light on floors and walls. | **Radius (blocks)** 3.6, **Pattern frequency** 1.8, **Flow speed** 0.65, **Intensity** 0.95, **Hue** 185°, **Refraction offset (blocks)** 0.048, **Water depth** 0.8, **Vertical offset (blocks)** 0 |
| **Foil sweep** (`foil_sweep`) — colour | A foil highlight sweeps across the subject. | **Strength** 88 %, **Sweep duration (s)** 0.95, **Pause between sweeps (s)** 2.4, **Band width (px)** 24, **Sweep direction** 32°, **Iridescence** 28 % |
| **Magnetic field** (`magnetic_field`) — per item | Coloured particles and wakes along 3D dipole field lines. | **Radius (blocks)** 1.4, **Field line density** 16 (4–36), **Pole axis angle** 15°, **Flow period (s)** 2.8, **Opacity** 90 %, **Vertical offset (blocks)** 0.24, **North pole hue** 192°, **South pole hue** 21° |
| **Frost growth** (`frost_growth`) | Branched crystals grow in from the edges, hold, and melt. | **Opacity** 96 %, **Crystal size (px)** 34, **Growth time (s)** 2.2, **Hold time (s)** 1.1, **Melt time (s)** 1.3, **Crystal blade width** 1 (0.4–2.5) |
| **Print misregistration** (`print_misregister`) | Cyan, magenta and yellow plates slide into register around a black plate. | **Opacity** 95 %, **Plate offset (px)** 3 (0–12), **Registration cycle (s)** 3.4, **Ink gain** 27 % |
| **Temporal echo** (`temporal_echo`) — history | Textured copies of earlier item poses as the item slides, turns or bobs. Keeps the item's colours. | **Time between copies (s)** 0.18 (0.05–2), **Copy lifetime (s)** 0.54 (0.1–4), **Opacity** 65 %, **Fade exponent** 1.1 (0.2–4) |
| **Temporal echo (hue shift)** (`temporal_echo_hue`) — history | Afterimages that change hue and fade as each copy ages. Formerly called *Sandevistan*. | **Time between copies (s)** 0.12, **Copy lifetime (s)** 0.9, **Opacity** 80 %, **Fade exponent** 0.9, **Initial hue** 48°, **Hue change over lifetime** 240° (−360–360), **Tint strength** 90 % |

All ids are in the `lootbeamsup` namespace, for example `lootbeamsup:gravitational_lens`.

<!-- SHOT: pe-soft-bloom -->
![Soft bloom](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/pe-soft-bloom.png)
<!-- SHOT: pe-gravitational-lens -->
![Gravitational lens](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/pe-gravitational-lens.png)
<!-- SHOT: pe-outline -->
![Outline settings with a custom Effect color, and the orange outline around the diamond in the preview](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/pe-outline.png)
<!-- SHOT: pe-glass-fracture -->
![Glass fracture](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/pe-glass-fracture.png)
<!-- SHOT: pe-temporal-echo-hue -->
![Temporal echo (hue shift) on a sliding item](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/pe-temporal-echo-hue.png)

### Notes on some types

- **Occlusion** (lens, shockwave, heat haze): keeps geometry in front of the effect (a player walking past) undistorted. Off: everything inside the radius on screen bends.
- **Outline**: geometry nearer than **Depth Tolerance** hides the outline, so an item behind blocks never shows one. The beam in front hides it by its brightness (**Beam Occlusion**).
- **Glass fracture**: for a wide amber break with a clear centre, set **Effect color** to custom `#FF9126`, **Rift opening** 80 %, **Rift elongation** 1.1, **Void opacity** 0. Set **Reform period (s)** to 0 to keep one pattern; change **Fracture seed** for another.
- **History types** record a copy every *Time between copies* of game time and keep it in the world for *Copy lifetime*, even after pickup. A larger step spreads copies further apart at the same speed. Paused game time freezes them. At most 48 copies with a visible model are drawn per frame across all items and players; beyond that the oldest, most faded copies are skipped.
- **Soft bloom threshold** compares the brightest colour channel of the subject: a threshold of 0.85 starts at 0.85 and is full only from 0.95. If a translucent beam shows little bloom, lower the threshold.

## Performance

Post effects are the heaviest part of most effects. Each subject kind with a chain renders its subjects once more into its own buffer, then every effect in the chain runs its passes.

- **Load meter.** Every card in **Effects** shows **Load:** with a segmented meter. It is an estimate from the passes and texture reads of everything that reaches the Effect Output (post effects and light), not a time. Solid segments are always on; faded segments are what Gates and Picks may add (*Estimated from passes and texture reads. Solid: always on; faded: what gates may add*). Ratings from 40 are medium, from 80 heavy; 120 fills the meter. The tooltip lists the parts.
- **Heavier types**: those with many passes or wide blurs (Soft bloom with a large **Blur Radius** or many **Blur Iterations**, Star glare, Anamorphic flare, Arc discharge, Star window, God rays), and the history types, whose cost grows with *Copy lifetime ÷ Time between copies*. Per-item types run once per item.
- A chain used by several subject kinds (beam **and** item) runs once per kind.
- Many items on screen multiply the cost. See [Debugging and Performance](Debugging-and-Performance) for measuring it.

<!-- SHOT: effect-card-load-meter -->
![An effect card with its load meter tooltip](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/effect-card-load-meter.png)

## Limits

- Post effects need the mod's own renderer. With an Iris shader pack they are drawn over the pack's final image; post effects that redraw the item can flicker there. See [Compatibility](Compatibility).
- A server can switch all post effects off, or only item or player ones; see [Server Rules](Server-Rules).
