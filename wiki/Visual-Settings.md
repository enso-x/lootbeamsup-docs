# Visual Settings

This page describes the building blocks an effect is made of (beam, light, plane and object effects, particles, trails, nametags) and the settings each one has. Every setting listed here is edited in the same place: the settings panel of a node in an effect graph. How to wire nodes together is explained in [Graph Editor](Graph-Editor); how an effect is chosen for an item is explained in [Effects](Effects) and [Conditions](Conditions).

## Where the settings live

Open the LootBeamsUp menu (default key **NumPad 5**, binding **Open Loot Beams Up Menu**). It has these entries:

| Menu entry | Hint shown | What it opens |
|---|---|---|
| **Configuration** | Global look, debug | The global graph (`config/lootbeamsup/global_graph.json`) in the graph editor, plus the **Debug** settings |
| **Effects** | Library, order, debugger | The effect library (see [Effects](Effects)) |
| **Item Groups** | Which items belong | See [Item Groups](Item-Groups) |
| **Effect Graph** | Animated materials | The beta VFX editor, see [VFX Graph and Particle Scripts](VFX-Graph-and-Particle-Scripts) |
| **Compatibility** | Sodium, Iris, packs | See [Compatibility](Compatibility) |

Both the **Configuration** entry and an effect's **Graph** button open a graph. Each visual block is a node:

