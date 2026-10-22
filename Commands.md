# Commands

All commands go through the Remote Admin command `aegiseditor`.

> [!TIP]
> The aliases for the main command are `ae`, `aegis` and `aeditor`. Subcommand names are not case-sensitive.

| Command | Aliases | Description |
|---|---|---|
| `aegiseditor listbundles` | `listb` | Lists every file in the bundles folder and whether it's loaded |
| `aegiseditor loadbundle <bundle>` | `lb` | Loads a bundle |
| `aegiseditor listprefabs <bundle>` | `lp`, `listp` | Lists the prefabs in a loaded bundle |
| `aegiseditor spawnprefab <bundle> <prefab> [scale]` | `sp` | Spawns a prefab at your position and shows it to everyone |
| `aegiseditor spawnedprefabs <bundle>` | `spawned` | Lists the prefabs currently spawned from a bundle, with their ids |
| `aegiseditor removeprefab <bundle> <id>` | `remove`, `rp` | Removes a spawned prefab by id |
| `aegiseditor removeall` | `ra` | Removes every spawned prefab |

## Examples

```
ae listbundles
ae loadbundle lobby
ae listprefabs lobby
ae spawnprefab lobby Arena 2
ae spawned lobby
ae removeprefab lobby 0
```

## Notes

- `loadbundle` takes the file name without the extension, exactly as `listbundles` shows it.
- `listprefabs`, `spawnedprefabs` and `removeprefab` need the bundle to be loaded first.
- `spawnprefab` can only be run in-game, because it uses your position. It loads the bundle if it isn't loaded yet.
- The optional scale is a single number applied to all three axes.
- `spawnprefab` spawns with no rotation, whatever way you're facing.
- The id printed by `spawnprefab` is the one `removeprefab` expects.

> [!NOTE]
> Prefabs spawned by command are shown to every ready player, and to anyone who joins later if `AutoSpawn` is on.