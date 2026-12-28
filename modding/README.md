# Introduction to Dollhouse modding

[简体中文](README.zh-Hans.md)

## Create a mod in the launcher

1. Open the **Mods** tab and choose **New mod**.
2. Enter a name and author. The launcher suggests an ID from those two names until you edit it yourself. For this example, use **Room Effects** as the name and `example.room-effects` as the ID.
3. Pick your mod’s default language. The dialog starts with English and also offers Simplified Chinese and Traditional Chinese. Add a description if you’d like one to appear in the mod’s details.
4. Click **Create**. The launcher adds the mod to the list and opens its folder under `.dollhouse/mods/`.

You’ll find a `mod.json`, a translation file for the language you picked, and a starter script in `Script/`. The manifest starts your mod at version `1.0.0` and sets `minimumModLoaderVersion` to the loader version you’re using. The translation file contains your description or an empty object.

To try the starter script, enable the mod and launch the game, then look for `Hello, world!` in `runtime.log`.

From there, edit the starter script or add your own. If you’re shipping Unreal assets, create a [`Content/` folder](content-and-script.md) for your PAKs. Here’s what the example looks like after adding one.

```text
.dollhouse/
└── mods/
    └── Room Effects/
        ├── mod.json
        ├── Locales/
        │   └── en.json
        ├── Content/
        │   └── RoomEffects.pak
        └── Script/
            └── RoomEffects.as
```

You can also make the folder yourself under `.dollhouse/mods/`. Start with the [minimal manifest](mod-json.md#a-minimal-example) and the translation file it names.

When you’re ready to share, you can give players the `Room Effects/` folder or [package it as one `.fdmod` file](packaging.md). Keep the manifest `id` the same across releases so the launcher recognizes the mod and keeps its settings and position in the list, even if you change its name.

## Load order and warnings

The launcher loads enabled mods from top to bottom. If your mod depends on another one, that mod needs to be enabled, have a compatible version, and appear earlier in the list.

When two PAKs provide the same asset, the last mounted copy wins. With scripts, the earlier wrapper runs first and hands off to the next one when it calls `Original(...)`.

If a mod won’t load, open its details in the **Mods** tab for package or dependency warnings. A mod that asks for [permissions](mod-json.md#permissions) also waits until you allow them. For a script error, check `runtime.log` on the client or `server-runtime.log` on the Simulated players server. After you fix the script, you may need to enable the mod again.

- [Manifest and localization](mod-json.md)
- [Content and Script folders](content-and-script.md)
- [Packaging a mod](packaging.md)
- [Good habits for Dollhouse mods](good-mod-practices.md)
- [Migrating a legacy mod to Dollhouse](migration-from-legacy.md)
- [Script patching introduction](../scripting/README.md)
