# Resource Packs

Everything LootBeamsUp draws can come from a resource pack: effects, item groups, node templates, effect thumbnails, post effect types with their shaders, VFX materials, animated effects and particle scripts. Modpacks can ship a look; servers can push it with their server resource pack (and add [server rules](Server-Rules) on top).

All files live under `assets/<namespace>/...`. `<namespace>` is your own, for example `mypack`, unless a section says otherwise. After changing a file, press **F3+T** to reload resources.

## Pack layout at a glance

```
my_loot_pack/
├── pack.mcmeta
└── assets/
    ├── mypack/
    │   ├── data/
    │   │   ├── effects/diamond_glow.json        effect
    │   │   ├── thumbnails/diamond_glow.png      its card picture
    │   │   ├── item_groups/treasure.json        item group
    │   │   └── node_groups/glow_kit.json        node template for the graph palette
    │   ├── post_effects/tint_pulse.json         post effect type mypack:tint_pulse
    │   ├── shaders/post_effect/tint_pulse.fsh   its fragment shader
    │   ├── lang/en_us.json                      names of your post effect and parameters
    │   ├── vfx_materials/…                      VFX materials (beta)
    │   ├── animated_effects/…                   animated effects (beta)
    │   └── models/vfx/…                         OBJ models for animated effects
    └── lootbeamsup/
        ├── particles/scripts/sparkle.exl        particle script (must be in this namespace)
        └── data/restrictions.json               server rules (servers only)
```

## pack.mcmeta that works on every version

A pack that holds only LootBeamsUp data can declare every Minecraft version at once. Minecraft 1.21.9 and later check the fields, so keep all of them:

```json
{
    "pack": {
        "description": "My LootBeamsUp effects",
        "pack_format": 15,
        "supported_formats": [15, 64],
        "min_format": 15,
        "max_format": 9999
    }
}
```

