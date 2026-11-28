# Addon API

*For mod developers. Requires LootBeamsUp 5.5.0 or newer.*

Your mod can integrate with LootBeamsUp in three ways:

- **Effect conditions**: add your own checks to **Targets** and **Conditions**,
  in your own groups and subgroups of the Type menu.
- **Item colors**: give your items their beam color.
- **Rarities**: your own rarities, with a name and a color, shown on
  nametags and tooltips and used for the beam color.

Each check reads one value from an item stack (a rarity, a sharpening level, a
"signed" flag). LootBeamsUp does the rest: editor fields, comparison operators,
validation, caching and the [Effect Debugger](Effect-Debugger).

In the node's **Type** menu your top-level group appears after the built-in
categories and a dotted rule. Hover it (or press **→**) and it opens as a
submenu; subgroups open further submenus. Typing in the field searches
everything, with results such as `Modifiers › Sharpness`.

## Add the dependency

The API is the package `com.ensox.lootbeamsup.api`. It uses only JDK types, so
the same artifact works on Fabric, Quilt, Forge and NeoForge and on every
Minecraft version LootBeamsUp supports (it is built for Java 21).

```groovy
repositories {
    maven { url 'https://enso-x.github.io/maven/' }
}
dependencies {
    compileOnly 'com.ensox:lootbeamsup-api:1.0.0'
}
```

- Use `compileOnly` and **do not bundle** the API: LootBeamsUp ships the classes.
- Make LootBeamsUp an optional dependency of your mod, and call the API only
  when LootBeamsUp is loaded.
- Register from your **client** initialisation. The order of mod loading does
  not matter: registrations are kept by the API, and LootBeamsUp recompiles its
  effects when new checks arrive.

## Effect conditions

```java
// In your client init:
if (isModLoaded("lootbeamsup")) SmitheryLootBeams.register();

// A separate class, so the API classes are only touched when LootBeamsUp is present:
final class SmitheryLootBeams {
    static void register() {
        var smithery = LootBeamsApi.effectConditions().group("smithery", "smithery.lootbeams.category");
        smithery.ordered("rarity", "smithery.lootbeams.rarity",
                List.of("crude", "fine", "masterwork", "legendary"),
                (ItemStack stack) -> SmitheryData.rarity(stack))
            .valueTitles("rarity", value -> "smithery.rarity." + value)
            .flag("signed", "smithery.lootbeams.signed", (ItemStack stack) -> SmitheryData.isSigned(stack));

        var modifiers = smithery.group("modifiers", "smithery.lootbeams.modifiers");
        modifiers.number("sharpness", "smithery.modifier.sharpness", 0, 5,
            (ItemStack stack) -> SmitheryData.level(stack, "sharpness"));
        modifiers.number("haste", "smithery.modifier.haste", 0, 3,
            (ItemStack stack) -> SmitheryData.level(stack, "haste"));
    }
}
```

- `effectConditions().group(id, titleKey)` creates your top-level group (use
  your mod id). `group.group(id, titleKey)` creates a subgroup. Calling either
  again with the same id returns the same group.
- In a submenu, subgroups come first, then a dotted rule, then the group's own
  checks.

| Method | Your function returns | The editor offers |
|---|---|---|
| `ordered(id, titleKey, values, fn)` | one of `values` (listed lowest first, 1–256) | equal, not equal, below, at most, above, at least, ordered by `values` |
| `number(id, titleKey, min, max, fn)` | a number | the same six operators; thresholds from `min` to `max` |
| `flag(id, titleKey, fn)` | `true` / `false` | yes / no |
| `valueTitles(id, keyFn)` | translation keys for the values of an `ordered` check in this group | — |

Rules:

- Ids use `a-z 0-9 _ . -` (up to 64 characters); top-level ids `minecraft` and
  `lootbeamsup` are reserved. A check id must be unique within your top-level
  group, across all its subgroups; registering it twice throws an exception.
- Titles are translation keys in **your** mod's language files.
- Write the stack type in the lambda: `(ItemStack stack) -> ...`. The API does
  not mention Minecraft classes, so it does not depend on mappings.
- `LootBeamsApi.VERSION` (now `1`) grows when the API gains features; check
  it before calling methods newer than the version you need.

### What your functions must do

- They run on the client thread, at most once per item per evaluation. Keep
  them cheap.
- Read only the stack (its data components). LootBeamsUp re-checks an item when
  its components change, not when some other state changes.
