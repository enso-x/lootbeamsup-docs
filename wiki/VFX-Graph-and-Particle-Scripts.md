# VFX Graph and Particle Scripts

Two ways to go beyond the built-in settings:

- the **VFX graph (beta)**: animated geometry (quads, OBJ meshes) with node-based animation and node-based materials compiled to shaders;
- **particle scripts**: Lua (ExLua) files that decide where particles spawn and how they move.

Both are loaded from resource packs and reloaded with **F3+T**. Both are for pack authors; players only pick them from a list.

## VFX graph (beta)

### What it is for

A beam's **Beam Appearance** can be **Animated effect**. Then **Animated Effect** names an asset, `assets/<namespace>/animated_effects/<path>.json`, chosen by its id `<namespace>:<path>` (for example `lootbeamsup:examples/tornado_beta`). An animated effect is a list of **parts** (`quad`, `mesh` from an OBJ model, `dynamicMesh`), plus two optional graphs:

| Graph | Runs | Controls |
|---|---|---|
| **Effect graph** (`effectGraph` inside the animated-effect JSON) | once per frame per effect instance | each part's position, rotation, scale, size, colours, alpha, visibility and four material fields |
| **Material graph** (`assets/<ns>/vfx_materials/<path>.json`) | compiled into a shader on F3+T | per-vertex offset, surface colour, emission, alpha and alpha clip |

The bundled examples live in `assets/lootbeamsup/animated_effects/examples/`: `droplight_like`, `ground_effect_like`, `lightning_sphere`, `loot_beam_like`, `static_ground`, `tornado_beta`.

It is a beta: there are no particle contexts, GPU spawning, subgraphs or custom function nodes, and a material has exactly four float fields.

### The editor

Open the LootBeamsUp menu and choose **Effect Graph** (hint: *Animated materials*). The screen title is **Beta VFX Graph**.

- Toolbar: **Node library**, **Previous asset** / **Next asset** and an asset list (effect and material graphs; unsaved ones marked `*`), **Frame all nodes (Ctrl+F)**, **Save the workspace override (Ctrl+S)**, **Save and reload resources to apply the graph**, **Inspector**, **World preview**.
- **NODES** library, grouped into **Constants**, **Inputs**, **Math**, **Logic**, **Vectors**, **Textures**, **Procedural**, **UV**, **Outputs**, with search. Click to add a node in the middle of the view.
- Canvas: *LMB move/connect · RMB input/wire: disconnect · Del delete · Ctrl+D duplicate · Ctrl+F frame · Ctrl+S save*. Ports are typed by vector size (scalar, vec2, vec3, vec4); a scalar can go anywhere, other size mismatches and cycles are refused.
- **Inspector**: **SETTINGS** and **INPUTS** of the selected node.
- **World preview**: the effect on the item in your main hand (then off hand, otherwise a diamond). Drag to orbit, wheel to zoom.
- Edits are checked by the real compilers after a short pause; the status line shows **Graph is valid** or **Invalid: …**, and the node named in the error is outlined red.
- Saving writes a **workspace override** to `config/lootbeamsup/vfx-graph-workspace.json`; the pack's own file is never rewritten. **Save and reload resources to apply the graph** applies it to the preview and the world. Delete the override to fall back to the pack's version.
- Leaving with unsaved edits asks **Save** / **Discard** / **Cancel**.

If the preview stays empty, a Lua or graph error switched that instance off; the details are in the log.

<!-- SHOT: vfx-graph-editor -->
![The Beta VFX Graph editor with a material graph and the world preview](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/vfx-graph-editor.png)

### Effect graph nodes

- constants: `float`, `vector2`, `vector3`, `vector4`, `color`;
- data: `source` (`effectTime` in seconds, `currentRenderTime`, `deltaTime`, `partialTicks`, `itemAge`, distance/fade, beam colours, `config.beam.*` values), `parameter`, `partProperty`, `curve`;
- math: `add`, `subtract`, `multiply`, `divide` (near zero gives 0), `power`, `minimum`, `maximum`, `sine`, `cosine`, `absolute`, `floor`, `ceiling`, `fraction`, `oneMinus`, `negate`, `normalize`, `length`, `lerp`, `clamp`, `remap`;
- logic: `greaterThan`, `lessThan`, `and`, `or`, `select`;
- construction: `combine2`, `combine3`, `combine4`;
- output: `partOutput` (writes one property of one part).

