# Item Groups

An **item group** is a named, reusable set of items, with an optional label
shown in tooltips. A group does **not** give items a look by itself. To give a
group a look, an effect uses a **Target** of type **Item group** (see below).

A group is:

- items you added by hand, **plus**
- items matched by a **rule** (selectors), **minus**
- rule matches you excluded.

Open it: menu (**Numpad 5**) → **Item Groups**.

<!-- SHOT: item-groups-library -->
![The Item Groups library](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/item-groups-library.png)

## The library

| Control | What it does |
|---|---|
| **Search groups by name** | Filters cards by name. |
| Filter | **All groups**, **Custom**, **Read only**. |
| **Reload groups** | Re-reads group files from disk. |
| **+** (**New group**) | Opens the editor with a new, unsaved group. |
| Card preview | Up to five member items; `…` when there are more; **No items** if empty. |
| **Tooltip label:** toggle | Shows the group name in item tooltips (see below). |
| **Edit** | Opens the group editor. |
| **Copy** | Opens an unsaved copy (named "… copy", with a new ID). |
| Red trash | Deletes your group after confirmation: "Checks that use this group will stop matching." |

Groups from the mod or a resource pack show a lock ("Resource group (read
only). Copy to edit."). They can be copied but not edited or deleted. A group
of yours with the same ID replaces the pack's group.

## Editing a group

<!-- SHOT: item-group-editor -->
![The item group editor with rule, member list and item browser](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/item-group-editor.png)

The rule field runs along the top. Below it, the group's items are on the left
and the item browser (with its own search) is on the right. The middle column
holds the name field, the red trash (remove), the **<<<** button (add the items
selected in the browser), cancel (red **×**) and save (green disk). Hover any
button for its full name.

1. Type a name in **Item group**. The toggle at the right edge of the field is
   **Show group name in tooltips**.
2. Optionally type a rule in **Rule: selectors, comma-separated (hover for
   help)**. The member list updates shortly after you stop typing; items added
   by the rule carry a small list badge. Invalid selectors are highlighted and
   listed in the tooltip ("Invalid, never match: …").
3. Pick items in the browser and press **Add the selected items to the group**.
4. To drop items, select them in the member list and press **Remove selected
   items; rule matches get excluded (no selection: all listed items)**.
   Removing a rule match adds it to the exclusions; adding it again lifts the
   exclusion.
5. Press **Save item group**. A group needs a name and at least one item.
   Cancelling never writes anything.

### Rule syntax

Selectors are separated by commas; an item matching **any** of them joins.
Inside one selector, `+` means "and also" and `~` means "not".

| Selector | Matches | Example |
|---|---|---|
| `id` | an item id (`minecraft:` may be left out) | `diamond_sword` |
| `@mod` | items of a mod (namespace) | `@create` |
| `$tag` | items in an item tag | `$minecraft:swords` |
| `!rarity` | vanilla rarity: common, uncommon, rare, epic | `!epic` |
| `%name` | name text | `%Netherite` |
| `^text` | tooltip text | `^Unbreakable` |
| `&key=value` | NBT / data component value; also `!=`, `>` and `<` for numbers. A key without a namespace also tries `minecraft:` | `&damage>100` |
| `#RRGGBB` | name colour | `#FFAA00` |
| `*` | every item | `*` |

Example: `%Netherite, $minecraft:swords+!epic` – everything named "Netherite",
plus epic swords (`+!epic` adds "and rarity is epic"; "not epic" would be `+~!epic`).

## Tooltip label and shimmer

With **Show group name in tooltips** on, the group's name appears under the item
name in inventory tooltips, world tooltips and nametags, coloured like the item's
beam (it shimmers when the beam colour shimmers). If an item is in several
labelled groups, the one with the highest priority is shown.

The label is text only: it does **not** change the item's rarity and does not
select an effect. Beam colour shimmer is a Beam setting, see
[Visual Settings](Visual-Settings).

## Giving a group a look

1. Make the group (above).
2. Menu → **Effects** → **Copy** a built-in effect, press **Graph** on the copy.
3. Set a **Target**'s **Type** to **Item group** and choose your group; wire
   it to **Targets []** on Effect Output.
4. Save and enable the effect.

An Item group Target beats equipment, rarity, tag and similar Targets, but an
exact item (Material) Target beats a group. The editor preview cycles through
the group's items.

Several groups can share one effect (Targets joined by OR), and one group can be
used by many effects; the best-ranked enabled effect wins per item. Groups no
longer store an effect, an "enabled" state or a binding; that all lives in
effects now.

## Duplicate IDs

Each group file has an `id`. If two of **your** group files have the same `id`
(usually a file copied by hand), only the first is loaded; the other is shown
with: "Not loaded, the group ID is already used by another file: …. Give the
copy a new "id"." **Copy** in the library always gives a new ID.

## Files

| Kind | Location |
|---|---|
| Your groups | `config/lootbeamsup/item_groups/<name>.json` |
| Pack groups | `assets/<namespace>/data/item_groups/<path>.json` (read-only) |

```json
{
  "id": "netherite_gear",
  "name": "Netherite gear",
  "items": [],
  "match": ["%Netherite", "$minecraft:swords+!epic"],
  "exclude": [{"id": "minecraft:netherite_scrap", "count": 1}],
  "showInTooltip": true
}
```

Renaming a group does not break effects: Targets refer to the `id`, not the
name. Deleting a group leaves Targets pointing at a missing group; they stop
matching until you fix them.
