# Dollhouse 模组入门

[English](README.md)

制作 Dollhouse 模组时，先建一个目录，放入 `mod.json`，让启动器知道该加载什么，再准备一份默认语言的翻译文件。之后可以加入 Unreal 资源、AngelScript 脚本，也可以两者都加。

1. 在运行 `Dollhouse.exe` 的游戏目录里，打开 `.dollhouse/mods/`。
2. 把模组目录直接放进去。下面的示例用的是 `RoomEffects/`。
3. 添加 `mod.json`，再放入 `defaultLocale` 指定的翻译文件。如果是第一次做，可以从[最小示例](mod-json.zh-Hans.md)开始。
4. 将 PAK 放进 [`Content/`，脚本放进 `Script/`](content-and-script.zh-Hans.md)。用到哪个目录就建哪个。
5. 打开启动器的 **Mods** 选项卡，确认模组已启用，再启动游戏。之后修改了文件，重新启动游戏就能看到变化。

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

分享模组时，打包整个 `RoomEffects/` 目录，让玩家可以直接解压到 `.dollhouse/mods/`。以后可以改目录名或显示名称，但请保留清单里的 `id`，这样启动器就能认出原来的模组，保留它的设置和列表位置。

## 加载顺序和警告

启动器会从上到下加载已启用的模组。如果你的模组依赖另一个模组，对方必须已启用、版本兼容，而且排在你的模组前面。

两个 PAK 提供同一份资源时，最后挂载的版本生效。脚本的包装顺序则是排在前面的模组先运行，调用 `Original(...)` 时再交给下一个模组。

模组加载不了时，可以在 **Mods** 选项卡打开它的详情，看看有没有包或依赖方面的警告。找脚本报错时，客户端看 `runtime.log`，模拟玩家服务器看 `server-runtime.log`。修好之后，可能需要重新启用模组。

- [清单和本地化](mod-json.zh-Hans.md)
- [Content 和 Script 目录](content-and-script.zh-Hans.md)
- [脚本补丁入门](../scripting/README.zh-Hans.md)