### Materials

A material is `assets/<namespace>/vfx_materials/<path>.json`; parts use it as pipeline `<namespace>:material/<path>`.

```json
{
  "formatVersion": 1,
  "primitive": "triangles",
  "blend": "translucent",
  "depthWrite": false,
  "cull": false,
  "shaderFields": ["time", "customX", "customY", "customZ"],
  "textures": {"Sampler0": "mypack:textures/vfx/mask.png"},
  "graph": {"formatVersion": 1, "nodes": [], "links": []}
}
```

- `primitive`: `triangles` for `mesh` parts, `quads` for `quad` parts. One material serves one primitive; use two files for both.
- `shaderFields`: the four float channels the effect graph writes with `partOutput` (property `shaderFloat`).
- Material nodes: `uv`, `position`, `normal`, `vertexColor`, `viewDirection`, `time`, `customX/Y/Z`; `texture2D`, `gradient`; `gradientNoise` / `perlinNoise`, `voronoi`, `fresnel`; `rotateUv`, `twirl`; constants and math; `vertexOutput.positionOffset` and the required `surfaceOutput` (`color`, `alpha`, `emission`; `alphaClip` is a setting).
- A material whose shader fails to compile is rejected at reload and logged; it no longer crashes the game or fails the whole reload.
- Parts are depth-tested by default (hidden behind blocks and grass). Use `"depthTest": false` only for effects that should show through walls.

### From Blender to a pack (tornado recipe)

1. In Blender apply transforms (Ctrl+A, Rotation & Scale), put the narrow end at `Y = 0`, widen along `+Y`, origin at the item point.
2. Unwrap with V running bottom to top; triangulating is optional.
3. Export Wavefront OBJ with **UV Coordinates** and **Normals** (no MTL needed) to `assets/<ns>/models/vfx/tornado.obj`.
4. Copy `assets/lootbeamsup/vfx_materials/tornado_beta.json` to `assets/<ns>/vfx_materials/tornado.json`.
5. Create `assets/<ns>/animated_effects/tornado.json` with a `mesh` part: model `<ns>:models/vfx/tornado.obj`, pipeline `<ns>:material/tornado`.
6. Effect graph: `effectTime × degreesPerSecond` into the Y of a `combine3` → `partOutput.rotation`; also write `effectTime` into the material field `time`.
7. Material graph: scroll `uv + time × speed`, feed noise and voronoi, multiply the masks, use the result as gradient position and alpha.
8. Enable the pack, press F3+T, choose `<ns>:tornado` as the beam's **Animated Effect**.

## Particle scripts

Every **Particle Emitter** has a **Particle Script**:

| Script | What it is |
|---|---|
| **Default (Java)** (`default`) | Built in, runs in Java. Fastest. A pack cannot replace it: a script file named `default` is ignored with a warning. |
| **Default (Lua)** (`default_lua`) | The same logic as Lua, file `assets/lootbeamsup/particles/scripts/default_lua.exl`. It exists as the template for your own scripts. |
| your scripts | Any other file in `particles/scripts/` |

### Where custom scripts go

```
assets/lootbeamsup/particles/scripts/sparkle.exl      → listed as "sparkle"
assets/lootbeamsup/particles/scripts/lib/mymath.exl   → module, require("mymath")
```

- Put scripts in the `lootbeamsup` namespace. Effects store only the script name (`"script": "sparkle"`), which is resolved in that namespace. <!-- VERIFY: scripts in other namespaces are discovered but an effect saves only the last path part, so they cannot be referenced reliably -->
- Extensions: `.exl`, `.exlua`, `.luex` (ExLua syntax) or `.lua` (plain Lua 5.2). Within one pack `.exl` wins over the others; a higher-priority pack wins over a lower one whatever the extension.
- Modules in `particles/scripts/lib/` load with `require("name")` (or `require("lib.name")`). Bundled modules: `color`, `easing`, `geom`, `mathx`, `noise3d`, `rng`, `spline`, `utils`, `vec3`.

<!-- SHOT: particle-script-select -->
![The Particle Script list of a Particle Emitter node](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/particle-script-select.png)

