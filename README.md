# Dollhouse

[简体中文](README.zh-Hans.md)

Dollhouse is a Windows x64 launcher and mod loader for a supported standalone game installation. It lets you play with local profiles, toggle built-in gameplay fixes, and install mods that add or replace Unreal assets or change game scripts.

## Get started

1. Download `Dollhouse.exe` from the [Releases page](https://github.com/fdolmodding/dollhouse/releases).
2. Put it in the root folder of a supported standalone game installation and double-click it. Dollhouse checks the original game executable before launch. The Steam Playtest build is unsupported.
3. Choose your gameplay options on the **Game** tab and start the game from Dollhouse. Use **Mods** to enable, reorder, or configure mods, and **Logs** if you need to check what happened during launch.

Dollhouse stores your settings and local profiles in `.dollhouse/`. Keep that folder when you replace `Dollhouse.exe` with a newer release.

## Install a mod

Put the mod’s folder or `.fdmod` package directly in `.dollhouse/mods/`. For a folder, its manifest should sit at `.dollhouse/mods/<mod>/mod.json`. Open the **Mods** tab to enable it. If it needs another mod, put that dependency higher in the list. Start the game again to apply changes to the installed files or load order.

## Make a mod

Open **Mods → New mod** to get a starter package with a manifest, a translation file, and a small AngelScript example.

- [Modding guide](modding/README.md) walks through creating and packaging a mod.
- [Packaging guide](modding/packaging.md) shows how to share, install, and unpack a single `.fdmod` file.
- [Game assets and scripts](assets/README.md) shows how to browse PAKs and find the compiled script caches.
- [Manifest reference](modding/mod-json.md) covers `mod.json`, settings, dependencies, and translations.
- [Script patching guide](scripting/README.md) shows how to change game behavior with AngelScript.
- [Script API reference](scripting/api/README.md) covers input, settings, localization, and more.
- [Good modding habits](modding/good-mod-practices.md) helps you write mods that play well together.
- [Legacy migration guide](modding/migration-from-legacy.md) explains how to port mods that use `mod.ini`, `Text.ini`, or `//@hook`.
