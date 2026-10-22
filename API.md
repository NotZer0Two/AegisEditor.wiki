# Developer API

Everything below lives in `AegisEditor.API.dll` (and the plugin for the player-facing helpers). Add a reference to both in your plugin.

> [!TIP]
> Just want to spawn something and show it to everyone? Jump to [AegisSchematic](#aegisschematic).

## Core Concepts

A **bundle** (`BundleInfo`) is a loaded asset bundle. A **prefab** (`PrefabInfo`) is one instance you create from it. A spawned prefab is invisible until you make players its **receivers**.

## AegisSchematic

The shortest path. It loads the bundle if needed, spawns the prefab and optionally shows it to every ready player.

```csharp
PrefabInfo? prefab = AegisSchematic.Spawn(
    "mybundle", "MyPrefab", position, rotation, scale: Vector3.one * 2, showToAll: true);
```

Returns `null` if anything fails. `AegisSchematic.DespawnAll()` unloads every prefab of every loaded bundle.

## Bundles

`AegisAPI` manages the bundles directory (`Plugins/AegisEditor/Bundles`).

```csharp
string[] names = AegisAPI.GetAvailableBundles();

if (AegisAPI.TryLoadBundle("mybundle", out BundleInfo bundle))
{
    string[] prefabs = bundle.Prefabs;
    bundle.Reload();
    bundle.Unload();
}
```

| Member | Description |
|---|---|
| `LoadedBundles` | Loaded bundles by name |
| `BundleExists(name)` / `IsBundleLoaded(name)` | Checks the folder / the loaded list |
| `TryGetBundle(name, out info)` | Gets a bundle only if it's already loaded |
| `BundleLoaded` | Invoked when a bundle is loaded |

> [!NOTE]
> `Reload()` despawns every prefab, reloads the file from disk and respawns them at the same place. Receivers are cleared on despawn, so call `Show` again afterwards.

## Prefabs

```csharp
PrefabInfo? prefab = bundle.CreatePrefab("MyPrefab");

if (prefab == null || !prefab.Spawn(position, rotation, Vector3.one))
    return;

prefab.ShowAll();
prefab.DespawnAfter(30f);
```

| Member | Description |
|---|---|
| `Id` | Unique id inside the bundle |
| `IsSpawned` | Whether the prefab is currently spawned |
| `Position`, `Rotation`, `Scale` | The values it was spawned with |
| `Object` | The instantiated GameObject |
| `Spawnables` | Every `AegisSpawnable` inside the prefab |
| `Spawn(position, rotation, scale)` | Spawns it. If it's already spawned, it despawns first |
| `Spawn()` | Respawns at the last position |
| `Despawn()` | Destroys it for everyone and keeps the instance |
| `Unload()` | Despawns it and removes the instance from the bundle |
| `PrefabDespawning` | Invoked right before it despawns |

> [!IMPORTANT]
> Showing a prefab has to come after `Spawn`, because the receivers need the objects to exist.

## Who sees what

These extension methods live in `AegisEditor.API.Extensions`:

```csharp
prefab.Show(player);
prefab.Show(players);
prefab.Show(p => p.Team == Team.FoundationForces);
prefab.ShowAll();

prefab.Hide(player);
prefab.HideAll();

bool seen = prefab.IsVisibleTo(player);
```

`IsVisibleTo` is true only once the player has received the whole prefab. Spawning is spread across frames, so right after `Show` it can still be false.

### Lower level

`PlayerObjectUpdater.Instance` is what the extensions call. Use it directly for more control:

```csharp
PlayerObjectUpdater.Instance.AddReceiver(prefab, player);
PlayerObjectUpdater.Instance.RemoveReceiver(prefab, player);
IReadOnlyList<Player> receivers = PlayerObjectUpdater.Instance.GetReceivers(prefab);
```

## Events

| Event | Invoked when |
|---|---|
| `AegisAPI.BundleLoaded` | A bundle is loaded |
| `AegisAPI.SpawnableSpawned` | A spawnable is spawned |
| `AegisAPI.RequestUpdate` | A spawnable has property changes to send |
| `BundleInfo.PrefabSpawned` | A prefab of that bundle is spawned |
| `BundleInfo.BundleReloaded` | A bundle is reloaded |

## Spawnable types

`AegisSpawnable` is the base of everything in a prefab. It exposes `Position`, `Rotation`, `Scale` (world space) and `SpawnedBy`. Changing them at runtime marks the object dirty, and the updater sends the change to receivers in range.

```csharp
foreach (AegisSpawnable spawnable in prefab.Spawnables)
{
    if (spawnable is AegisText text)
        text.text = "Hello!";
}
```

> [!NOTE]
> Static objects never update. A spawnable you plan to move or change has to be dynamic.

## Custom behaviour

To change how server-side objects are spawned or how they get colliders, see [custom spawners & updaters](https://github.com/NotZer0Two/AegisEditor/wiki/Spawners-Updaters).