# Reading the game’s PAK files

[简体中文](paks.zh-Hans.md)

An Unreal `.pak` archive contains an index of file paths and the data for those files. Start with the index when you want to locate an asset, see which archive supplies it, or find the script cache. Export the actual files when you need to inspect their contents.

## Open the archive

1. Find the game project directory inside the installation. Its `Content/Paks/` directory holds the main archives, including numbered files such as `Pak02.pak`. For a clean baseline, start with those base archives and keep any custom PAKs out of the viewer’s selection.
2. Point an Unreal archive reader such as FModel at that PAK directory. Use a reader that supports version 12 PAK indexes and select the engine profile for your build when the tool asks. The base indexes are encrypted, so the reader needs a matching AES key you already have access to. [FModel getting started](https://github.com/4sval/FModel/wiki/Getting-Started) · [CUE4Parse PAK reader](https://github.com/FabianFG/CUE4Parse/blob/master/CUE4Parse/UE4/Pak/PakFileReader.cs)
3. Load the archive in the **Archives** view and browse its folders. Search for a name or path fragment, then record both the archive name and the entry’s full path. Load one archive at a time when you need to distinguish two copies of the same path. [FModel archive navigation](https://github.com/4sval/FModel/wiki/Getting-Started#archives)

Dollhouse’s **Mods** tab can show the paths inside a mod’s PAK and count how many assets it overrides. Use an archive reader when you need to browse the original game’s files or export their contents.

## Export just what you need

- For a texture or a mesh you want to look at, open the cooked asset and use the viewer’s preview or export. Reading an asset’s properties can require the right engine profile and a matching `.usmap` if the asset uses unversioned properties. [FModel settings](https://github.com/4sval/FModel/wiki/Settings-Explanation)
- For cooked files or a script `.Cache`, export the original bytes to a working directory. FModel’s **Raw Data** option in **Views → Export Session** is intended for raw exports. Check that you have the actual `.Cache` file or the cooked package and its companions, such as `.uasset`, `.uexp`, or `.ubulk` when present. [FModel export options](https://github.com/4sval/FModel/releases/tag/aug-2026)
- If a PAK lists successfully but an asset won’t preview, try exporting the raw files. Listing, extracting, and decoding an object are separate steps. An extraction error can mean the reader lacks the compression method that entry uses, whereas a preview error can mean the asset format or mappings don’t match.

## Turn a path into an override

The embedded mount point and the entry path together determine where an asset appears in the game. For example, if the game resolves a texture to `Content/UI/Icons/T_Status.uasset` within its project, a replacement should resolve to that same location. Keep track of the full path and any companion files when you build the replacement. The name you give the mod’s PAK on disk does not determine the asset path.

Put your finished PAK in the mod’s `Content/` folder. If two enabled mods provide the same in-game path, the last mounted copy wins. [Content and Script folders](../modding/content-and-script.md)

To find the built-in AngelScript, start with [reading the script caches](scripts.md).
