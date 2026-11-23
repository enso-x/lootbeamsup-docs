# Effect Debugger

The **Effect Debugger** answers "why does the item I hold look like this?". It
lists every effect that could apply, shows the winner and explains why the
others lost or do not match.

## Opening it

| Way | What it shows |
|---|---|
| Key **Inspect the held item's effects** (unbound by default; set it in *Options → Controls → Key Binds*) | All candidates for the held item |
| Menu → **Effects** → bug icon in the header, right side (**Resolver debugger**) | All candidates for the held item |
| Bug icon (**Inspect in Debug**) on an effect card | Opens straight on that effect |

The debugger looks at the item in your **main hand**, or the **off hand** when
the main hand is empty. It takes a snapshot when it opens; after you change the
item press **Refresh**. With nothing in your hands it says "Hold an item (main
or off hand), then press Refresh."

The debugger never spawns or plays anything.

## The overview

<!-- SHOT: debugger-overview -->
![Debugger overview: candidate effects wired into the held item](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/debugger-overview.png)

The item is the node on the right; each candidate effect is a node wired into
it, under **Candidates by rank**.

| Look | Tag | Meaning |
|---|---|---|
| Bright, thick wire | **Winner** | "Applies to this item". |
| Amber, dashed wire | **In the world** | "May apply in the world": a Target depends on something the snapshot cannot know (lying on the ground, a player, weather, the place). |
| Dimmed | **Lost** | Matches but loses; the reason is shown (see below). |
| – | **Errors** | "Has errors and cannot apply". |

Turn on **Show all effects** to also see effects that do not match or are
disabled. When some effects depend on the world, a line warns: "In the world the
result may differ: some effects depend on the ground, a player, the weather or
the place." A candidate can also show "In the world it may switch to …".

The source of each effect is named as **Global**, **My effects** or
**Resource pack**, together with its order in the list.

### Why an effect lost

| Message | Meaning |
|---|---|
| Matches, but "X" is marked important | The winner is ★ Important and this one is not. |
| Matches, but the winner is more specific (…) | The winner's matched Target ranks higher (exact item > group > attribute > world). |
| Matches, but "X" is higher in the Effects list | Equal rank; the winner is earlier in [Effects](Effects). |
| Matches with equal priority; "X" is chosen by name | Everything equal; the name decides. |
| Does not match this item | No Target matched. |
| Disabled | The effect is switched off. |

To change the result: mark your effect **Important**, make its Target more
specific (e.g. Material instead of Equipment), or drag it above the other effect.

## Looking inside one effect

Click a candidate to open its graph (breadcrumb **Item › Effect**; **Back** or
**Escape** returns).

<!-- SHOT: debugger-why-panel -->
![The debugger graph view with the Why panel](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/debugger-why-panel.png)

The canvas shows the graph with evaluation states. The **Why** panel beside it
explains in plain words:

- **The verdict** (the same message as in the overview).
- **When it applies**: the Target tree with ✔ (TRUE), ✘ (FALSE) or ? (UNKNOWN)
  for every Target, AND/OR/NOT and Condition, written as **Any of:**, **All of:**,
  **Not:**. With no Target: "No Target is connected: the effect never applies."
- **Inside the effect** (winner only):
  - the Output condition: met, not met ("nothing is shown") or "depends on the
    world";
  - each Gate: `Gate "Rarity gate" is open: …`, `… is closed: …`, or
    `… opens in the world if: the item lies on the ground`;
  - **Working now:** the parts that are active.

Click a line (**Show on the graph**) to jump to its node. Click a node for its
state and parameters (Gates show `TRUE · Active`, `FALSE · Condition false`,
`UNKNOWN · Requires context` and so on).

Gates on world facts read like "Applies if the item lies on the ground" or "…
a player holds the item in the off hand", because the snapshot has no item in
the world.

### Buttons

| Button | Action |
|---|---|
| **Open in editor** | Opens your effect or the Global graph in the [Graph Editor](Graph-Editor). On return the debugger refreshes. |
| **Open graph (read-only)** | For pack effects: opens the read-only viewer. Copy the effect in Effects to change it. |
| **Refresh** | Takes a new snapshot of the held item. |
| Fit icon (**Fit the graph to the view**) | Frames the graph. |

Keys in the graph: **Tab** focus controls · **Arrows** previous/next node ·
**Ctrl+Arrows** pan · **+/−** zoom · **Home** fit · **Enter** inspect.

## Example: "my sword effect does not show"

1. Hold the sword, press your **Inspect the held item's effects** key.
2. The winner is **Global**; your effect *Swords* is dimmed with "Matches, but
   "Global" is marked important".
3. Either remove ★ from Global in Effects, or mark *Swords* Important.
4. Press **Refresh**: *Swords* is now the **Winner**.

If your effect is the winner but nothing shows on the dropped item, open it and
check the **Inside the effect** section: a closed Output condition or Gates
explain what is hidden.
