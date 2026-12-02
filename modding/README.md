# Introduction to Dollhouse modding

[简体中文](README.zh-Hans.md)

To make a Dollhouse mod, start with a folder of your own. Give it a `mod.json` so the launcher knows what it’s loading, and include a translation file for your default language. From there you can add Unreal assets, AngelScript code, or both.

1. In the game folder where you run `Dollhouse.exe`, open `.dollhouse/mods/`.
2. Put your mod folder directly inside it. The example below uses `RoomEffects/`.
3. Add `mod.json` and the translation file it names in `defaultLocale`. If you’re starting from scratch, copy the [minimal example](mod-json.md).
4. Put your PAKs in [`Content/` and your scripts in `Script/`](content-and-script.md). You only need the folders you’ll use.
5. Open the **Mods** tab, make sure your mod is enabled, then start the game. If you change the files later, start the game again to pick up the changes.

```text
.dollhouse/
└── mods/
    └── RoomEffects/
        ├── mod.json
        ├── Locales/
        │   └── en.json
        ├── Content/
        │   └── RoomEffects.pak
        └── Script/
            └── RoomEffects.as
```

When you share the mod, package the `RoomEffects/` folder so players can drop it into `.dollhouse/mods/`. You can rename the folder or change the display name in later releases. Keep the manifest `id` the same so the launcher recognizes the mod and keeps its settings and position in the list.

## Load order and warnings

The launcher loads enabled mods from top to bottom. If your mod depends on another one, that mod needs to be enabled, have a compatible version, and appear earlier in the list.

When two PAKs provide the same asset, the last mounted copy wins. With scripts, the earlier wrapper runs first and hands off to the next one when it calls `Original(...)`.

If a mod won’t load, open its details in the **Mods** tab for package or dependency warnings. For a script error, check `runtime.log` on the client or `server-runtime.log` on the Simulated players server. After you fix the script, you may need to enable the mod again.

- [Manifest and localization](mod-json.md)
- [Content and Script folders](content-and-script.md)
- [Script patching introduction](../scripting/README.md)