### Callbacks

A script defines global functions. Every callback receives `(particle, itemEntity, player, config)`. A callback you leave out uses the built-in default's.

| Callback | When |
|---|---|
| `onCreate` | Once when the particle spawns (the default sets size, velocity, start position) |
| `onUpdate` | Every tick (the default updates velocity: orbit, attraction) |
| `onMove` | After the particle moved |
| `onDespawn` | When it is removed |

**`particle`** (methods, call with `:`):

| Read | Write |
|---|---|
| `getId()`, `getAge()`, `getMaxAge()` | `setPosition(x, y, z)`, `setLastPosition(x, y, z)` |
| `getX()`, `getY()`, `getZ()` | `setVelocity(vx, vy, vz)` |
| `getVx()`, `getVy()`, `getVz()` | `setColor(r, g, b[, alpha])` |
| `getSize()`, `getTexture()`, `getColor()` | `setSize(size)`, `setTexture(id)` |
| `getBoundingBox()` (`minX` … `maxZ`) | `kill()` |

**`itemEntity`**: `id`, `x`, `y`, `z`, `age`, `yaw`, `isOnGround`, `isAlive`.
**`player`**: `x`, `y`, `z`, `eyeX`, `eyeY`, `eyeZ`, `yaw`.
**`config`**: the emitter's settings by their JSON names (`count`, `size`, `radius`, `speedX`, `orbitMode`, `isSpinAroundBeam`, …) and its trail settings under `config.trails`. Driven values arrive already evaluated for this particle, along with `lifetimeProgress`, `movementOverLifetime` and `alphaOverLifetime`.

**The arguments are read-only and filled once per tick.** `itemEntity`, `player` and `config` are shared views refreshed once per client tick, not per call; writing to them is a script error (and switches the script off). Keep your own state in local tables. Only the particle is yours to change.

### A minimal custom script

`assets/lootbeamsup/particles/scripts/rising_sparks.exl`:

```lua
-- Sparks rise straight up, turn white and fade out as they age.
-- Colour channels and alpha are 0..1.
-- onCreate and onMove are left out: the built-in default places the particle.

function onUpdate(particle, itemEntity, player, config)
    particle:setVelocity(0.0, config.speedY, 0.0)
    local t = particle:getAge() / math.max(particle:getMaxAge(), 1)
    particle:setColor(1.0, 1.0, 1.0, 1.0 - t)
end

function onDespawn(particle, itemEntity, player, config)
end
```

Pick **rising_sparks** in the emitter's **Particle Script** after F3+T. To start from the full default logic, copy `default_lua.exl` under a new name and change it.

### Sandbox and limits

Scripts from resource packs are untrusted, so they run in a sandbox:

- Available: base library, `require` (modules from `lib/` only), `bit32`, `table`, `string`, `math`. Not available: `io`, `os`, `luajava`, `debug`, `coroutine`, `dofile`, `loadfile`, `collectgarbage`; `load` compiles text only.
- No Java objects reach Lua.
- Budget: 10 million instructions to load a script, 1 million per callback. Endless loops and endless recursion stop with an error instead of freezing the game. `string.rep` is capped at 1 MiB.
- A script that fails to load, errors in a callback or runs out of budget is **switched off until the next resource reload**. Its particles fall back to the built-in default. The Compatibility screen lists it under **Lua scripts** (*Disabled until resources reload because they failed or ran too long*), you get one chat line, and the log has the stack trace.

### Cost

A Lua callback runs for every particle every tick. The built-in **Default (Java)** does the same work without the Lua interpreter and is much cheaper with many items. Use a Lua script only when you need behaviour the settings cannot give, and keep callbacks short. See [Debugging and Performance](Debugging-and-Performance).

### ExLua in one minute

`.exl` files accept, on top of Lua 5.2: compound assignment (`+=`, `-=`, `*=`, `/=`), `??` (nil only), `?.`, pipelines `|>`, arrow functions with default and named arguments, classes, template strings `f"…{x}…"` and destructuring.

```lua
local lerp = (a, b, t = 0.5) => a + (b - a) * t
local strength = settings?.strength ?? 1.0
alpha *= strength
```

The VM is still Lua 5.2: use `bit32` for bit operations; there are no 64-bit integers.
