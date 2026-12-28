# `DHModLoader` 模组状态

[English](dhmodloader.md)

如果模组有个功能只在另一个模组生效时才有用，可以用 `DHModLoader` 先查一下。从加载器 `1.1.0` 起，游戏客户端和模拟玩家服务器都能调用这些函数。

```angelscript
bool DHModLoader::IsModLoaded(const FString& ModId);
int DHModLoader::TotalMods();
int DHModLoader::LoadedMods();
```

| 函数 | 返回值 |
| --- | --- |
| `IsModLoaded(ModId)` | 指定清单 ID 的模组是否生效。未找到、禁用、无效、因依赖被阻止或脚本被拒绝的模组都返回 `false`。请传入 `mod.json` 中的 `id`。 |
| `TotalMods()` | 加载器发现的已安装模组数量，包括禁用和无效的模组，以及 Dollhouse 的内置模组。 |
| `LoadedMods()` | 已生效的模组数量。有效且已启用的纯资源模组和已生效的内置模组也计入。 |

在补丁处理函数里查询，或等启动完成后再查，这样加载器已经编译完所有模组。若另一个模组的脚本失败，本次启动中它的 PAK 可能还挂载着，但 `IsModLoaded` 会返回 `false`。

```angelscript
void LogOptionalIntegration()
{
    if (DHModLoader::IsModLoaded("example.room-effects"))
        DHUtil::PrintOnce("room-effects", "Room Effects integration is active");
}
```

如果缺了另一个模组就无法运行，请在 [`mod.json`](../../modding/mod-json.zh-Hans.md) 中声明依赖，让启动器在进入游戏前检查其版本和加载顺序。

[脚本 API 入门](README.zh-Hans.md)
