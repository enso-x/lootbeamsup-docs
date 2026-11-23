# FAQ and Limits

## FAQ

**My new effect does nothing.**
New and copied effects start **disabled**: switch **Enabled:** on in
[Effects](Effects). Then check the card for a **Warning** badge; "Connect a
Target to Effect Output." means it has no Target and never applies. If it is
enabled and has a Target, hold the item and open the
[Effect Debugger](Effect-Debugger): another effect probably wins.

**Can an item use two effects at once?**
No. Each item uses exactly one effect, the best-ranked enabled match
(Important → most specific Target → list order → name). Put everything the
item should show into one effect. Gates and Picks inside it can switch parts on
and off.

**How do I make my effect win over Global?**
Use a more specific Target (an exact item beats an item group, a group beats
equipment/rarity/tags), mark it ★ **Important**, or drag it above Global when
their rank is equal.

**The beam disappears when I pick the item up / hold it.**
That is usually an **On ground** Condition on a Gate or on the Output's
**Enabled gate**. For an item that is not lying in the world, "on ground" is
UNKNOWN, and UNKNOWN never opens a Gate.

**When the winning effect's Enabled gate is closed, why does the item show nothing instead of the next effect?**
By design: the winner stays the winner. Its Enabled gate only switches it
on/off. Move the condition into Gates on individual parts if you want something
to remain visible.

**Can I edit a built-in or resource-pack effect?**
Not its graph. Press **Copy** and edit the copy. You can still enable, disable,
star and reorder the original.

**Can a server force a look on players?**
A server can limit and adjust what clients show through a server resource pack;
see [Server Rules](Server-Rules). Effects and groups can also be shipped in a
pack; see [Resource Packs](Resource-Packs).

**Does the item's `lootbeamsup_config` NBT still change its look?**
No. Since 5.5.0 that data is not applied as settings. It is still readable as an
ordinary value in **Custom data** / **NBT data** checks, so you can use it in a
Target or Condition.

**Where are my files?**
`config/lootbeamsup/`: `effects/`, `global_graph.json`, `item_groups/`,
`node_groups/`, `thumbnails/`.

## Limits

| Limit | Details |
|---|---|
| One effect per item | Only the winning effect runs; nothing is layered from other effects. |
| No Target = never applies | Loading or saving never adds a Target for you. |
| Single parts | One **Beam**, one **Light**, one **Drop Sound** and one **Base Configuration** per effect. Use **Pick** to choose among several. |
| Trails | One Trail per Particle Emitter; a Trail cannot go through a Gate (gate its emitter). |
| Player post effects | Each needs a TRUE Condition for the player (Enabled gate or a Gate on its wire). |
| Rules | Up to 512 expanded checks and depth 32 per rule; 128 saved selectors per effect. |
| Block checks | One block per check; offsets within ±16; no raycast, no area scan; unloaded chunks are UNKNOWN. |
| Other players | Only their hands and worn equipment are known to your client; other slots are UNKNOWN. |
| Post-effect trails of generations (ghost copies) | At most 48 generations are drawn per frame across all items and players; the oldest are skipped beyond that. |
| Node-group libraries | Up to 2 MiB per file and 4096 entries. |

More post-effect limits (levels, loops, formats) are on [Post Effects](Post-Effects).

### Performance

Every visible item runs its own effect. Post effects cost the most: their cost
grows with each item on screen. The **Load:** meter on each card is a per-item
estimate. With many dropped items:

- prefer effects with a cyan load meter for common items;
- put heavy post effects behind a Gate (for example only for Rare and higher);
- use **Debug → Log Render Timings** to measure (see
  [Debugging and Performance](Debugging-and-Performance)).

## What is not possible

- Combining two effects on one item, or inheriting settings from another effect.
- Choosing an effect by file name or by the item you hold in the off hand.
- Editing a pack's effect or group in place (copy it instead).
- Creating new **Block pattern** checks (old ones still work) or new saved
  selectors from the editor. <!-- VERIFY: no in-game way to author saved selectors -->

## Upgrading from 5.2

| Change | What to do |
|---|---|
| **Presets removed** and **not migrated**. Files in old `presets` folders are not loaded. | Rebuild them as effects; easiest is **Copy** on a built-in effect, then edit. See [Getting Started](Getting-Started#coming-from-presets-52-and-older). |
| The **Legendary Tooltips** preset is removed. | Build an effect for those items if you want the look back. |
| **Quick off-hand editing** is removed. | Hold the item and use the [Effect Debugger](Effect-Debugger) → **Open in editor**. |
| **Group bindings** are removed: a group no longer chooses an effect, and has no enabled state. | Add an **Item group** Target to the effect. |
| Old **flat configuration** effects are converted to graphs when loaded. | They have **no Target** after conversion: open each, add a Target, save. |
| Item NBT `lootbeamsup_config` no longer changes the look. | Use it in a Condition/Target if needed. |
| The camera position is no longer saved in graph files. | Nothing; graphs always open framed to fit. |
| Custom rarities (older change) are gone. | Use item groups with a tooltip label plus an effect. |

## Known issues

- **Shader packs + item post effects**: with an Iris shader pack, item post
  effects such as Outline can flicker (the pack's temporal anti-aliasing
  jitters the image, the item copy does not). See [Compatibility](Compatibility).
