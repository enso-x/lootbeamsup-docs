# Conditions

**Target** and **Condition** nodes each hold one check. They use the same list
of check types:

- A **Target** decides whether an effect is a candidate for an item at all
  (wired into **Targets []** on Effect Output).
- A **Condition** decides whether part of an effect is shown right now (wired
  into a **Gate**, or into Effect Output's **Enabled gate**).

Choose the check in the node's **Type** dropdown; its fields appear below.
The checks are grouped into **Item**, **Data**, **World** and **Block**: hover a
category (or press **→**) and its checks open in a submenu next to the list;
**←** or **Esc** goes back. **Saved selector** sits on its own at the top level.
Mods that use the [Addon API](Addon-API) add their own categories below a
dotted rule.
Combine checks with separate **AND**, **OR** and **NOT** nodes
("One check per node. Connect separate AND, OR or NOT nodes to combine checks.").
Long dropdowns become a search field when you type. In the Type menu the
search covers every category, and results show their path, for example
`Item › Rarity`.

<!-- SHOT: condition-node-fields -->
![A Condition node set to Block at position with its fields](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/condition-node-fields.png)

## TRUE, FALSE and UNKNOWN

Each check answers one of three ways:

| Result | Meaning | Effect |
|---|---|---|
| **TRUE** | The check holds. | Target matches / Gate opens. |
| **FALSE** | The check does not hold. Missing *item* data (e.g. a custom-data key that is not there) is FALSE. | Target does not match / Gate stays closed. |
| **UNKNOWN** | The answer needs information that is not available: no item entity (item in a hand or inventory), no player, an unloaded chunk, another player's private inventory. | Treated like FALSE: only TRUE opens anything. |

How the logic nodes treat them:

| Node | Result |
|---|---|
| **AND** | TRUE when every input is TRUE. FALSE if any input is FALSE; otherwise UNKNOWN. |
| **OR** | TRUE if any input is TRUE. FALSE if every input is FALSE; otherwise UNKNOWN. |
| **NOT** | Swaps TRUE and FALSE. UNKNOWN stays UNKNOWN. |

So *NOT "custom data key exists"* matches items without the key, but
*NOT "on ground"* does **not** match an item in a hand, because there "on ground"
is UNKNOWN. An empty slot never matches any Target, even through NOT.

## Comparisons

Numeric fields use **Comparison**: **== (Equals)**, **!= (Does not equal)**,
**< (Less than)**, **<= (At most)**, **> (Greater than)**, **>= (At least)**.
Data checks add **Exists**. Text checks use **== (Equals)**, **Contains**,
**Starts with**, **Ends with** (no regular expressions).

## Item checks

| Type | Fields | Checks | Example |
|---|---|---|---|
| **All items** | – | Any item. Least specific Target. | Fallback look for everything. |
| **Material** | **Value** (item, chosen by name) | The exact item. Most specific Target. | Material = Diamond |
| **Item tag** | **Value** (tag) | Item is in the tag. | `minecraft:swords` |
| **Item group** | **Value** (group) | Item belongs to an [Item Group](Item-Groups). More specific than any attribute check. | Group "Spears" |
| **Equipment** | **Value** (on/off) | Item is equipment (armour, tools, weapons…). | Value on |
| **Rarity** | **Comparison**, **Value**: Common < Uncommon < Rare < Epic | The item's vanilla rarity. Group tooltip labels do not change it. | >= Rare |
| **Enchantment** | **ID**, **Comparison**, **Value** (level) | Enchantment level; missing = 0. Also reads enchanted books. | Mending >= 1 |
| **Item name** | **Source** (**Display name** / **Custom name**), **Comparison**, **Value**, **Case sensitive** | The visible name. | Custom name Contains "Legend" |
| **Lore** | **Mode** (**Any line** / **Entire text**), **Comparison**, **Value**, **Case sensitive** | The item's lore lines. | Any line Starts with "Cursed" |
| **Custom data** | **Data path**, **Comparison**, **Value** | A value in the item's custom data. | `quality` >= 3 |
| **NBT data** | same as Custom data | Same as Custom data (old name). | `lootbeamsup_config` Exists |
| **Data components** | **Data path**, **Comparison**, **Value** | Any data component of the item. | `minecraft:damage` > 100 (a dotted path goes into nested data: `minecraft:custom_data.Glitch`; start with `/` for a JSON pointer when a key itself contains a dot) |
| **Custom model data** | **Value kind** (**Numbers**, **Flags**, **Strings**, **Colors**), **Index (from 0)**, **Comparison**, **Value** | One entry of the custom model data component. | Strings, index 0, == "ruby" |
| **Legacy selector** | **Value** (selector text) | One selector in the old item-group syntax (`@mod`, `$tag`, `!rarity`, `%name`, `+`, `~`…). | `@mekanism+!rare` |
| **Saved selector** | **Selector** | A named rule stored in the effect file. See [Graph Editor](Graph-Editor#saved-selectors). | – |

Data paths use dots (`display.color`) or a JSON pointer (`/a.b/x~1y`). Values
are compared by type: the text `"3"` is not the number `3`.

## Item state and position

| Type | Fields | Checks | Example |
|---|---|---|---|
| **On ground** | **Value** (on/off) | The dropped item lies on the ground. UNKNOWN for items not in the world. | Beam only while on the ground |
| **Item age (ticks)** | **Comparison**, **Value** | How long the item has existed (20 ticks = 1 s). | >= 1200: after a minute |
| **Speed** | **Comparison**, **Value** (blocks per tick) | How fast the item moves. | > 0.1: while flying |
| **Item position** | **Minimum [x, y, z]**, **Maximum [x, y, z]** | Item is inside the box (inclusive). | Spawn area only |
| **Player position** | same | The player is inside the box. | – |
| **Distance** | **From**, **To** (**Item** / **Player** / **Point**), **Point [x, y, z]**, **Horizontal distance only**, **Comparison**, **Value** | Distance between two points. | Item to Player < 8 |

## World

| Type | Fields | Checks | Example |
|---|---|---|---|
| **Dimension** | **Value** | **Overworld**, **The Nether**, **The End** or a modded dimension. | The Nether |
| **Weather** | **Value**: **Clear**, **Rain**, **Thunder** | Current weather. | Thunder |
| **Time of day (ticks)** | **Comparison**, **Value** | Day time, 0–23999 (13000 ≈ night). | >= 13000 |
| **Biome** | **Source** (**Item** / **Player**), **Value**, **Match a tag** | Biome (or biome tag) at the item or player. | Item in `minecraft:is_ocean` (tag) |
| **Block at position** | **Source**, **Value** (blocks) or a tag with **Match a tag**, **Offset [x, y, z]**, **Block properties** | The block at the item/player position plus offset. | Moss carpet under the item |

Coordinates are not tied to a dimension: add a **Dimension** check if needed.

### Block at position

The check reads **one block** at *feet position + Offset*. Offsets may be
fractions within ±16. `[0, -0.01, 0]` reads the block just below the feet
(including a slab's lower half); `[0, -1, 0]` reads a whole block lower.
**Block properties** must all match (e.g. `waterlogged = true`). With several
blocks chosen, any of them matches. Unloaded chunks are UNKNOWN.

**Choosing blocks**: click the **Value** field ("Selected blocks: N") of a
Block at position condition. A picker opens:

1. Type in the search field to filter; the number on the right counts the
   matches. Switch pages with the arrows at the bottom.
2. Click blocks to add them; they appear under **Chosen** (click one there to
   remove it). Selection is kept across searches and pages.
3. Blocks that have no item (like fire or portal blocks) follow the others
   under a **Without item** heading in the same grid; they are drawn flat.
4. The red trash button next to **Done** empties the selection.
5. Press **Done** to apply (an empty selection is allowed and matches nothing).

With **Match a tag** on, a single tag dropdown replaces the picker.

<!-- SHOT: block-picker -->
![The block picker with a search and several chosen blocks](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/block-picker.png)

## Player inventory

| Type | Fields | Checks | Example |
|---|---|---|---|
| **Item in slot** | **Slot** (**Main hand**, **Off hand**, **Slot number**), **Slot number (0–42)**, **Value** | A player holds this item (same type and components) in that slot. | Off hand |
| **Item in inventory** | **Value** | A player has this item anywhere (hands, inventory, armour). Count is ignored. | – |

Slot numbers (vanilla inventory index): 0–8 hotbar, 9–35 storage, 36–39 boots to
helmet, 40 off hand, 41 body, 42 saddle. For **other** players only their hands and
worn equipment are known; everything else is UNKNOWN.

These checks are useful for **Player Post Effects**: e.g. an outline on the player
while they hold the item in the off hand.

## Checks from other mods

Mods can add checks through the [Addon API](Addon-API); they appear under the
mod's own category in the Type menu and work like built-in checks. If that mod
is removed later, the effect still loads: the check is UNKNOWN (it never
matches, also not under NOT) and the node says the mod is not installed. Its
settings are kept, so reinstalling the mod brings the check back.

## Hidden types

**Item ID** and **Block pattern** are not offered in the Type list any more
(use **Material** instead of Item ID). Old files that use them keep working.

## Specificity (for Targets)

When several effects match an item, the most specific **matched** Target wins
(after Important). From strongest to weakest:

1. exact item (**Material**, **Item ID**)
2. **Item group**
3. item attributes (equipment, rarity, tag, enchantment, name, lore, data…)
4. world and entity checks (on ground, dimension, biome, block, position…)

**All items** and anything under NOT add nothing. Repeating the same check does
not raise the rank. For an OR, only the branch that actually matched counts.
See [Effects](Effects#how-one-effect-is-chosen-for-an-item).

## Limits

- Up to 512 expanded checks and nesting depth 32 per rule.
- Text fields up to 4096 characters; data paths up to 32 parts.
- Custom model data index 0–4095. Block offsets within ±16.
