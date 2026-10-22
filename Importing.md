# Importing

AegisEditor can turn existing schematics into Aegis prefabs, so you don't have to rebuild them by hand. Imports run inside the Unity editor.

> [!TIP]
> Coming from MER? Select your schematic folder and import it. See [MER schematics](#mer-schematics) for what carries over.

## Importing a schematic

1. Open your Unity project with the AegisEditor package installed.
2. *(Optional)* Select an existing Aegis prefab in the hierarchy if you want the schematic added to it.
3. Click **GameObject → AegisEditor → Import...**
4. Pick the schematic's folder.

Aegis checks every importer and uses the first one that recognises the folder. If none does, you'll see `No importer accepts '<path>'` in the console.

## Importing many at once

**GameObject → AegisEditor → Import (Multiple)...** takes a root folder. Every folder inside it that an importer recognises is imported into its **own new prefab**, whatever you have selected.

> [!NOTE]
> Folders no importer accepts are skipped silently. Check the console if you expected more prefabs than you got.

### Animators

If a block names an animator, Aegis looks for it in two places:

1. Asset bundles that are already loaded in the editor.
2. A file with that name inside the schematic folder.

If it finds one, it attaches an `Animator` with that controller.

> [!NOTE]
> The animator is kept when you build the bundle

### What doesn't come across

> [!WARNING]
> Nested schematic blocks are skipped, **along with all of their children**. Import those schematics on their own and add them to the prefab.

## Asset bundles

Aegis can also read back a bundle it built (`.bundle` or `.assets`). It picks the prefab with an `AegisPrefab` component, or the first prefab in the file, and copies its children into the target prefab.

## Supported formats

| Format | Input | Menu |
|---|---|---|
| MER schematic | Folder with `<name>.json` | ✅ |
