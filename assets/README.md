# Inspecting game assets and scripts

[简体中文](README.zh-Hans.md)

If you’re making an asset override, start by finding the original package and its full path. If you’re writing a script patch, look up the game class, method signature, and the part of the method you want to change. Use files from the same standalone build you’ll mod.

- [Read the game’s PAK files](paks.md) to browse or export individual assets and find their paths.
- [Read the game’s scripts](scripts.md) to find the compiled AngelScript caches and use them to identify patch targets.

Export what you need to a working folder outside the game installation. When you’re ready to try the mod, put your own PAKs and patch scripts in the corresponding mod folders. [Mod folder layout](../modding/content-and-script.md)
