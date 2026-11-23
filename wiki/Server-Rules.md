# Server Rules

A server can limit what LootBeamsUp shows on its players' clients by putting one file into its server resource pack. No server-side mod or plugin is needed.

- The rules apply while the pack is loaded: the game applies a server pack when you join and removes it when you leave, so the rules come and go with it.
- **The player's own settings are never changed.** The rules are applied on top, as the last step; after leaving the server everything looks as the player set it.
- This makes a normal client follow the rules. It is not anti-cheat: a modified client can ignore them.

## The file

`assets/lootbeamsup/data/restrictions.json` in any resource pack (the namespace must be `lootbeamsup`):

```json
{
  "formatVersion": 1,
  "disabled": ["particles", "postEffects"],
  "fields": {
    "beam.height": { "max": 4.0 },
    "beam.renderDistance": { "min": 8, "max": 64 },
    "nametags.renderStackCount": { "value": false }
  }
}
```

| Key | Meaning |
|---|---|
| `formatVersion` | `1` |
| `disabled` | Feature ids (table below). A disabled feature neither runs nor draws, whatever the player's settings, effects or conditions say. |
| `fields` | Setting id → rule. Settings that are not listed are not restricted. |

A rule has:

- `value`: the forced value, any JSON the setting accepts (a number, a boolean, an enum name, a curve object, a list, …);
- `min` / `max`: a range for number settings, including curves and other driven values. Driven values are clamped where they are evaluated; curves over a lifetime have their keys clamped;
- both: the value is forced, then clamped into the range.

Limits: plain JSON only, the file at most 64 KiB, at most 512 `fields` and 64 `disabled` entries. At most 16 packs with this file are read (the highest-priority ones).

### pack.mcmeta for every Minecraft version

The pack only holds LootBeamsUp data, so one `pack.mcmeta` can declare every version:

```json
{
    "pack": {
        "description": "Server rules",
        "pack_format": 15,
        "supported_formats": [15, 64],
        "min_format": 15,
        "max_format": 9999
    }
}
```

If your server pack already exists, just add `assets/lootbeamsup/data/restrictions.json` to it.

## Feature ids (`disabled`)

| Id | What stops |
|---|---|
| `beam` | The beam itself, any appearance |
| `animatedEffects` | Beams whose appearance is an animated effect (VFX graph) |
| `objectEffects` | Object (OBJ model) effects |
| `planeEffects` | Plane (ground) effects |
| `particles` | Particle emitters, and with them their trails |
| `trails` | Particle trails only |
| `postEffects` | Every post effect: beam, item, player, objects, planes, particles, trails |
| `itemPostEffects` | Only post effects on the item itself (Outline and the like) |
| `playerPostEffects` | Post effects on a player's model, including its afterimages |
| `light` | Dynamic light from beams |
| `nametags` | Item nametags |
| `tooltips` | Advanced (screen), world and item-frame tooltips |
| `dropSound` | The custom drop sound |
| `debug` | Debug views of the mod's render targets |

## Setting ids (`fields`)

A setting id is `<category>.<field>`. The editor shows it in brackets at the end of every setting's tooltip, for example `[beam.height]`. Field names are the JSON names listed on [Visual Settings](Visual-Settings).

| Category | Covers | Examples |
|---|---|---|
| `beam` | Beam node | `beam.height`, `beam.radius`, `beam.alpha`, `beam.renderDistance`, `beam.requireOnGround`, `beam.appearance`, `beam.colorShimmer` |
| `light` | Light node | `light.radius`, `light.intensity`, `light.type` |
| `groundEffect` | **all** plane effects | `groundEffect.radius`, `groundEffect.alpha` |
| `objectEffect` | **all** object effects | `objectEffect.scale`, `objectEffect.renderMode` |
| `particles` | **all** particle emitters | `particles.count`, `particles.lifetime`, `particles.size` |
| `trails` | the trails of **all** emitters | `trails.width`, `trails.lengthBlocks`, `trails.chance` |
| `postEffect` | **all** post effect definitions | `postEffect.type` |
| `channels` | **all** channels | `channels.period` |
| `nametags` | nametags and tooltips | `nametags.renderNametags`, `nametags.nametagScale`, `nametags.renderStackCount` |
| `items` | item settings | `items.colorOverrides` |
| `sound` | drop sound | `sound.soundVolume` |
| `debug` | debug options | `debug.showBeamFBO` |

Settings of list entries (emitters, trails, plane and object effects, post effects, channels) use the list's category and apply to every entry.

Not covered by `fields`: parameters of animated effects and settings of VFX graph nodes (they have no setting id). Disable `animatedEffects` to stop those.

## Examples

**Beam height at most 4 blocks**

```json
{ "formatVersion": 1, "fields": { "beam.height": { "max": 4.0 } } }
```

**No post effects at all**

```json
{ "formatVersion": 1, "disabled": ["postEffects"] }
```

**A calm survival server**: no particles, light or player effects; beams only within 8–48 blocks; small nametags.

```json
{
  "formatVersion": 1,
  "disabled": ["particles", "light", "playerPostEffects"],
  "fields": {
    "beam.renderDistance": { "min": 8, "max": 48 },
    "beam.height": { "max": 6.0 },
    "nametags.nametagScale": { "max": 0.8 }
  }
}
```

**Force a fixed look for one setting**

```json
{ "formatVersion": 1, "fields": { "beam.blending": { "value": "additive" } } }
```

Write choices the way effect files store them (`"colored"`, `"additive"`, `"translucent"` for blending). <!-- VERIFY: forced enum value "additive" is accepted by the rules parser -->

## Several packs

The strictest rule wins:

- `disabled` lists are combined.
- Ranges intersect: the largest `min` and the smallest `max`. If two ranges do not overlap, the narrower one applies and the conflict is reported.
- Different forced `value`s: the higher-priority pack wins, and the conflict is reported.

## Broken parts are skipped

Unknown ids, wrong types and malformed parts are skipped; the rest of the file still applies. Each skipped part is logged once per reload with the prefix `[Server rules]` and counted on the Compatibility screen (*N parts of the rules were skipped; the log lists them.*). If nothing in a file could be applied, the Compatibility screen says so.

## What players see

- **Lock icons.** In the Configuration editor every setting row has a lock column before its label. A restricted setting shows a lock; its tooltip says **Disabled by the server**, **Set by the server to X** or **Limited by the server to min–max**, followed by *Your value is kept and applies again without the server's rules.* Editing stays possible and changes the player's own value.
- **Compatibility screen.** A **Server rules** entry: *Resource pack X limits LootBeamsUp on this server: … Your own settings are kept and apply again without the pack.*
- **Chat.** The rules are announced once in chat, pointing to the Compatibility screen.

<!-- SHOT: server-rules-lock -->
![A setting row with the server lock and its tooltip](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/server-rules-lock.png)
<!-- SHOT: server-rules-compat -->
![The Server rules entry on the Compatibility screen](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/server-rules-compat.png)

## What rules cannot do

- They cannot create an effect: an item with no matching effect stays without one.
- They cannot open what the graph keeps closed: a forced value does not open a closed Gate, connect a Trail that is not wired, or add a post effect chain that does not exist.
- They do not rewrite saved files.

## Testing

1. Put the pack in your own `resourcepacks` folder and enable it.
2. Open the LootBeamsUp menu → **Compatibility** and check the **Server rules** entry.
3. Open **Configuration**, find a restricted setting and hover the lock.
4. Check `logs/latest.log` for `[Server rules]` lines.
