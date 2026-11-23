# Getting Started

## Opening the menu

Press **Numpad 5** (key binding **Open Loot Beams Up Menu**). You can change it
in *Options → Controls → Key Binds*, in the **Loot Beams Up** category.

Two more key bindings exist and are **unbound** by default:

| Key binding | What it does |
|---|---|
| **Inspect the held item's effects** | Opens the [Effect Debugger](Effect-Debugger) for the item in your main hand (or off hand if the main hand is empty). |
| **Debug: drop the held stack on a grid** | Drops the held stack as a grid of single items, to test many items at once. Works only in a singleplayer world. |

## The main menu

The menu shows a beacon with the icon of the entry under the mouse, and one row
per entry with a short hint.

<!-- SHOT: main-menu -->
![The Loot Beams Up main menu](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/main-menu.png)

| Entry | Hint | What it opens |
|---|---|---|
| **Configuration** | Global look, debug | The editor of the **Global** effect graph (the look most items get out of the box) and the session debug toggles. See [Graph Editor](Graph-Editor) and [Visual Settings](Visual-Settings). |
| **Item Groups** | Which items belong | The item group library. See [Item Groups](Item-Groups). |
| **Effects** | Library, order, debugger | The effect library: every effect as a card. See [Effects](Effects). |
| **Effect Graph** | Animated materials | The VFX graph editor for animated materials. See [VFX Graph and Particle Scripts](VFX-Graph-and-Particle-Scripts). |
| **Compatibility** | Sodium, Iris, packs | Status of Sodium, Iris, the renderer and resource/server packs. See [Compatibility](Compatibility). |

## What you see out of the box

The **Global** effect is enabled. It applies to equipment and to items whose
rarity is above Common, and shows a beam, light and particles while the item
lies on the ground (Uncommon and higher also get ambient particles, Rare and
higher also get trails). The five built-in effects (**Basic**, **Chunky Flames**,
**Droplight**, **Powerful**, **Vanilla Plus**) ship **disabled**: they are
read-only examples to copy from.

## Your first custom effect

Goal: diamonds get the *Droplight* look; everything else keeps the Global look.

1. Open the menu (**Numpad 5**) → **Effects**.
2. Find the **Droplight** card and press **Copy**. A new card (for example
   `droplight_copy`) appears. Copies always start **disabled**.
3. On the new card press **Graph**. The effect editor opens with the graph.
4. Change the Target. The copy targets *Equipment OR rarity above Common*: two
   orange **Target** nodes joined by an **OR** node, wired into **Targets []**
   on **Effect Output**.
   - Right click the **OR** node and press the red trash icon; do the same for
     **Target 2** (Equipment).
   - On **Target 1** set **Type** to **Material** and choose *Diamond*.
   - Drag from Target 1's output socket to **Targets []** on Effect Output.
5. Optional: in the built-in effects the particles sit behind two Gates named
   **Rarity gate** (Uncommon and higher, Rare and higher). A diamond is Common,
   so it shows the beam and light only. To give it particles too, delete those
   Gates and wire the emitters straight into **Particle Emitters []**.
   <!-- VERIFY: Droplight's Rarity gates sit between the emitters and Effect Output -->
6. Optional: rename the effect in the **Effect name** field. Then save. The
   editor captures a thumbnail for the card and returns to Effects.
7. Switch **Enabled:** on for your card.

Drop a diamond: it now uses your effect. An exact item (Material) is more
specific than the Global effect's equipment/rarity Target, so your effect wins
without needing **Important**. If it does not, hold the diamond and use the
[Effect Debugger](Effect-Debugger).

<!-- SHOT: first-effect-target -->
![A Target set to Material: Diamond, wired into Effect Output](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/first-effect-target.png)

Tips:

- **New effect** (the **+** button at the bottom right of Effects) also creates a
  disabled draft, based on the *Basic* layout.
- An effect without a Target connected to **Effect Output** never applies. Its
  card shows a **Warning** badge: "Connect a Target to Effect Output."
- To target a whole set of items, make an [Item Group](Item-Groups) and use
  a Target of type **Item group**.

## Coming from presets (5.2 and older)

Presets were **removed in 5.5.0** and are **not migrated**. Old files in the
`presets` folders are neither loaded nor converted. Rebuild each preset you
want as an effect:

1. Pick the built-in effect that looks closest and press **Copy**.
2. Open **Graph**, adjust Beam, Light, particles and post effects (each node's
   pencil icon opens its settings).
3. Set the Target to the items the preset used to cover (a Material, an Item
   tag, an Item group, a rarity…).
4. Save and enable the copy.

Group bindings (an item group "using" a preset) are gone too: an effect now
chooses its items only through its own Targets. See
[FAQ and Limits](FAQ-and-Limits#upgrading-from-52) for the full list of changes.
