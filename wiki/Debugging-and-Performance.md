# Debugging and Performance

Tools for finding out why an item looks the way it does, what the renderer is doing, and where frame time goes.

## The Debug category

Open the LootBeamsUp menu → **Configuration**; the **Debug** settings are on the Base Configuration node of the global graph. **Debug settings are session only**: they are never saved and every launch starts with them off. A server can switch the render-target views off with its [rules](Server-Rules) (`debug`).

| Setting | Default | What it does |
|---|---|---|
| **Show Beam FBO** | off | Shows the beam buffer (beams, particles, trails, objects as drawn before composition) on screen. |
| **Show Depth FBOs** | off | Shows the depth buffers the renderer uses. **Debug Depth Near** (0.002) and **Debug Depth Far** (1.0) set the range mapped to black…white, from 0.001 to 512. |
| **Show Post Effect Buffers** | off | Shows every internal buffer of every post effect that ran this frame (bloom levels, glare, …). Useful when a bloom does not appear: look at its first level. |
| **Show Light FBOs** | off | Shows the light buffers used for light cast by beams. |
| **Show Trail Mesh** | off | Draws trail centre lines (yellow), strip edges (cyan) and every cross-section (magenta) in the world. |
| **Log Render Timings** | off | Every 5 seconds writes to the log how many milliseconds per frame each LootBeamsUp pass takes on the CPU and the GPU. |

The buffer views appear as a grid of thumbnails over the game screen.

<!-- SHOT: debug-post-buffers -->
![Show Post Effect Buffers: bloom levels drawn over the screen](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/debug-post-buffers.png)

## Reading Log Render Timings

1. Turn on **Log Render Timings** and save the global graph (debug settings only take effect after a successful save).
2. Play for at least 5 seconds with the scene you want to measure.
3. Open `logs/latest.log` in the game directory (in launchers: the instance folder → `logs`).

Each report looks like this (values are examples):

```
Render timings over 5.0 s: 58 fps, per frame 64.0 items, 0.0 lights, 3.0 post jobs; ms per frame CPU / GPU (GPU from 290 frames):
  lootbeamsup_tick                  1.204 / -
  lootbeamsup_item_submit           0.850 / -
  lootbeamsup_stages                0.120 / -
  lootbeamsup_albedo_terrain        0.000 / 0.000
  lootbeamsup_frame_end             6.900 / 2.400
  lootbeamsup_beams                 1.300 / 0.300
  lootbeamsup_particles_trails      2.100 / 0.500
  lootbeamsup_post_jobs             1.800 / -
  lootbeamsup_post_effects          1.200 / 1.100
  lootbeamsup_post_soft_bloom       0.400 / 0.600
  ...
```

- The header gives frames per second and, per frame, the items with an effect, lights and post-effect jobs.
- Each line is **CPU ms / GPU ms per frame**. `-` means the section is CPU only. GPU times come from GPU timestamp queries and arrive a few frames late.
- `frame_end` contains the sections after it (`albedo_items`, `beams`, `particles_trails`, `post_jobs`, `light_*`, `lights`, `post_inputs`, `beam_compose`, `post_effects`, `overlays`).
- `lootbeamsup_post_<type>` lines show each post effect type separately, so you can see which one is expensive.
- `tick` is the mod's per-tick work (particle scripts run here); `particles_trails` is particle and trail drawing.

The same sections are always visible as `lootbeamsup_*` in the F3 profiler and in profilers such as spark, even with the option off.

## Dropping a stack on a grid

Key binding **Debug: drop the held stack on a grid** (category Loot Beams Up, **unbound** by default; set it in Options → Controls). It drops the whole selected stack as single items on a grid in front of you, 1.5 blocks apart so they do not merge back, with a 3-second pickup delay. Use it to see how an effect behaves with many items, for example a stack of 64.

It works only in a singleplayer world (*Dropping a stack on a grid works only in a singleplayer world*).

## The effect debugger

"Why does this item look like this?" The **Effect Debugger** shows every candidate effect for the item in your hand, which one wins and why, and each Target, Condition and Gate. Open it from **Effects** (**Debug**), from an effect card's bug button, or with the key **Inspect the held item's effects** (unbound by default). See [Effect Debugger](Effect-Debugger).

## Performance

### What costs the most

Roughly from heaviest to lightest:

1. **Post effects**, especially per-item ones and those with many passes or blurs, multiplied by the number of items. Each subject kind with a chain is drawn again into its own buffer before the chain runs. See the catalogue on [Post Effects](Post-Effects).
2. **History post effects** (Temporal echo): each recorded copy is drawn and processed again; the count grows with *Copy lifetime ÷ Time between copies*.
3. **Particles with Lua scripts**: a Lua callback runs for every particle every tick.
4. **Light**: a frame with any beam light captures the terrain's colours and shades every light.
5. **Trails** whose width or opacity follows time, a channel or particle age (the mesh is rebuilt every frame).
6. Beams, plane and object effects: cheap.

### The load meter

Every card in **Effects** shows **Load:** with a segmented meter, estimated from the passes and texture reads of everything that reaches the Effect Output. Solid segments always run; faded ones are what Gates and Picks may add. It turns medium from 40 and heavy from 80; 120 fills it. Hover it to see the parts. It is an estimate, not a measurement: use **Log Render Timings** for real numbers.

<!-- SHOT: load-meter-tooltip -->
![The load meter tooltip on an effect card](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/load-meter-tooltip.png)

### Many items

5.5.0 made many items on screen much cheaper: the default particle script runs in Java, script arguments are filled once per tick, particle and trail drawing allocate nothing per vertex, trail meshes are built in parallel, and soft bloom adds all its levels in one pass. On the author's machine, 64 items with the heaviest bundled effect run at about 27 FPS, compared with about 4 FPS before 5.5.0. <!-- VERIFY: 27 FPS / 4 FPS figures and which effect was "the heaviest" -->

### Tips

- Prefer **Default (Java)** over Lua scripts for particles. Copy `default_lua.exl` only when you need different behaviour.
- Put expensive post effects behind a Gate (for example only for epic items, or only while the item is on the ground) so they run only when needed; the load meter shows them faded.
- Use the item's own chain for item effects; the same chain on the beam **and** the item runs twice.
- Lower **Blur Radius** / **Blur Iterations** of Soft bloom, or raise **Downsample Rate**.
- Keep trail width and opacity curves on **Trail position** (the default) so trail meshes can be reused.
- Lower **Beam Render Distance** and **Particles Count**, or shorten **Copy lifetime** on history effects.
- With an Iris shader pack, the pack itself usually costs far more than the mod; check with and without it.

### Measuring a change

1. Bind **Debug: drop the held stack on a grid**, take a stack of 64, drop it.
2. Turn on **Log Render Timings**, wait 10 seconds, read the last two reports.
3. Change one thing (switch an effect off, change a parameter) and compare.