1.21.9 and later read `min_format`/`max_format`; 1.20.2 to 1.21.8 read `supported_formats`; 1.20 and 1.20.1 compare `pack_format` only. Shaders are the exception: their format differs between Minecraft versions (see [Shader format](#shader-format-minecraft-263)).

## Effects

Effects go in `assets/<namespace>/data/effects/<path>.json`. The easiest way to make one is in game:

1. Build and save the effect in the editor (see [Graph Editor](Graph-Editor)). It is written to `config/lootbeamsup/effects/<name>.json`, and its thumbnail to `config/lootbeamsup/thumbnails/<name>.png`.
2. Copy both files into your pack: `assets/mypack/data/effects/<name>.json` and `assets/mypack/data/thumbnails/<name>.png`.
3. Decide `enabled` in the JSON (new effects are saved disabled).

### Format

Effects are graphs: nodes, links and a few metadata fields (schema version 2):

| Field | Meaning |
|---|---|
| `format` | Always `"lootbeamsup:preset_graph"` |
| `formatVersion` | `2` |
| `enabled` | Whether the effect is active when the pack loads. A player can still switch it in Effects. |
| `important` | An important effect wins over every non-important match. |
| `userOrder` | Position in the Effects list; a larger number is higher and wins ties. |
| `rankingPolicyVersion` | `2` for new files (`1` is read and treated as 2) |
| `scope` | Optional authoring note (`global` or `item`); does not affect matching |
| `nodes` | `id`, `type`, `name`, `position` `[x, y]`, `config` (the node's settings; missing settings use defaults) |
| `links` | `fromNode`, `fromPort`, `toNode`, `toPort`. Several links into one input run in file order. |
| `groups` | Optional named frames in the editor |

An effect applies only to items matched by the **Targets** wired into Effect Output → **Targets []**. Without a Target it never applies. Which effect wins when several match: important first, then the more specific Target, then the larger `userOrder`, then the file name. See [Effects](Effects) and [Conditions](Conditions).

### Minimal working effect

`assets/mypack/data/effects/diamond_glow.json`: a tall cyan beam with soft bloom on diamonds.

```json
{
  "format": "lootbeamsup:preset_graph",
  "formatVersion": 2,
  "enabled": true,
  "important": false,
  "userOrder": 20000,
  "rankingPolicyVersion": 2,
  "nodes": [
    { "id": "baseConfiguration", "type": "baseConfiguration", "name": "Base Configuration", "position": [0, -200], "config": {} },
    { "id": "effectOutput", "type": "effectOutput", "name": "Effect Output", "position": [500, 0], "config": {} },
    { "id": "diamond", "type": "target", "name": "Diamonds", "position": [0, -350],
      "config": { "type": "material", "value": "minecraft:diamond" } },
    { "id": "beam", "type": "beam", "name": "Beam", "position": [200, 0],
      "config": { "useStaticColor": true, "color": "#40D0FF", "height": 6.0 } },
    { "id": "bloom", "type": "postEffect", "name": "diamondBloom", "position": [-150, 50],
      "config": { "type": "lootbeamsup:soft_bloom", "parameters": { "intensity": 3.0, "radius": 6.0 } } }
  ],
  "links": [
    { "fromNode": "diamond", "fromPort": "target", "toNode": "effectOutput", "toPort": "targets" },
    { "fromNode": "beam", "fromPort": "beam", "toNode": "effectOutput", "toPort": "beam" },
    { "fromNode": "bloom", "fromPort": "postEffect", "toNode": "beam", "toPort": "postEffect" }
  ]
}
```

Port ids you will need: Effect Output takes `targets`, `baseConfiguration`, `beam`, `light`, `dropSound`, `objectEffects`, `planeEffects`, `particleEmitters`, `itemPostEffects`, `playerPostEffects`, `condition`. A Post Effect node's output is `postEffect`, and the post-effect input of Beam, Plane Effect, Object Effect, Particle Emitter and Trail nodes is also `postEffect`. Gates use `effects` (in and out) and `condition`; AND/OR/NOT use `inputs` and output `boolean`; Targets output `target`; Conditions output `boolean`. The node settings use the JSON names from the [Visual Settings](Visual-Settings) categories (`height`, `useStaticColor`, …). When in doubt, build the graph in game and copy the saved file.

### How pack effects behave in game

If a player already has an effect for the same items (for example their own copy targeting diamonds),
the usual rule picks one: **Important** first, then the more specific Target, then the order in the
list. A pack effect with an equally specific Target loses to one placed higher; the player can move
it up or mark it Important. Use the [Effect Debugger](Effect-Debugger) to see why.

- Each pack's file is its own effect, identified as `pack:<pack id>/<namespace>:<path>`. A pack that ships `assets/lootbeamsup/data/effects/basic.json` adds a second "Basic" (its card names the pack); it never replaces the mod's effect or another pack's.
- Pack effects are **read-only**: the card shows a lock, **Graph** opens a read-only viewer, and there is no Delete. **Copy** makes an editable copy in `config/lootbeamsup/effects/`, saved **disabled**; enable it when ready.
- **Enabled**, **Important** and the order can still be changed on the card. Those changes go to `config/lootbeamsup/definition_overrides.json`, keyed by the effect id; the pack file is never rewritten. A broken entry in that file is skipped with a warning; an unreadable file means "no overrides", not disabled effects.
- A file named `global_graph` is ignored with a warning (the name is reserved).
- A broken file stays visible in Effects with a warning and its errors in the tooltip; it never runs.

<!-- SHOT: pack-effect-card-readonly -->
![A pack effect card with the read-only lock and the pack name](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/pack-effect-card-readonly.png)

## Thumbnails

`assets/<namespace>/data/thumbnails/<path>.png` is the card picture of `assets/<namespace>/data/effects/<path>.json` in the same pack.

- A pack picture wins over the player's own capture and is read-only (**Retake preview** is hidden). Disabling the pack brings the local capture back.
- PNG only, at most 2 MiB. The card shows it cover-fitted (centred and cropped) into a portrait 92×152 area; in-game captures are stored at up to 384 px on the longer edge.

## Item groups

`assets/<namespace>/data/item_groups/<path>.json`:

```json
{
  "id": "mypack:treasure",
  "name": "Treasure",
  "items": ["minecraft:nether_star", {"id": "minecraft:enchanted_golden_apple", "count": 1}],
  "match": ["$minecraft:music_discs", "@mythicmod", "minecraft:diamond_sword+!epic"],
  "exclude": [{"id": "minecraft:music_disc_11", "count": 1}],
  "showInTooltip": true
}
```

- `id`: the stable id Targets and Conditions refer to. Without it the id is `<namespace>:<path>`.
- `items` / `exclude`: listed items (an id string or `{id, count, components}`).
- `match`: selectors, any of which adds an item. Inside one selector `+` means AND and `~` means NOT. Prefixes: item id, `@mod`, `$tag`, `!rarity`, `%name`, `^tooltip text`, `&nbt`, `#RRGGBB` (name colour), `*`. Invalid selectors are logged and never match.
- `showInTooltip`: show the group name in tooltips and nametags instead of the rarity.
- Pack groups are read-only in game. A player's own group with the same `id` overrides it.

See [Item Groups](Item-Groups) for the editor and priority rules.

## Node groups (graph palette templates)

`assets/<namespace>/data/node_groups/<path>.json` adds a template under **GROUPS** in the graph editor's palette. Make one in game (Ctrl+drag a frame around nodes, right click the frame → **Save group to palette**); it is written to `config/lootbeamsup/node_groups/<name>.json` and can be copied into a pack unchanged. Pack templates are read-only; inserting one makes an ordinary editable copy. The bundled ones are `lootbeamsup:default_particles` and `lootbeamsup:default_targets`.

## Data-driven post effects

Every post effect type, including the 25 bundled ones, is a JSON file plus GLSL shaders. Yours appear in the **Effect Type** list of every Post Effect node.

| What | Where |
|---|---|
| Type definition | `assets/<ns>/post_effects/<path>.json` → type id `<ns>:<path>` |
| Shaders | `assets/<ns>/shaders/<any>/<name>.fsh` (and `.vsh`), id `<ns>:<any>/<name>` |
| Shared include | `#include <lootbeamsup:post_effect.glsl>` |
| Display name | lang key `<ns>.postEffect.<path>` (otherwise the JSON `name`) |
| Parameter label / tooltip | `<ns>.postEffect.<path>.<parameter>` / `….<parameter>.description` |

The keys start with your effect's own namespace: `mypack:tint_pulse` uses `mypack.postEffect.tint_pulse`.

### JSON format

```json
{
  "name": "Soft bloom",
  "parameters": {
    "threshold":      {"type": "float", "default": 0.0, "min": 0, "max": 1, "step": 0.01},
    "radius":         {"type": "float", "default": 4.0, "min": 0.5, "max": 128, "unit": "pixels"},
    "downsampleRate": {"type": "int", "default": 2, "min": 0, "max": 4},
    "glow":           {"type": "bool", "default": true}
  },
  "targets": {
    "ping":  {"levels": "downsampleRate + 1"},
    "bloom": {"scale": 1.0}
  },
  "passes": [
    {"fragment": "lootbeamsup:post_effect/bloom/threshold",
     "inputs": {"colorTexture": "source"}, "output": "ping[0]", "values": ["threshold", 1.5]},
    {"for": "level", "from": 1, "to": "downsampleRate + 1", "passes": [
      {"fragment": "lootbeamsup:post_effect/common/copy",
       "inputs": {"colorTexture": "ping[level - 1]"}, "output": "ping[level]"}
    ]},
    {"fragment": "lootbeamsup:post_effect/common/copy",
     "inputs": {"colorTexture": {"target": "ping[downsampleRate]", "filter": "nearest"}},
     "output": "screen", "blend": "additive"}
  ]
}
```

**Top level**

| Field | Meaning |
|---|---|
| `name` | Display name, unless a translation exists |
| `parameters` | Up to 16, camelCase. `float`, `int` or `bool` with `default`, `min`, `max`, `step` (float), `unit` (`percent` and `degrees` change how the editor shows the value; anything else is a label). Values are clamped on use. |
| `targets` | Internal colour buffers: `scale` in (0, 1] of the screen (default 1); `levels` (default 1, at most 8) makes a mip chain where level `i` is halved `i` times, addressed `name[i]`. |
| `passes` | Steps in order: passes and loops |
| `perInstance` | `true`: run the passes once per item, each with its own anchor. Default: once per subject group. |
| `afterInstances` | For `perInstance` types: passes run once after the last item, without an anchor (Surface echo uses this to dim outside all its spheres). |
| `color` | `true`: the node shows **Effect color**; the resolved RGBA reaches the shader as `EffectTint`. |
| `itemHistory` | `{"step": <expr>, "lifetime": <expr>}` in game seconds: an item/player effect runs once per recorded pose, oldest first. Requires a `history` input; cannot be combined with `perInstance`. |

**Pass**

| Field | Meaning |
|---|---|
| `fragment` | Required shader id |
| `vertex` | Default `lootbeamsup:core/common/fullscreen` |
| `inputs` | Sampler name → input name, target level, or `{"target": …, "filter": "nearest"}` |
| `output` | A target level, or `screen` (default). A pass cannot read what it writes. |
| `blend` | `replace` (default), `additive` or `translucent` |
| `values` | Up to 8 numbers or expressions, read in the shader as `PassValues` / `lootPassValue(i)` |

**Loop**: `{"for": "level", "from": 0, "to": …, "passes": [...]}` runs its steps for `level = from … to − 1`; at most 64 iterations, nesting up to 4.

**Inputs a pass can read**

| Input | Contents |
|---|---|
| `source` | The subjects drawn alone (beam, particles, the item, …) |
| `sourceDepth` | Depth of that capture |
| `scene` | The screen before this effect runs |
| `sceneBeforeBeams` | The world after dynamic light, before beams were composed (can be made conditional with `"when": "<boolParameter>"`) |
| `depth` | Scene depth |
| `beamLayer` | All beams, particles, trails and objects as composed onto the screen |
| `beamPostLight` | Light added by earlier beam post effects such as bloom (also supports `"when"`) |
| `beamDepth` | Scene depth plus the beam core, so things can hide behind the beam |
| `silhouette` | The job's items as flat shapes in their own colour |
| `history` | The current recorded pose (for `itemHistory` types) |
| `endPortal` | The repeating texture of the Cosmic material |

**Expressions** (values, loop bounds, `levels`, target indexes): numbers, parameter names, loop variables, `+ - * / %`, parentheses, `pi`, `tau`, and `abs sign floor ceil round sqrt exp log sin cos tan radians degrees min max pow clamp mix`. Unknown names fail the file.

**Errors and limits**: an error names its path (`passes[1].inputs.scene: unknown input 'scen'`) and skips only that file. A type whose shaders fail to compile is disabled with one error per reload. One run stops after **512 pass executions** and reports an error. Buffers are RGBA8 without depth; parameters are numbers only.

### Shader inputs

The include declares one uniform block:

| Uniform | Contents |
|---|---|
| `OutSize` | output width, height, 1/width, 1/height |
| `Time` | item seconds, world seconds (wraps hourly), innermost loop iteration, its count |
| `Anchor` | item screen uv x, y; screen height of one block at its distance; its view distance in blocks |
| `Camera` | near, far, aspect, depth convention flags |
| `Params[4]` | parameters in declaration order (`lootParam(i)`) |
| `PassValues[2]` | the pass's `values` (`lootPassValue(i)`) |
| `InvViewProjection`, `AnchorRelative`, `SubjectOrigin`, `WorldPhase` | world-space reconstruction, item position relative to the camera, a stable per-subject seed, camera position modulo 256 |
| `EffectTint` | **Effect color** RGBA (white for types without `color`) |
| `EffectTintMode` | `x` is 1 when the player chose **Custom color**, 0 for **Inherit color** (then `EffectTint` holds the beam colour; a shader may use the subject's own colour instead, as Outline does) |

Helpers: `lootLinearDepth`, `lootBlocksFromAnchor`, `lootUvFromBlocks`, `lootSphereFrontMask`, `lootHash`, `lootNoise`, `lootHue`, `lootBeamTransmission`, `lootBeamOver`. Without an item (a trail-only job) the anchor is `(0.5, 0.5, 0, 0)` and `perInstance` types do not run.

Write `1.0 - smoothstep(near, far, x)` rather than `smoothstep(far, near, x)`; reversed edges are undefined in GLSL.

### Example: a pulsing tint

`assets/mypack/post_effects/tint_pulse.json`:

```json
{
  "name": "Tint pulse",
  "color": true,
  "parameters": {
    "speed":    {"type": "float", "default": 1.0, "min": 0.1, "max": 8, "step": 0.1},
    "strength": {"type": "float", "default": 0.6, "min": 0, "max": 1, "step": 0.01, "unit": "percent"}
  },
  "passes": [{
    "fragment": "mypack:post_effect/tint_pulse",
    "inputs": {"source": "source"},
    "output": "screen",
    "blend": "translucent"
  }]
}
```

`assets/mypack/shaders/post_effect/tint_pulse.fsh` (Minecraft 26.3):

```glsl
#version 330
#extension GL_ARB_separate_shader_objects : require

#include <lootbeamsup:post_effect.glsl>

uniform sampler2D source;

layout(location = 0) in vec2 texCoord;
layout(location = 0) out vec4 fragColor;

void main() {
    vec4 s = texture(source, texCoord);
    if (s.a <= 0.0) discard;
    float speed = lootParam(0);
    float strength = lootParam(1);
    float pulse = 0.5 + 0.5 * sin(Time.y * speed * 6.2831853);
    fragColor = vec4(EffectTint.rgb, s.a * strength * pulse * EffectTint.a);
}
```

`assets/mypack/lang/en_us.json`:

```json
{
  "mypack.postEffect.tint_pulse": "Tint pulse",
  "mypack.postEffect.tint_pulse.speed": "Pulses per second",
  "mypack.postEffect.tint_pulse.strength": "Strength"
}
```

Press F3+T, add a Post Effect node, choose **Tint pulse** and wire it into **Item Post Effects []**.

<!-- SHOT: pack-post-effect-type -->
![The example Tint pulse from a pack: its name and parameter labels come from the pack's lang file; the preview shows the item tinted](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/pack-post-effect-type.png)

### Shader format (Minecraft 26.3)

Minecraft 26.3 changed the shader dialect. Shaders in packs for 26.3 must:

- start with `#version 330` and `#extension GL_ARB_separate_shader_objects : require`;
- use `#include <namespace:file.glsl>` instead of `#moj_import`;
- put `layout(location = N)` on every `in` and `out` variable.

The same shader for older Minecraft versions uses `#version 150`, `#moj_import <lootbeamsup:post_effect.glsl>` and plain `in`/`out`. A pack that targets both needs two shader sets (for example two packs, or pack overlays).

Be careful: a shader file under `assets/*/shaders/` whose `#include` cannot be resolved can make the game's whole shader reload fail. Keep includes to files you ship or to `lootbeamsup:` and `minecraft:` includes.

## VFX materials and animated effects

`assets/<ns>/vfx_materials/<path>.json` (pipeline `<ns>:material/<path>`), `assets/<ns>/animated_effects/<path>.json` (id `<ns>:<path>`) and OBJ models in `assets/<ns>/models/vfx/`. Generated material shaders follow the running Minecraft version automatically. Format and a Blender recipe: [VFX Graph and Particle Scripts](VFX-Graph-and-Particle-Scripts).

## Particle scripts

`assets/lootbeamsup/particles/scripts/<name>.exl` (or `.lua`), modules in `particles/scripts/lib/`. Use the `lootbeamsup` namespace: effects store only the script name. A file named `default` is ignored; start from `default_lua.exl`. Scripts run in a sandbox with an instruction budget; see [VFX Graph and Particle Scripts](VFX-Graph-and-Particle-Scripts#particle-scripts).

## Reloading and checking

- **F3+T** reloads everything: effects, groups, templates, thumbnails, post effect types, shaders, materials and scripts. The Effects screen also has **Reload effects**, the Item Groups screen **Reload groups**.
- Broken files are skipped and logged; check `logs/latest.log`. Failed Lua scripts are listed on the **Compatibility** screen.
- A pack that still contains `custom_rarities.json` (removed in 5.x) gets one chat message and a **Custom rarities** entry on the Compatibility screen; move those rarities to item groups with labels.
