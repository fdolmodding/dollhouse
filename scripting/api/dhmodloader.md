# `DHModLoader`

[简体中文](dhmodloader.zh-Hans.md)

If your mod has a feature that only makes sense when another mod is running, check for it with `DHModLoader`. The functions have been available in both the game client and the Simulated players server since mod loader `1.1.0`.

```angelscript
bool DHModLoader::IsModLoaded(const FString& ModId);
int DHModLoader::TotalMods();
int DHModLoader::LoadedMods();
```

| Function | Returns |
| --- | --- |
| `IsModLoaded(ModId)` | Whether the mod with that manifest ID is active. Unknown, disabled, invalid, blocked, and script-rejected mods return `false`. Use the `id` in `mod.json`. |
| `TotalMods()` | The count of installed mods discovered by the loader, including disabled and invalid mods and Dollhouse’s built-in mods. |
| `LoadedMods()` | The count of active mods. Valid, enabled content-only mods and active built-in mods also count. |

Query from a patch handler or once startup has finished, so the loader has had a chance to compile all the mods. If another mod’s scripts fail, it may still have PAKs mounted for that launch even though `IsModLoaded` returns `false`.

```angelscript
void LogOptionalIntegration()
{
    if (DHModLoader::IsModLoaded("example.room-effects"))
        DHUtil::PrintOnce("room-effects", "Room Effects integration is active");
}
```

For a mod you can’t run without, declare the dependency in [`mod.json`](../../modding/mod-json.md). That lets the launcher check its version and load order before starting the game.

[Script API introduction](README.md)
