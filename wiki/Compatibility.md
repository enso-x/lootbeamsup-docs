# Compatibility

## Minecraft versions and loaders

| Minecraft | Loaders | Latest mod version |
|---|---|---|
| 26.3 | Fabric (also Quilt), NeoForge | 5.5.0 |
| 26.2 | Fabric (also Quilt), NeoForge | 5.2.0 (5.5.0 follows) |
| 26.1.2 | Fabric (also Quilt), NeoForge | 5.2.0 (5.5.0 follows) |
| 1.21.11 | Fabric (also Quilt), Forge, NeoForge | 5.2.0 (5.5.0 follows) |

Forge is not built for 26.x. LootBeamsUp draws everything on the client; a server does not need it installed. Servers can still shape it through their resource pack (see [Server Rules](Server-Rules)).

The rest of this page describes Minecraft 26.3.

## The Compatibility screen

LootBeamsUp menu → **Compatibility** (hint: *Sodium, Iris, packs*). It shows what was detected and how well each part works, with a status: **Works**, **Limited** or **Off**. Problems are also reported once in chat (*Details: LootBeamsUp menu (key) → Compatibility*) and in detail in the log.

| Entry | What it tells you |
|---|---|
| Render mode line | *Render mode: Vanilla / Sodium / Iris shader pack · Improved transparency: on / off* |
| **Sodium** | Whether terrain colours can be captured through Sodium (see below) |
| **Iris** | Shader pack state and what LootBeamsUp does under it |
| **Render stages** | Shown when another mod replaced terrain drawing and the stages LootBeamsUp waits for are not reported; terrain colour capture and the effects that need it are then off |
| **Lua scripts** | Particle or animated-effect scripts switched off until the next reload because they failed or ran too long |
| **Server rules** | Active rules from a server resource pack |
| **Custom rarities** | A resource pack still contains the removed `custom_rarities.json` |

Without any renderer mod it says *No renderer mods found: LootBeamsUp renders on top of vanilla.*

<!-- SHOT: compat-screen-iris -->
![The Compatibility screen with Sodium and an Iris shader pack](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/compat-screen-iris.png)

## Sodium

Supported. Sodium has no stable release for Minecraft 26.3 yet; LootBeamsUp 26.3 is made and tested against **Sodium 0.9.3-beta.3**.

- *Supported*: terrain colours are captured through Sodium and beam light looks as without it.
- With an untested Sodium version, beams and effects work, but terrain colours are not captured, so beam light uses the shaded scene colour (slightly brighter, less accurate).
- If hooking into Sodium fails, the screen says so; beams and effects keep working.

## Iris shader packs

Tested with **Iris 1.11.7**.

- **No shader pack selected**: works like Sodium.
- **Shader pack active**: beams, particles, trails, bloom, cosmic effects and post effects are drawn on top of the pack's final image with LootBeamsUp's own post effects. Particles keep their colours.
- If another mod blocks the point after world rendering that LootBeamsUp draws at, beams fall back to a compatibility mode and post effects (bloom, glare, beam lighting) and cosmic effects are off. The screen and the log say so.

Known issues with a shader pack:

- **Item post effects can flicker.** Outline and other effects that redraw the item flicker, because the pack jitters its image every frame (temporal anti-aliasing) and LootBeamsUp's redrawn item does not.
- Beam light is computed from the pack's final image rather than the scene's own surface colours.
- Effects are not affected by the pack's fog and are drawn over its blur (depth of field, motion blur).

**Iris on Vulkan is not supported**: Iris runs shader packs only on OpenGL. On Minecraft's Vulkan renderer Iris is inactive and LootBeamsUp works like with Sodium; the Compatibility screen says *Vulkan backend: Iris is inactive here (shader packs need OpenGL)*.

## Improved Transparency (26.3)

Minecraft 26.3's **Improved Transparency** video option (which replaced Fabulous graphics) is supported. LootBeamsUp draws its effects after the game's transparency, so they look the same with the option on or off. The Compatibility screen shows the option's state.

## Experimental Vulkan renderer

LootBeamsUp works on Minecraft 26.3's experimental Vulkan renderer; it was tested on an NVIDIA GPU. Other GPUs and drivers are less tested. Shader packs do not run there (see above). If something draws wrong on Vulkan, compare with the default OpenGL renderer and report both. <!-- VERIFY: Vulkan tested on other GPU vendors since 5.2.1? -->

## Resource packs with shaders

Packs that bring their own LootBeamsUp shaders (post effects, VFX materials) must use the 26.3 shader format: `#include` instead of `#moj_import`, and `layout(location = …)` on inputs and outputs. The bundled shaders are already converted. Details: [Resource Packs](Resource-Packs#shader-format-minecraft-263).

## Other mods

- Mods that replace terrain rendering can stop the stage events LootBeamsUp listens to; the **Render stages** entry then appears and terrain colour capture (used by beam light) is off. Beams and effects still draw.
- The `/lootbeams` developer commands exist only in development environments.
- See also [FAQ and Limits](FAQ-and-Limits).
