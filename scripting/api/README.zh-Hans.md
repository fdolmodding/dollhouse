# Dollhouse 脚本 API

[English](README.md)

不管是在普通函数、子系统回调，还是补丁处理函数里，都可以调用 Dollhouse 的 API。写上命名空间和函数名就行，例如 `DHInput::WasPressed(Key)`，加载器会提供这些函数。如果启动时就要读取某个值，可以放到 `Initialize()` 之类的函数里。游戏编译器会限制全局初始化时的 API 调用。

```angelscript
void LogModLoaderVersion()
{
    DHUtil::PrintOnce("loader-version", DHBinary::ModLoaderVersion());
}
```

想确认自己正在用哪个版本，可以在启动代码或补丁处理函数里调用 `LogModLoaderVersion()`，然后在日志中找自己的模组 ID。每个进程只会记录一次。

## 模块

| 模块 | 用途 | 最低模组加载器版本 |
| --- | --- | --- |
| [`DHModLoader`](dhmodloader.zh-Hans.md) | 查询模组是否生效及模组数量。 | `1.1.0` |
| [`DHConfig`](dhconfig.zh-Hans.md) | 读取带类型的配置项，并订阅实时变更。 | 读取需要 `1.1.0`，实时更新和订阅需要 `1.3.0` |
| [`DHInput`](dhinput.zh-Hans.md) | 解析按键并查询持续按下或刚按下的状态。 | `1.1.0`，按键显示名称需要 `1.2.0` |
| [`DHLocale`](dhlocale.zh-Hans.md) | 查找模组译文，并向游戏翻译系统提供键。 | `1.2.0` |
| [`DHUtil`](dhutil.zh-Hans.md) | 写入日志并显示短时提示。 | `1.1.0`，自定义提示时长需要 `1.2.0` |
| [`DHBinary`](dhbinary.zh-Hans.md) | 读取 Dollhouse 和模组加载器的版本。 | `1.1.0` |

用上表找出模组所需的最低版本，再把它填到 [`mod.json`](../../modding/mod-json.zh-Hans.md) 的 `modLoaderVersion` 中。例如，同时用了 `DHInput::WasPressed` 和 `DHInput::GetKeyDisplayName`，就填 `1.2.0`。

读取自己的设置、查找译文或写日志时，不用传模组 ID，Dollhouse 会认出是谁发起了调用。给脚本里的类型或命名空间取名时，请避开这六个命名空间以及 `DHConfigValues` 和 `DollhouseNative`。

[脚本补丁入门](../README.zh-Hans.md)