- If a function throws, returns `null` or a non-finite number, the check is
  **unknown**: it matches neither as itself nor under NOT, and the Effect
  Debugger shows the reason. An `ordered` value that is not in your list
  matches nothing.

## Item colors

```java
LootBeamsApi.itemColors().register("smithery",
    (ItemStack stack) -> SmitheryData.metalColor(stack));   // 0xRRGGBB, or null for "no opinion"
```

- Your color is used after what the player set explicitly (a fixed beam color,
  color overrides, a color stored on the item) and before the item's name and
  rarity colors.
- If several mods give a color, the first registered one that returns a color
  wins. A provider that throws counts as "no color".
- Players can turn mod colors off with **Use Mod Color** in the beam settings.
- The provider may run every frame: keep it cheap.
- If your items' color *is* their rarity, give it through **Rarities** instead:
  item colors win over a name the player colored, rarity colors do not.

## Rarities

```java
LootBeamsApi.rarities().register("smithery",
    (ItemStack stack) -> SmitheryData.rarityKey(stack),     // a translation key or text; null: none of yours
    (ItemStack stack) -> SmitheryData.rarityColor(stack));  // 0xRRGGBB; null: the beam color
```

Vanilla has four rarities and tops out at Epic, so without this a Legendary
item of your mod reads "Epic". A rarity you register is treated as the item's
rarity:

- **Name.** It replaces the vanilla rarity on the rarity line of nametags and
  tooltips (an item group label the player made still comes first). It is
  translated when the player's language has the key and shown as text
  otherwise.
- **Color.** The rarity line is drawn in it (white when the player chose white
  rarities). The beam uses it where it would use the vanilla rarity color:
  after the player's color settings, mod item colors and the item's name
  color. So an item renamed with a colored name gets a beam in that color,
  while its rarity line keeps the rarity's color.

Rules:

- If several mods give a rarity, the first registered one that returns a name
  decides both the name and the color. The color function is asked only when
  the name function returned a name.
- A function that throws counts as `null`.
- Both may run every frame: keep them cheap.

## Without a compile dependency (reflection)

A compat layer can register through reflection and never reference the API at
compile time. Look the methods up on the public interfaces (`EffectConditions`,
`ConditionGroup`, `ItemColors`, `Rarities`), not on the returned objects' classes, and pass
`java.util.function` lambdas:

```java
Class<?> api = Class.forName("com.ensox.lootbeamsup.api.LootBeamsApi");
Class<?> conditions = Class.forName("com.ensox.lootbeamsup.api.EffectConditions");
Class<?> group = Class.forName("com.ensox.lootbeamsup.api.ConditionGroup");

Object smithery = conditions.getMethod("group", String.class, String.class)
    .invoke(api.getMethod("effectConditions").invoke(null), "smithery", "smithery.lootbeams.category");
Object modifiers = group.getMethod("group", String.class, String.class)
    .invoke(smithery, "modifiers", "smithery.lootbeams.modifiers");
group.getMethod("number", String.class, String.class, double.class, double.class, ToDoubleFunction.class)
    .invoke(modifiers, "sharpness", "smithery.modifier.sharpness", 0, 5,
        (ToDoubleFunction<Object>) stack -> SmitheryData.level((ItemStack) stack, "sharpness"));

Class.forName("com.ensox.lootbeamsup.api.ItemColors").getMethod("register", String.class, Function.class)
    .invoke(api.getMethod("itemColors").invoke(null), "smithery",
        (Function<Object, Integer>) stack -> SmitheryData.metalColor((ItemStack) stack));

Class.forName("com.ensox.lootbeamsup.api.Rarities")
    .getMethod("register", String.class, Function.class, Function.class)
    .invoke(api.getMethod("rarities").invoke(null), "smithery",
        (Function<Object, String>) stack -> SmitheryData.rarityKey((ItemStack) stack),
        (Function<Object, Integer>) stack -> SmitheryData.rarityColor((ItemStack) stack));
```

## How checks are saved

An effect file stores your check as `"<top-level group>:<check>"`, without its
subgroups, so you can move checks between subgroups without breaking saved
effects:

```json
{ "type": "smithery:sharpness", "operator": "gte", "value": 3 }
```

If a player removes your mod, effects that use your checks still load. The
check becomes unknown (it never matches), and its node says that the mod is not
installed while keeping its settings, so reinstalling the mod restores it.
