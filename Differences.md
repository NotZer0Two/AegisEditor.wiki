# Differences from Other Editors

If you're coming from MER, a lot will feel familiar: you build in Unity, export, and spawn on your server. The big difference is **who sees what**, and the optimization that come out of it.

## Everything is client-side

With MER, a schematic is a set of real toys on the server, and everyone gets all of them. In Aegis, objects are only sent to the players you choose. You can show a schematic to one player, a team or everyone, and change that mid-round. Updates (movement, color, text) only go to receivers within range and have the best performance both for a client and a server via this concept.

What this means is that the server has no objects really other than the structure and the colliders keeping the TPS stable

Doors, waypoints, item spawners and asset spawners still have to exist on the server, so Aegis hides them from non-receivers instead.

## Bundles instead of JSON

MER schematics are a folder with a `.json` file. Aegis builds a single asset bundle that's smaller and loads faster. Put it in `Bundles` and run `ae loadbundle <name>`.

> [!IMPORTANT]
> When a bundle is built, every component that isn't on the whitelist (Transform, Animator and Aegis components) is stripped. Scripts can't be bundled onto your server, as a safety feature to protect it from malware.

## Spawning and visibility are separate

Spawning a prefab doesn't show it to anyone. You add receivers afterwards, or use `AegisSchematic.Spawn(..., showToAll: true)` to do both at once. With `AutoSpawn` on, players who join later get every spawned schematic automatically.

Objects reach each player through a queue with a time budget (`SpawnBudgetMs`, 2 ms per frame by default). A lot of players joining at once won't freeze the server, but large schematics take a moment to appear.

## Importing MER schematics

Use **GameObject → AegisEditor → Import...** and select the MER schematic folder. A folder counts as MER when it contains a `.json` named after the folder. **Import (Multiple)...** takes a root folder and imports every schematic inside it, each into its own prefab.

> [!TIP]
> If an Aegis prefab is selected when you import, the schematic goes into it. Otherwise a new prefab called `<folder name>Bundle` is created in `Assets/Prefabs`.

### How the import works

1. **Parse.** The JSON is read into a flat list of blocks. Each has an id, a parent id, a name, a transform, a block type and a bag of properties.
2. **Create the bundle.** The target prefab is selected or created, as above.
3. **Rebuild the hierarchy.** Starting from the root id, blocks are created under their parents, so your nesting survives.
4. **Convert each block:**

| MER block | Becomes | What carries over |
|---|---|---|
| Empty | Plain GameObject | Name, transform |
| Primitive | Primitive | Shape, color, collidable and visible flags (default: both on) |
| Light | Light | Color, intensity, range, shadows |
| Pickup | Item | Item type |
| Workstation | Asset | Transform only |

5. **Animators.** If a block names an animator, Aegis looks in the loaded bundles first, then for a file with that name next to the schematic.
6. **Save.** The prefab is applied, and you can build the bundle like any other.

If a single block fails, it's logged with its name and id and the import keeps going.

> [!WARNING]
> Nested schematic blocks are skipped, along with their children. Import those schematics on their own.

## At a glance

| | MER | Aegis |
|---|---|---|
| Visibility | Everyone | Per player |
| File format | Folder with JSON | Asset bundle |
| Updates | Everyone | Receivers within range |
| Migration | n/a | Built-in MER importer |

See also: [importing](https://github.com/NotZer0Two/AegisEditor/wiki/Importing) [custom importers](https://github.com/NotZer0Two/AegisEditor/wiki/Custom-Importers)