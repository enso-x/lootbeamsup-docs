# Graph Editor

Every effect is a graph of nodes. The graph editor is where you build it.

Open it:

- menu (**Numpad 5**) → **Effects** → **Graph** on one of your own cards, or
- menu → **Configuration** to edit the **Global** effect, or
- **Open in editor** in the [Effect Debugger](Effect-Debugger).

Effects from the mod or a resource pack open in a **read-only viewer** instead
(see [below](#read-only-viewer)). Copy them to edit.

<!-- SHOT: graph-editor-overview -->
![The effect editor: palette, canvas and live preview](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/graph-editor-overview.png)

## Screen layout

- **Palette** (left, **NODES**): click an entry to add that node near the
  centre of the view. Saved node groups are listed below under **GROUPS**.
- **Status line** (top): the result of your last action (**Connected**,
  **Node removed**, `Invalid: …` and so on).
- **Canvas**: the graph.
- **Preview** (right): a live world preview of the effect on an item. The arrows
  at its bottom (**Previous preview item** / **Next preview item**) cycle through
  the items your connected Targets cover (or a default list of sample items).
  **Retake preview** replaces the card thumbnail right away.
- **Effect name** field and the save button at the bottom. Saving under a new
  name writes a new effect and keeps the old one ("Save As"). Saving over an
  existing name asks **Overwrite effect**. Bundled effect names cannot be used.
  The save button is the green one with a disk; the red **×** closes without saving.

Saving validates the graph, captures a thumbnail and returns to Effects. A new
or copied effect stays **disabled** until you switch it on in [Effects](Effects).

## Moving around

| Action | How |
|---|---|
| Pan | Drag with the right or middle mouse button (**Ctrl+Arrow keys** in the read-only viewer) |
| Zoom | Mouse wheel (zooms at the cursor); **+** / **-** keys in the read-only viewer |
| Frame all nodes | **Ctrl+F** (also **Home** in the viewer), or a short right click on empty canvas → fit icon |
| Zoom to exactly 100% | **Ctrl+0** (keeps the centre) |
| Diagnostic lines under nodes | **Ctrl+D** (on/off; view only, not saved) |

The view is not saved with the effect: every graph opens framed to fit.

## Nodes

Nodes are coloured by kind. A node only has an effect if a path of wires leads
from it to **Effect Output**; disconnected nodes stay in the file (so you can
reconnect them later) but do nothing.

### Selection: which items

| Node | Output | Use |
|---|---|---|
| **Target** | Target | One check that decides whether the effect is a candidate for an item. Wire into **Targets []** on Effect Output, directly or through AND/OR/NOT. |
| **AND** / **OR** / **NOT** | Result | Combine Targets (or Conditions). AND and OR need at least two inputs, NOT exactly one. |

Effect Output combines all its **Targets []** wires with OR. No Target = the
effect never applies.

### Logic: when parts are shown

| Node | Use |
|---|---|
| **Condition** | One check, giving TRUE / FALSE / UNKNOWN. Wire into a Gate, into Effect Output's **Enabled gate**, or into AND/OR/NOT. |
| **AND** / **OR** / **NOT** | Combine Conditions. Targets and Conditions cannot be mixed in one AND/OR/NOT. |
| **Gate** | Passes the effects wired into **Effects []** only while its **Condition** is TRUE. FALSE and UNKNOWN pass nothing. The Gate takes the type of whatever is wired into it (Beam, emitter, post effect…). A Trail cannot pass through a Gate: gate its Particle Emitter instead. |
| **Pick** | Picks one effect from several: **Pick first**, **Pick last** or **Pick index** (field **Index N**, counted from 0 and clamped to the list). Needed before a single-input socket (Beam, Light, Drop sound) when several sources could arrive. An empty list gives nothing. |

All check types are listed in [Conditions](Conditions).

### Visual parts

| Node | Plugs into | Notes |
|---|---|---|
| **Beam** | Effect Output **Beam** | One per effect. Accepts post effects. |
| **Light** | **Light** | One per effect. Lights the blocks around the item. |
| **Drop Sound** | **Drop sound** | One per effect. |
| **Object Effect** | **Object Effects []** | 3D model parts; any number. Accepts post effects. |
| **Plane Effect** | **Plane Effects []** | Flat effects on a horizontal plane; any number. Accepts post effects. |
| **Particle Emitter** | **Particle Emitters []** | Any number. Takes one **Trail** and post effects. |
| **Trail** | an emitter's **Trail** socket | Trails behind that emitter's particles. Accepts post effects. |
| **Post Effect** | any **Post Effects []** socket, **Item Post Effects []** or **Player Post Effects []** | A screen-space effect (bloom, outline…). See [Post Effects](Post-Effects). |

Settings of each part are explained in [Visual Settings](Visual-Settings).

### Fixed nodes

| Node | Notes |
|---|---|
| **Base Configuration** | Item settings and **nametags**. Optional: without the wire into **Base configuration**, defaults are used. Cannot be deleted. |
| **Effect Output** | The root. Inputs: **Targets []**, **Base configuration**, **Beam**, **Light**, **Drop sound**, **Object Effects []**, **Plane Effects []**, **Particle Emitters []**, **Item Post Effects []**, **Player Post Effects []**, **Enabled gate**. Cannot be deleted. |

**Enabled gate**: wire a Condition (or AND/OR/NOT of Conditions) here to switch
the whole effect on and off. Unconnected = always on. FALSE or UNKNOWN hides
everything, including nametag and item settings; it does **not** hand the item
to another effect. Particles already in the air finish their life.

**Item Post Effects []** run on the item itself. **Player Post Effects []** run
on a player; each one needs a Condition that is TRUE for that player, either on
the **Enabled gate** or on a Gate in front of the post effect. A Pick feeding
this socket needs a Gate after it (or on each of its inputs) when there is no
Enabled gate condition; otherwise the graph is rejected.

<!-- SHOT: graph-player-post-effect -->
![A player post effect behind a Gate with an Item in slot condition](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/graph-player-post-effect.png)

## Editing nodes

- **Rename**: click the name field at the top of a node and type. **Enter** or a
  click elsewhere finishes; **Escape** restores the old name. Names must be
  unique and not blank (`none` and `inherit` are reserved).
- **Inline fields**: Target, Condition and Pick edit their **Name**, **Type** and
  parameters right on the node. One check per node.
- **Pencil icon**: opens the full settings of a visual node (Beam, Light,
  emitter…). The node's name is in the field at the bottom; keep your
  changes with the green save button, or discard them with the red **×**, then
  you are back on the graph. Hover a setting's name for its description and id.
- **Delete a node**: select it and press **Delete**, or right click it → red
  trash. Base Configuration and Effect Output cannot be deleted.
- **Select several**: **Shift+click** nodes. **Ctrl+C** / **Ctrl+V** copy and paste
  them (with their wires among each other) inside the same editor.

Invalid field values stay visible in red and block saving until fixed.

## Wires

- Drag from an output socket to an input socket. Sockets only accept matching
  types; the editor tells you in the status line when it refuses, and when a
  **Pick** is needed.
- Single inputs (Beam, Light, Drop sound, Base configuration, Trail, Enabled
  gate, a Gate's Condition, NOT's input) hold one wire; a new wire replaces
  the old one.
- Inputs ending in `[]` take many wires. For post effects the **order of the
  wires is the order the effects run**; with two or more the canvas numbers
  them. A new wire goes last.
- Click a wire to select it, then **Delete** removes it.
- Right click a wire → **Insert Gate** (puts a Gate on the wire, keeping its
  position in the chain; connect a Condition to it) or **Disconnect**.
  **Ctrl+G** inserts a Gate on the selected wire.
- Right click an input socket to remove all its wires.
- **Escape** cancels a wire you are dragging.

## Saved selectors

A Target or Condition of type **Saved selector** refers to a named rule stored
in the effect file (`selectors`). Choose it in the **Selector** dropdown
("Select a saved selector"). Saved selectors come from imported or older files
and node-group templates; new rules are normally built with Target nodes and
AND/OR/NOT. A file can hold up to 128 saved selectors.


## Node groups

Frames that keep related nodes together.

1. Hold **Ctrl** and drag with the left mouse button over empty canvas. Every
   node the rectangle touches joins the new frame (a node belongs to one frame
   at most).
2. Drag the frame's name or empty area to move it with its nodes. Drag an
   edge or corner to resize it (nodes stay put; membership is recalculated).
3. Click the small colour square in the bottom left corner to change its
   **Group color**.
4. Right click the frame: a radial menu opens with a pencil (**Rename group**),
   a floppy disk (**Save group to palette**) and a red trash can (**Delete group
   and its nodes**). Hover an icon to see its name.
5. Select the frame and press **Delete** to remove the frame **and its nodes**.

Moving a node out of a frame releases it; dropping it on another frame moves
it there. A frame that contains Base Configuration or Effect Output cannot be
deleted or saved to the palette.

<!-- SHOT: graph-node-group -->
![A named node group with its colour swatch and right-click menu](https://raw.githubusercontent.com/enso-x/lootbeamsup-docs/main/images/graph-node-group.png)

### Saved groups in the palette

**Save group to palette** stores the frame with its nodes and inner wires under
**GROUPS** in the palette (file `config/lootbeamsup/node_groups/<name>.json`).
Click a saved group to insert a fresh copy near the centre of the view. Wires to
nodes outside the frame are not saved.

- Saving with the same name updates that saved group.
- Right click a saved group in the palette → red trash → confirm to delete it.
  Copies already in your graphs are not affected.
- Groups from resource packs are marked "Resource: … (read-only)" and cannot be
  deleted. The mod ships two: **Default particles** and **Default targets**.
  See [Resource Packs](Resource-Packs) to ship your own.

## Read-only viewer

Pack effects, and **Open graph (read-only)** in the debugger, show the graph
without editing. The header has **Find a node by name or ID**. The toolbar has
**Previous node** / **Next node**, the fit icon and **Node details**; click a
node to see its parameters.

Keys: **Tab** focuses controls, **Arrows** go to the previous/next node,
**Ctrl+Arrows** pan, **+/−** zoom, **Home** fits, **Enter** inspects.

## All shortcuts

| Key | Where | Action |
|---|---|---|
| **Ctrl+F** | editor, viewer | Frame all nodes |
| **Home** | viewer | Frame all nodes |
| **Ctrl+0** | editor, viewer | Zoom 100% |
| **+** / **-** | viewer | Zoom |
| **Ctrl+Arrows** | viewer | Pan |
| **Arrows** / **Enter** | viewer | Previous/next node, inspect |
| **Ctrl+D** | editor, viewer | Diagnostic lines under nodes |
| **Ctrl+C** / **Ctrl+V** | editor | Copy / paste selected nodes |
| **Ctrl+G** | editor | Insert Gate on the selected wire |
| **Delete** | editor | Delete selected node, wire or frame |
| **Shift+click** | editor | Add/remove a node from the selection |
| **Ctrl+drag** | editor | Draw a node group frame |
| **Escape** | editor | Cancel a wire, frame gesture, rename or menu |

