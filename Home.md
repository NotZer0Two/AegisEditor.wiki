# AegisEditor

Welcome to the AegisEditor wiki! Aegis is a schematic and prefab editor for SCP: Secret Laboratory servers, built on Unity. It's a port of MeowEditor with a cleaner API, and everything it spawns is client-side.

> [!TIP]
> Quick start: [your first schematic](https://github.com/NotZer0Two/AegisEditor/wiki/First-Schematic)

> [!IMPORTANT]
> Aegis is in beta and runs on LabAPI only. Coming from MER? See [differences](https://github.com/NotZer0Two/AegisEditor/wiki/Differences) and [importing](https://github.com/NotZer0Two/AegisEditor/wiki/Importing).

> [!NOTE]
> The Unity package needs Unity 2021.3 or newer.

## Core Concepts

You build a **prefab** in Unity. Its root is an `AegisPrefab`, and everything inside it is a **spawnable** (a primitive, a light, a door...).
When you build, the prefabs are packed into a **bundle**, a single file you drop into the server's `Bundles` folder.
On the server, a bundle is loaded as a `BundleInfo`. Each prefab you spawn from it becomes a `PrefabInfo`.
A spawned prefab is invisible to everyone until you choose who sees it. The players you pick are its **receivers**, and only they get the objects and their updates.

> [!TIP]
> If you just want it visible to everyone, `AegisSchematic.Spawn` does both steps in one call.

```csharp
PrefabInfo? prefab = AegisSchematic.Spawn("mybundle", "MyPrefab", position);
```

See also: [installation](https://github.com/NotZer0Two/AegisEditor/wiki/Installation) [spawnables](https://github.com/NotZer0Two/AegisEditor/wiki/Spawnables) [commands](https://github.com/NotZer0Two/AegisEditor/wiki/Commands)

## Spawnables

Every spawnable lives on a GameObject inside your prefab. They come in three flavors depending on where they exist.

| Type | Kind | Notes |
|---|---|---|
| Primitive | Client-side | Shape, color, visible and collidable flags |
| Light | Client-side | Color, intensity, range, shadows |
| Text | Client-side | Optional billboard, so it always faces the player |
| Culling Parent | Client-side | Hides its children while nobody is in range |
| Capybara | Hybrid | Client-side, with a server-side collider |
| Item | Server-side | Hidden from players who aren't receivers |
| Asset | Server-side | Hidden from players who aren't receivers |
| Door | Server-side | Light, Heavy, Bulk or Entrance |
| Waypoint | Server-side | Hidden from players who aren't receivers |

See the [spawnables](https://github.com/NotZer0Two/AegisEditor/wiki/Spawnables) page for every option.

## Static & Dynamic Objects

Objects that never move are marked static when they spawn and cost nothing afterwards. Objects that do move, change color, change text and so on are registered with the updater, which sends their changes to the receivers in range.

> [!NOTE]
> Updates are only sent to receivers within `UpdateDistance` (75 m by default) of the object.

## Settings

Server options live in the plugin config: auto-spawn for joining players, update interval and distance, spawn budget and more. See [configuration](https://github.com/NotZer0Two/AegisEditor/wiki/Configuration).