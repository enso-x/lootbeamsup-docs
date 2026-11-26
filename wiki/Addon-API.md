# Addon API

*For mod developers. Requires LootBeamsUp 5.5.0 or newer.*

Your mod can add its own checks to **Targets** and **Conditions**. Each check reads
one value from an item stack (a rarity, a sharpening level, a "signed" flag). The
mod does the rest: editor fields, comparison operators, validation, caching and
the [Effect Debugger](Effect-Debugger).

In the node's **Type** menu, your checks appear under your own category, after
the built-in categories and a dotted rule. Hover the category (or press **→**)
and its checks open in a submenu. Typing in the field searches them too, shown
as `Smithery › Sharpening`.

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

## Register your checks

Call the API from your **client** initialisation. The order of mod loading does
not matter: registrations are kept by the API, and LootBeamsUp recompiles its
effects when new checks arrive.

```java
// In your client init:
if (isModLoaded("lootbeamsup")) SmitheryLootBeams.register();

// A separate class, so the API classes are only touched when LootBeamsUp is present:
final class SmitheryLootBeams {
    static void register() {
        LootBeamsApi.category("smithery", "smithery.lootbeams.category")
            .ordered("rarity", "smithery.lootbeams.rarity",
                List.of("crude", "fine", "masterwork", "legendary"),
                (ItemStack stack) -> SmitheryData.rarity(stack))
            .valueTitles("rarity", value -> "smithery.rarity." + value)
            .number("sharpening", "smithery.lootbeams.sharpening", 0, 15,
                (ItemStack stack) -> SmitheryData.sharpening(stack))
            .flag("signed", "smithery.lootbeams.signed",
                (ItemStack stack) -> SmitheryData.isSigned(stack));
    }
}
```

| Method | Your function returns | The editor offers |
|---|---|---|
| `ordered(id, titleKey, values, fn)` | one of `values` (listed lowest first, 1–256) | equal, not equal, below, at most, above, at least, ordered by `values` |
| `number(id, titleKey, min, max, fn)` | a number | the same six operators; thresholds from `min` to `max` |
| `flag(id, titleKey, fn)` | `true` / `false` | yes / no |
| `valueTitles(id, keyFn)` | translation keys for the values of an `ordered` check | — |

Rules:

- Ids use `a-z 0-9 _ . -` (up to 64 characters). Use your mod id as the
  category id; `minecraft` and `lootbeamsup` are reserved. Registering the same
  check twice throws an exception.
- Titles are translation keys in **your** mod's language files.
- Write the stack type in the lambda: `(ItemStack stack) -> ...`. The API does
  not mention Minecraft classes, so it does not depend on mappings.
- `LootBeamsApi.VERSION` (now `1`) grows when the API gains features.

### What your functions must do

- They run on the client thread, at most once per item per evaluation. Keep
  them cheap.
- Read only the stack (its data components). LootBeamsUp re-checks an item when
  its components change, not when some other state changes.
- If a function throws, returns `null` or a non-finite number, the check is
  **unknown**: it matches neither as itself nor under NOT, and the Effect
  Debugger shows the reason. An `ordered` value that is not in your list
  matches nothing.

## Without a compile dependency (reflection)

A compat layer can register through reflection and never reference the API at
compile time. Look the methods up on the public interface `ConditionCategory`
(not on the returned object's class) and pass `java.util.function` lambdas:

```java
Class<?> api = Class.forName("com.ensox.lootbeamsup.api.LootBeamsApi");
Class<?> categoryType = Class.forName("com.ensox.lootbeamsup.api.ConditionCategory");
Object category = api.getMethod("category", String.class, String.class)
    .invoke(null, "smithery", "smithery.lootbeams.category");
categoryType.getMethod("number", String.class, String.class,
        double.class, double.class, ToDoubleFunction.class)
    .invoke(category, "sharpening", "smithery.lootbeams.sharpening", 0, 15,
        (ToDoubleFunction<Object>) stack -> SmitheryData.sharpening((ItemStack) stack));
```

## How checks are saved

An effect file stores your check as `"<category>:<check>"`:

```json
{ "type": "smithery:sharpening", "operator": "gte", "value": 5 }
```

If a player removes your mod, effects that use your checks still load. The
check becomes unknown (it never matches), and its node says that the mod is not
installed while keeping its settings, so reinstalling the mod restores it.
