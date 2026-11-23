# Effects

An **effect** is one complete look for an item: beam, light, sound, particles,
trails, objects, planes, post effects and nametag settings, plus the
**Targets** that say which items it is for. Effects are node graphs, edited in
the [Graph Editor](Graph-Editor).

Open it: menu (**Numpad 5**) → **Effects**.

<!-- SHOT: effects-library -->
![The Effects library with several cards](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/effects-library.png)

## The library screen

| Area | Control | What it does |
|---|---|---|
| Header | **Search effects by name** | Shows cards whose name contains all the typed words. Searches names only. |
| Toolbar | Filter | **All effects**, **Enabled**, **Disabled**, **Important**, **Read only**, **With errors**. |
| Toolbar | Count (`%s / %s effects`) | Shown / total. Its tooltip explains the ranking (see below). |
| Toolbar | **Resolver debugger** | Opens the [Effect Debugger](Effect-Debugger) for the item you hold. |
| Toolbar | **Reload effects** | Re-reads effect files from disk (for example after editing JSON by hand). |
| Footer | **+** (**New effect**) | Creates a new disabled draft from the *Basic* layout. |
| Footer | **×** | Closes the screen. |

The cards sit in a scrolling grid; the number of columns follows the window
width. Arrow keys and Home/End move the selection between cards. Selecting a
card does **not** enable it.

## A card

<!-- SHOT: effect-card -->
![One effect card with its controls labelled](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/effect-card.png)

| Element | What it does |
|---|---|
| Thumbnail (left) | A picture of the effect, taken in the editor when you save. **No preview** if none exists. |
| Number (top row) | The card's position in the full library (tooltip: "Position N in the full library"), even while filtered. |
| ★ (**Important**) | Important effects win over all non-important ones. |
| Bug icon (**Inspect in Debug**) | Opens the [Effect Debugger](Effect-Debugger) focused on this effect. Its tooltip also lists any errors. |
| Pack name | For effects from the mod or a resource pack: the pack that provides it. |
| Lock | Read-only (from the mod or a pack). Tooltip: "Read-only definition · duplicate to edit". |
| Title | Effect name (two lines max; the full name is in the tooltip). |
| **Enabled:** toggle | Turns the effect on or off. Only enabled effects can apply. |
| **Warning** badge | The effect has a problem; hover for details. "Connect a Target to Effect Output." means it has no Target and will never apply. Cards with problems are tinted red. |
| **Load:** meter | Estimated GPU cost (see below). |
| **Graph** | Opens the editor (tooltip **Edit**), or the read-only viewer for pack effects (tooltip **View graph (read only)**). |
| **Copy** | Makes an independent, **disabled** copy you can edit. Tooltip: "Creates a disabled draft. Edit and save it, then enable it in Effects when ready." |
| Red trash (**Delete effect**) | Only on your own effects. Asks for confirmation; cannot be undone. |

### Reordering

Drag a free area of a card (not a button) to move it. An outlined slot shows
where it will land; neighbouring cards slide aside. Release to drop, or press
**Escape** to cancel. Scrolling near the grid edge reveals more positions.
Order only matters when two matching effects are equally important and equally
specific: the card higher in the list wins.

## How one effect is chosen for an item

Every item uses **exactly one** effect. Among the **enabled** effects whose
Targets match the item:

1. **Important** (★) effects beat all others.
2. Then the effect whose **matched Target is most specific** wins:
   exact item (Material / Item ID) > Item group > ordinary attributes
   (equipment, rarity, tag, enchantment, name, data…) > world/entity checks
   (on ground, dimension, biome…). Matching "All items" counts as least specific.
   Several attributes do not add up to beat a group; a group never beats an exact item.
3. Then the effect **higher in the list**.
4. Then the name, alphabetically.

Only the winner runs. If the winner's **Enabled gate** on Effect Output is closed
(for example "only on the ground" and the item is in a hand), the item shows
**nothing** from LootBeamsUp; the next candidate is not used instead.

Example: Global targets *Equipment OR rarity above Common*. Your effect targets
the item group *Spears*. A spear matches both, and your effect wins because a
group is more specific than equipment, even if Global is higher in the list
(as long as neither is Important).

The [Effect Debugger](Effect-Debugger) shows this decision for the item you hold.

## The Global card

**Global** is the effect edited under menu → **Configuration**. It is a normal
candidate: same Enabled/Important/order rules, same Targets. Its **Graph**
opens the global editor. It cannot be deleted or renamed; **Copy** makes an
ordinary disabled effect from it. Out of the box it targets *Equipment OR rarity
above Common*.

## Read-only effects from the mod and packs

Effects that come from LootBeamsUp itself or from a resource pack show a lock.
You cannot change their graph, but you **can** switch them on/off, mark them
Important and reorder them; these choices are stored separately and the pack
stays untouched. To change the look, press **Copy** and edit the copy. Pack
effects cannot be deleted; disable the pack instead.

## Built-in effects

All built-in effects ship **disabled**. Copy one to start your own.

| Effect | Notes |
|---|---|
| **Basic** | The template for new effects and for the Global graph: beam, light, soft bloom, particles and trails, gated by ground and rarity. |
| **Chunky Flames** | A full look (beam, light, particles, trail, bloom) with the same Targets as Basic. |
| **Droplight** | Same structure as Chunky Flames, different look. |
| **Powerful** | Same structure as Chunky Flames, different look. |
| **Vanilla Plus** | Only Base Configuration with Target **All items**: no beam or particles, just LootBeamsUp's item and nametag settings. <!-- VERIFY: what Vanilla Plus visibly does --> |

<!-- VERIFY: one-line description of how Chunky Flames, Droplight and Powerful look -->

## Load meter

The **Load:** meter estimates how heavy an effect is for the GPU. It is computed
from the post effects (number of passes and texture reads) and lights that
actually reach **Effect Output**; disconnected nodes cost nothing.

| Colour | Load | Meaning |
|---|---|---|
| Cyan | below 40 | Light |
| Yellow | 40 to 79 | Medium |
| Red | 80 and more | Heavy |

The full meter is 120. Solid segments are what always runs. **Faded** segments
are parts behind a **Gate** or a **Pick** that may or may not be added; then the
meter shows a range (`Load: 12 – 57`). Hover the meter for a breakdown per part
(for example `Light: 3`; a post effect used several times shows `×N`; gated
parts are marked "(optional)"). A connected Light costs 3.

The rating is an estimate per item. Many items on screen multiply the real cost;
see [Debugging and Performance](Debugging-and-Performance).

<!-- SHOT: load-meter-tooltip -->
![Load meter tooltip with a per-part breakdown](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/load-meter-tooltip.png)

## Thumbnails

- The first thumbnail is taken automatically when you save in the editor.
- In the editor's preview, **Retake preview** replaces the picture right away
  without saving the graph (shown once the effect has a thumbnail).
- Pack effects can ship their own thumbnail; it cannot be retaken.

## Where effects are stored

| Kind | Location |
|---|---|
| Your effects | `config/lootbeamsup/effects/<name>.json` |
| Global | `config/lootbeamsup/global_graph.json` |
| Thumbnails | `config/lootbeamsup/thumbnails/<name>.png` |
| Pack effects | `assets/<namespace>/data/effects/<name>.json` (see [Resource Packs](Resource-Packs)) |

Names are normalised to file names: `Minecraft:Apple` becomes `minecraft_apple`.
Renaming a file by hand also needs the same rename of its thumbnail.
