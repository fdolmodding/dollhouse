# The `Content` and `Script` folders

[简体中文](content-and-script.zh-Hans.md)

Put `Content/` and `Script/` next to your [`mod.json`](mod-json.md) when you have something to put in them. You can use subfolders in either one. Dollhouse ignores case in file extensions and skips linked files and folders, including junctions.

```text
RoomEffects/
├── mod.json
├── Locales/
│   └── en.json
├── Content/
│   └── Effects/
│       └── RoomEffects.pak
└── Script/
    ├── RoomEffects.as
    └── Helpers/
        └── Formatting.as
```

## `Content/` contains Unreal PAKs

Pack your cooked assets into a PAK that works with your game build, then place it anywhere under `Content/`. Dollhouse keeps the mount point inside the archive. If you want to replace a game asset, make sure the packed asset resolves to the original in-game path. Moving the PAK between folders under `Content/` won’t change that path.

The game’s own PAKs mount first, followed by your enabled mods from top to bottom in the launcher. If a mod contains several PAKs, Dollhouse mounts them in ascending order by relative path, ignoring case. When two archives contain the same asset, the last one mounted wins. Giving a file the `_P.pak` suffix won’t move it ahead of another mod. To see what a mod replaces or which assets conflict, open the **Mods** tab.

## `Script/` contains AngelScript

Save AngelScript in UTF-8 `.as` files under `Script/`, up to 4 MiB each. You can keep patch handlers and ordinary script code in the same file or split them into subfolders. If you’re writing your first patch, start with the [scripting guide](../scripting/README.md).

Dollhouse compiles enabled mods one by one in launcher order, then links the patches that passed. Inside a mod, handler order follows the script paths and the order the handlers appear in each file. If you hit a script error, the mod’s PAKs may already be mounted and stay mounted until you quit. Start the game again to pick up changes.

[Modding introduction](README.md)
