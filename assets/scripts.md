# Reading the game’s AngelScript

[简体中文](scripts.zh-Hans.md)

The standalone build ships its game logic in a compiled AngelScript cache. Your mod’s `.as` files are source code. Use the game cache as a reference when you need to identify a method to patch or understand how it calls another function. [How Unreal’s AngelScript integration uses precompiled data](https://angelscript.hazelight.se/cpp-bindings/precompiled-data/)

## Find the script files

1. In the [PAK viewer](paks.md), open the base `Pak02.pak` and find the `Script/` entries under the game project.
2. Export `PrecompiledScript_Shipping.Cache` and `Binds.Cache` as raw files to the same working folder. The first contains the compiled script modules. The second describes native types and functions the game exposes to script. Keep both from the same build.
3. If you’re investigating a setup that already replaces the script cache, identify which archive supplies that path. Use the original cache to study the base game and the winning cache to inspect what the modded setup actually runs.

## Find a name or read a method

A quick text search can tell you whether the extracted cache contains a name you already know. For example, run this from the folder containing the exported files with ripgrep installed.

```powershell
rg --text --only-matching --fixed-strings "EvaluatePlacement" .\PrecompiledScript_Shipping.Cache |
    Sort-Object -Unique
```

A match can come from a declaration, a call, or another reference. It won’t tell you the method’s owner or signature, and a missing match doesn’t rule out other encodings or references. Use a cache reader that supports this build when you need a function listing or bytecode. Give it the matching `Binds.Cache` if it supports resolving native symbols. Dollhouse’s public launcher doesn’t include a cache reader, so this step depends on the reader you have available.

In a listing, start with the full class or namespace name, then record the method’s return type, parameter order, and qualifiers. If the class inherits the method, check which class owns the body that actually runs. For an overloaded method, get the exact signature. For a patch inside a method, read the compiled instructions and check which calls, reads, or writes occur there. A name appearing elsewhere in the same module may belong to a different method or overload.

## Use the findings in a patch

Suppose a listing shows that `A_Arcade::Score` calls `GetBase` directly. That makes `GetBase` a candidate for a call target in [`WrapCall`](../scripting/wrap-call.md) or an [inner `Inject`](../scripting/inject.md#injection-inside-a-method). If the call occurs twice, check which compiled occurrence you want before choosing a zero-based `index`. Recheck the occurrence if a game update or a replacement cache changes the method.

Use a plain-text `.as` file for your [patch](../scripting/README.md) and put it in your mod’s `Script/` folder. Keep any disassembly or reconstructed source in your working folder as a reference. A readable reconstruction can help explain a branch, while the signature and compiled instructions are what the patch selector actually needs.