| Node | Connects to Effect Output input | Settings category |
|---|---|---|
| **Beam** | **Beam** | Main |
| **Light** | **Light** | Light |
| **Plane Effect** | **Plane Effects []** | Plane Effect |
| **Object Effect** | **Object Effects []** | Object Effect |
| **Particle Emitter** | **Particle Emitters []** | Particles |
| **Trail** (into a Particle Emitter's **Trail** input) | – | Trails |
| **Post Effect** | **Post Effects []** inputs, **Item Post Effects []**, **Player Post Effects []** | Post Effects, see [Post Effects](Post-Effects) |
| **Drop Sound** | **Drop sound** | Sound |
| **Base Configuration** | **Base configuration** | Items, Name Tags, Channels, Debug |

Anything that is not connected to the Effect Output is off. Every setting row has a reset icon (**Reset to default**) and a tooltip with a description; the tooltip ends with the setting's id in brackets, for example `[beam.height]`. Those ids are what [server rules](Server-Rules) use.

<!-- SHOT: config-beam-node -->
![The Beam node's settings panel in the graph editor](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/config-beam-node.png)

## Numbers, curves and channels

Most numeric settings (sizes, opacity, speeds, radius, intensity) are **driven values**: a plain number by default, or a curve that follows an input.

- Click the curve toggle at the right of a number row (**Drive with a curve**). The row then shows a small curve; click it to open the curve editor.
- **Input** chooses what moves along the curve:

| Input | What it means | Available on |
|---|---|---|
| **Time** | Seconds since the beam appeared. **Playback**: **Once**, **Loop** or **Ping-pong**, with a **Duration** | every driven value |
| **Camera distance** | Distance from the camera, mapped **From** … **To** blocks | every driven value |
| **Height above ground** | Height of the item, **From** … **To** blocks | every driven value |
| **Day time** | Sunrise at the left edge, the next sunrise at the right | every driven value |
| **Channel** | A shared signal (see below) | every driven value |
| **Particle age** | Spawn at the left edge, end of lifetime at the right | particle settings |
| **Trail position** | Trail head at the left edge, tail at the right | trail width and opacity |

- Curve editor: click to add or select a key, drag to move, right click or Delete to remove, arrows nudge (Shift ×10). Interpolation is linear, smooth or step; preset shapes (constant, rising, falling, arch) replace all keys. The vertical axis is the setting's own range, so a curve for **Beam Height** goes from 0 to 24 blocks.
- While you edit, a dot on the curve shows where the preview item currently is.
- Turning the curve off keeps the plain number.

**Channels** are named shared signals that run from 0 to 1. Add them under **Channels** on the Base Configuration node: **Name**, **Shape** (Sine, Triangle, Square, Saw, Noise), **Clock** (**Item**: starts when the beam appears; **World**: game time, so all items pulse in unison), **Period** and **Phase**. Any driven value can then follow the channel, so many settings pulse in sync.

**Gradients** (beam gradient, shimmer gradient, glow gradient) have any number of colour stops. Each stop has a **Position**, a fixed colour or **Inherit color** (the item's resolved colour), and an opacity. Click the bar to add a stop, drag a marker to move it, right click or Delete to remove it.

In JSON a constant stays a number; a driven value is an object with `value`, `driver` and `curve`:

```json
"height": {
  "value": 3.0,
  "driver": { "input": "time", "mode": "loop", "duration": 2.0 },
  "curve": {
    "interpolation": "smooth",
    "keys": [ { "time": 0.0, "value": 2.5 }, { "time": 0.5, "value": 4.0 }, { "time": 1.0, "value": 2.5 } ]
  }
}
```

Driver inputs in JSON: `time` (with `mode`: `once` / `loop` / `ping_pong`, and `duration`), `distance` and `height` (with `from`, `to`), `day_time`, `channel` (with `channel`: the channel name), `particle_age`, `trail_position`. Unknown names fall back to the defaults instead of breaking the file.

## Beam (category "Main")

| Setting | Default | Range | What it does |
|---|---|---|---|
| **Render Loot Beam** | on | – | Draws the beam. In a graph this follows the Beam wire into Effect Output. |
| **Beam Appearance** | Loot beam | Loot beam, Droplight, Animated effect | Visual style. **Animated effect** uses an asset from the VFX graph (see [VFX Graph and Particle Scripts](VFX-Graph-and-Particle-Scripts)) chosen in **Animated Effect**. |
| **Use Mod Color** | on | – | Tints the beam with the colour another mod gives its items through the [Addon API](Addon-API) (wins over name and rarity). |
| **Use Name Color** | on | – | Tints the beam with the item's custom name colour (wins over rarity). |
| **Use Rarity Color** | on | – | Tints the beam with the item's rarity colour. |
| **Render Static Color** | off | – | Always uses **Beam Color** instead of name or rarity colour. |
| **Beam Color** | white | – | The static colour. |
| **Beam Gradient** | built-in | – | Vertical gradient (Loot beam appearance). Stops can inherit the item colour with modifiers. |
| **Color Shimmer** | off | – | Cycles the beam's base colour through **Shimmer Gradient** every **Shimmer Time** seconds (0.1–60, default 4). Item names, nametags, outlines and group labels shimmer with it; the beam gradient still applies on top. |
| **Beam Opacity** | 75 % | 0–100 % | Driven value. **Minimum Beam Opacity** (default 0) is the floor. |
| **Beam Blending** | Colored | Colored, Additive, Translucent | How the beam is blended into the world. |
| **Use Cosmic Beam** | off | – | Animated cosmic shader on the beam (Loot beam and Animated effect). |
| **Use Solid Beam Texture**, **Keep White Core**, **Enable Beam Glow** | on | – | Loot beam appearance only. |
| **Animate Droplight Beam** / **Droplight Animation Speed** | off / 1.0 | 0–5 | Droplight appearance only. |
| **Beam Radius** | 0.55 blocks | 0–5 | Driven value. **Minimum Beam Radius** is the floor. |
| **Beam Height** | 3 blocks | 0–24 | Driven value. **Minimum Beam Height** is the floor. |
| **Beam Y Offset** | 0 | −30…30 blocks | Moves the beam up or down. |
| **Shorten Common Beams** | on | – | Common-rarity items get a shorter beam. |
| **Follow Item Position** / **Follow Item Rotation** | off | – | The beam follows the item's bob and spin. |
| **Smooth Beam Sizing** | on | – | Applies **Appear** to the beam size. |
| **Appear** | 0 → 100 % in 0.25 s | 0–200 % | Multiplier right after the beam appears. A curve can ease it, delay it or overshoot for a "pop". It always applies to light radius and object opacity. |
| **Approach Opacity** | full at 2 blocks, gone at 16 | 0–100 % | Opacity of the whole effect (beam, ground, objects, particles), by default following camera distance. |
| **Approach Size** | 100 % | 0–100 % | Size multiplier of the whole effect; drive it with camera distance to grow or shrink on approach. |
| **Approach Delay** | 1 s | 0–60 s | Delay before approach effects respond after entering range. |
| **Beam Render Distance** | 24 blocks | 0–128 | Maximum distance at which beams render (overrides the vanilla item render range). |
| **Require Item on Ground** | on | – | Only items resting on the ground get a beam. |
| **Post Effect** | `defaultBloom` | – | In a graph: wires into the Beam node's **Post Effects []** input. |

**On-ground rules.** With **Require Item on Ground** on, a thrown item gets its beam only when it lands. Graphs made by older versions may also contain a **Legacy ground contact** condition wired to the Effect Output; it gates all dropped-item effects the same way. For finer rules (in water, in hand, near a block) use [Conditions](Conditions).

## Light cast by beams (category "Light")

Beams can light the ground and blocks around them.

| Setting | Default | Range | What it does |
|---|---|---|---|
| **Beam Lighting** | on | – | Dynamic light from the beam. In a graph: the Light node wired to Effect Output. |
| **Light Type** | Capsule | Point, Capsule | Light from a point, or along the beam as a capsule. |
| **Follow Item Position** | off | – | The light follows the item's bob. |
| **Light Y Offset** | 0 | −30…30 blocks | |
| **Light Color** | Beam color | Beam color / Custom color | |
| **Light Radius** | 4 blocks | 0.25–32 | Driven value. |
| **Light Intensity** | 1.0 | 0–4 | Driven value. |
| **Light Occlusion** | 2.0 | 0–4 | How strongly the light fades when the item is hidden. |

Light is one of the more expensive parts: a frame with any light captures the terrain's own colours and shades the lights. With an Iris shader pack the light is computed from the pack's final image, not true surface colours (see [Compatibility](Compatibility)).

<!-- SHOT: beam-light-night -->
![A beam lighting the ground at night](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/beam-light-night.png)

## Plane and object effects

**Plane Effect** (category "Plane Effect", JSON key `planeEffect`) draws a textured glow on the ground under the item: **Glow Texture**, **Plane Effect Color** (beam or custom), **Glow Radius** (default pulses 0.625 → 0.5 → 0.625 blocks), **Glow Opacity** (default pulses 1 → 0.8 → 1), **Glow Y Offset**, **Glow Shader**, **Use Glow Gradient** with **Gradient Start** / **Gradient End**, **Rotate Glow Texture**, **Rotate Clockwise**, **Glow Rotation Speed**, **Smooth Glow Radius**, **Smooth Glow Opacity**, **Distance Scales Radius**, **Distance Scales Opacity**, **Follow Item Position**, **Follow Item Rotation**.

**Object Effect** (category "Object Effect") draws a spinning OBJ model: **Object Model**, **Object Model Scale**, **Object Y Offset**, **Object Color**, **Use Cosmic Object**, **Object Render Mode** (outline, filled faces or both; default outline), **Object Model Line Width** (default 2), **Object X/Y/Z rotation Speed** (defaults 1.3 / 1.0 / 0.7).

An effect can have any number of plane and object effects.

## Particles (category "Particles")

Each **Particle Emitter** node is one independent emitter. The editor allows up to 15 emitters in one effect.

| Setting | Default | Range | What it does |
|---|---|---|---|
| **Emitter Name** | `emitter` | camelCase | Unique name. |
| **Particle Script** | **Default (Java)** | – | Script that places and moves particles. **Default (Lua)** is the same logic as a template; packs can add more. See [VFX Graph and Particle Scripts](VFX-Graph-and-Particle-Scripts). |
| **Particle Texture** | built-in | – | Texture of the particle sprite. **Sprite Update Interval** (0–20, default 1) animates multi-frame textures. |
| **Particle Blending** | particle | – | Shader overlay used to blend particle colours. |
| **Particle Color** / **Tint Particle Texture** | Beam color / on | – | |
| **Particles Count** | 5 | 1–1000 | Average number spawned per second. Driven value. |
| **Particle Lifetime** | 15 ticks | 1–100 | |
| **Particle Size** / **Randomize Size** | 0.25 / on | up to 10 | Driven over **Particle age** for grow/shrink. |
| **Rare Items Only** | on | – | Spawn only for rare or better items. |
| **Position X/Y/Z**, **Vertical Offset**, **Follow Item Position** | 0 | – | Emission point relative to the item. |
| **Use Radial Shape**, **Radial Radius**, **Radial Vertices**, **Radial Angle Offset**, **Snap to Vertices**, **Spin Radial Shape**, **Align with Player View**, **Radial Rotation Speed**, **Fill Polygon Area**, **Randomize Height** | – | – | Where around the item particles appear (circle or polygon). |
| **Spin Around Beam** / **Orbit Mode** | on / Vortex | Vortex, Fixed radius | **Vortex** lets particles drift in or out (with **Radial Attraction**); **Fixed radius** keeps them exactly on the circle. |
| **Base Random Speed**, **Orbit Speed X**, **Vertical Speed**, **Orbit Speed Z**, **Direction X/Y/Z**, **Random Motion Strength**, **Constant Vertical Speed** | – | – | Motion. |
| **Movement over Lifetime** | constant 1 | curve | Multiplies movement over the particle's life. 0 pauses it. |
| **Opacity over Lifetime** | fade in/out | curve | Opacity over the particle's life. |
| **Post Effect** | none | – | **Post Effects []** input of the emitter node. |

## Trails (category "Trails")

A **Trail** node wired into an emitter's **Trail** input gives that emitter's particles a ribbon that follows their path.

| Setting | Default | Range | What it does |
|---|---|---|---|
| **Trail Chance** | 40 % | 0–100 % | Chance that a particle gets a trail. |
| **Trail Length** | 3 blocks | 0.01–100 | Maximum length of the ribbon in blocks. A trail lives as long as its particle. |
| **Trail Width** | 0.2 blocks, thin-thick-thin | up to 10 | Driven over **Trail position** by default. |
| **Trail Opacity** | transparent-opaque-transparent | 0–100 % | Driven over **Trail position** by default. |
| **Minimum Vertex Distance** | 0.01 | – | Movement smaller than this adds no point. |
| **Hide Trail Particles** | on | – | Hides the particle sprite while its trail is drawn. |
| **Trail Color** | Beam color | – | Beam color follows each particle's own colour. |
| **Post Effect** | none | – | Trail node's **Post Effects []** input. |

Tip: width and opacity curves that follow only **Trail position** (the defaults) let the mod reuse trail meshes; curves on time, channels or particle age rebuild them every frame.

<!-- SHOT: particles-trails -->
![Particles orbiting a beam with trails](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/particles-trails.png)

## Nametags and tooltips (category "Name Tags")

| Setting | Default | What it does |
|---|---|---|
| **Render Nametags** | on | Item name above the item. |
| **Show on Look** / **Look Sensitivity** | on / 0.018 | Only while you look at the item. |
| **Bordered Nametags** | on | |
| **Nametag Color** | Beam color | |
| **Text Opacity**, **Nametag Scale**, **Nametag Y Offset** | 1.0 / 1.0 / 0.75 | |
| **Show Stack Count** | on | |
| **Show Item Rarity** / **Show Rarity in Tooltip** | on / on | Second line with the rarity, or the item group label. |
| **White Rarities**, **Vanilla Rarities**, **Combine Name and Rarity** | off | Rarity line style. |
| **Always Draw Lore** | `%Music Disc` | Items (ids, tags, selectors) that always show the line below the name, e.g. the song of a music disc. |
| **Advanced Tooltips** | on | Full item tooltip for dropped items on the HUD. **Crouch for Screen Tooltips** (on) requires crouching. |
| **World Tooltips** | on | Tooltips drawn in the world instead of only on the HUD. |
| **Item Frame Tooltips** | on | |
| **Render in Third Person** | on | |

### Rarity and group labels

The second line of a nametag or tooltip shows the vanilla rarity, unless the item is in an item group with **Show group name in tooltips** turned on. Then the group's name is shown instead, in the colour the item's beam actually glows with (shimmering with it). With several labelled groups the highest-priority one wins. Custom rarities from older versions are replaced by these labels; see [Item Groups](Item-Groups).

<!-- SHOT: nametag-group-label -->
![A nametag with a group label under the item name](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/nametag-group-label.png)

## Items (category "Items")

Which items an effect applies to is decided only by its Targets and Conditions (see [Effects](Effects) and [Conditions](Conditions)). The old item filters (**Affect All Items**, **Only Equipment**, **Rare Items Only**, **Whitelist**, **Blacklist**) are not shown on the Base Configuration node and have no effect in a graph.

The Base Configuration node keeps **Color Overrides**: beam colours by item or tag, written as `"namespace:item=#RRGGBB"` or `"#tag_name=#RRGGBB"`, for example `"minecraft:stone=#00FF00"` or `"#minecraft:piglin_loved=#DDBA30"`.

## Sound

**Drop Sound** node (category "Sound"): **Custom Drop Sound** (off) and **Sound Volume** (1.0).

## Debug

The **Debug** category is described in [Debugging and Performance](Debugging-and-Performance). Its settings are never saved: every launch starts with them off.
