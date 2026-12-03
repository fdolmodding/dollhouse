# Packaging a mod

[简体中文](packaging.zh-Hans.md)

When your mod is ready to share, Dollhouse can turn its folder into a single `.fdmod` file. Players can install that file directly. Keep your working folder for editing and make a new package when you release an update.

## Create a package

1. Open **Mods** in the launcher, then open the details for your folder mod.
2. Choose **Package…** and save the file outside your working mod folder. Use a location outside `.dollhouse/mods/` for exports. For example, a folder called `Room Effects` can become `Room Effects.fdmod`.
3. Wait for Dollhouse to finish copying and checking the files. Share the resulting `.fdmod`.

Dollhouse copies the folder and leaves it available for editing. Choose a new filename or move the previous export aside if one already exists at the destination. You can cancel a transfer from the details dialog.

## Install or update a package

Put the `.fdmod` file directly in `.dollhouse/mods/`, then enable it on the **Mods** tab. Dollhouse reads the scripts, translations, and PAKs from the package. Install any required mods separately and put them above the package in the list.

```text
.dollhouse/
└── mods/
    └── Room Effects.fdmod
```

Keep one installed copy of each mod ID. A working folder and its packaged copy still have the same `id` in `mod.json`. If both are in the mods folder, Dollhouse marks them as duplicates. To switch formats or install a new release, close the game, move the old copy out of the mods folder, and put the new one in its place. Keeping the same ID preserves your options and load order.

## Unpack a package for editing

In **Mods**, open the package’s details, choose **Unpackage…**, and select a parent folder. Dollhouse creates a new folder named after the package, so `Room Effects.fdmod` becomes `Room Effects/`. Choose a parent folder that doesn’t already contain a folder with that name.

You can edit the unpacked files and package them again once the folder appears in **Mods**. Move the original package out of `.dollhouse/mods/` before installing the editable copy.

## What goes in the file

The `.fdmod` uses the same layout as a [folder mod](README.md). The archive opens directly onto [`mod.json`](mod-json.md), with `Locales/` alongside it and `Content/` or `Script/` as needed. The launcher makes an uncompressed archive. Use **Package…** to export it, since a typical compressed ZIP renamed to `.fdmod` won’t load.

Use ordinary PAKs for packaged assets. IoStore files (`.utoc` and `.ucas`) and PAK signature sidecars (`.sig`) are unsupported in `.fdmod` files. If an export fails, check the message in the mod’s details, correct the source folder or choose another destination, and try again.
