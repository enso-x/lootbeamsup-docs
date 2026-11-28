# LootBeamsUp

LootBeamsUp makes dropped items easy to spot. Items on the ground can get a
**loot beam**, real **light** that brightens the blocks around them,
**particles** and **trails**, a **nametag** above the item, a custom drop
sound, 3D objects and planes, and **post effects** (screen-space effects such as
bloom or an outline around the item or the player).

Everything an item looks like is described by an **effect**: a small node
graph you edit in game. An effect says *which items* it applies to (Targets),
*when* parts of it are shown (Conditions and Gates) and *what* is drawn (Beam,
Light, Particle Emitter, Post Effect and so on). Effects can come from you, from
the mod itself, or from resource packs, and server owners can limit what
players may turn on.

<!-- SHOT: home-hero -->
![Dropped items with beams, light and particles](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/home-hero.png)

## Features at a glance

| Feature | What it gives you | Page |
|---|---|---|
| In-game menu | One key opens everything | [Getting Started](Getting-Started) |
| Effects library | All effects as cards: enable, mark important, copy, reorder, debug | [Effects](Effects) |
| Effect graph editor | Build an effect from nodes; live preview | [Graph Editor](Graph-Editor) |
| Targets and Conditions | ~30 checks: item, rarity, tag, group, enchantment, name, NBT, ground, dimension, biome, weather, block below… | [Conditions](Conditions) |
| Item groups | Reusable item sets with an optional tooltip label | [Item Groups](Item-Groups) |
| Effect debugger | "Why does this item look like this?" | [Effect Debugger](Effect-Debugger) |
| Beam, light, particles, trails, nametags | All the visual settings | [Visual Settings](Visual-Settings) |
| Post effects | Bloom, outlines and other screen-space effects on items and players | [Post Effects](Post-Effects) |
| VFX graph and particle scripts | Animated materials and scripted particles | [VFX Graph and Particle Scripts](VFX-Graph-and-Particle-Scripts) |
| Resource packs | Ship effects, groups, node groups and thumbnails in a pack | [Resource Packs](Resource-Packs) |
| Server rules | Limit what clients may show, from a server resource pack | [Server Rules](Server-Rules) |
| Debugging and performance | Load meter, render timings, tips for many items | [Debugging and Performance](Debugging-and-Performance) |
| Compatibility | Sodium, Iris and shader packs, Vulkan | [Compatibility](Compatibility) |
| FAQ and limits | What is and is not possible; upgrading from 5.2 | [FAQ and Limits](FAQ-and-Limits) |
| Addon API | Other mods add their own checks to Targets and Conditions, beam colors and their own rarities (name and color) | [Addon API](Addon-API) |

## How it works in one paragraph

Each dropped item picks **exactly one** effect: important effects first, then
the effect whose Target matches the item most specifically, then the one higher
in the Effects list. Out of the box the **Global** effect is active: it shows a
beam, light and particles for equipment and for items above Common rarity while
they lie on the ground. Copy one of the built-in effects, point its Target at
the items you want and enable it, and those items get your look. See
[Getting Started](Getting-Started).

## Supported versions

| Minecraft | Loaders | Latest mod version |
|---|---|---|
| 26.3 | Fabric (also Quilt), NeoForge | 5.5.0 |
| 26.2 | Fabric (also Quilt), NeoForge | 5.2.0 (5.5.0 follows) |
| 26.1.2 | Fabric (also Quilt), NeoForge | 5.2.0 (5.5.0 follows) |
| 1.21.11 | Fabric (also Quilt), Forge, NeoForge | 5.2.0 (5.5.0 follows) |

This wiki describes 5.5.0. Versions before 5.5.0 used presets instead of effects.

LootBeamsUp is a client-side mod. A server does not need it; server owners
can still set rules through a server resource pack (see [Server Rules](Server-Rules)).

## Downloads

- [Modrinth](https://modrinth.com/mod/loot-beams-up)
- [CurseForge](https://www.curseforge.com/projects/1161712)

## Pages

- [Getting Started](Getting-Started)
- [Effects](Effects)
- [Graph Editor](Graph-Editor)
- [Conditions](Conditions)
- [Item Groups](Item-Groups)
- [Effect Debugger](Effect-Debugger)
- [Visual Settings](Visual-Settings)
- [Post Effects](Post-Effects)
- [VFX Graph and Particle Scripts](VFX-Graph-and-Particle-Scripts)
- [Resource Packs](Resource-Packs)
- [Server Rules](Server-Rules)
- [Debugging and Performance](Debugging-and-Performance)
- [Compatibility](Compatibility)
- [FAQ and Limits](FAQ-and-Limits)
- [Addon API](Addon-API) (for mod developers)
