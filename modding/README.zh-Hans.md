# Dollhouse 模组入门

[English](README.md)

## 在启动器里创建模组

1. 打开**模组**选项卡，点击**新建模组**。
2. 填写名称和作者。启动器会根据这两项建议一个 ID，你也可以自己改。下面的示例用 **Room Effects** 作为名称，用 `example.room-effects` 作为 ID。
3. 选择模组的默认语言。对话框默认选中英语，也可以选简体中文或繁体中文。想在模组详情中放一段介绍的话，可以一起填写描述。
4. 点击**创建**。启动器会把新模组加入列表，并打开它在 `.dollhouse/mods/` 下的目录。

目录里已经有 `mod.json`、所选语言的翻译文件，以及放在 `Script/` 里的示例脚本。清单会把模组版本设为 `1.0.0`，并用你正在使用的加载器版本填写 `minimumModLoaderVersion`。翻译文件里会放入你写的描述，没填描述时就是一个空对象。

想试试示例脚本，可以启用模组并启动游戏，然后在 `runtime.log` 里找 `Hello, world!`。

接下来可以接着改示例脚本，也可以加自己的脚本。如果要发布 Unreal 资源，就建一个 [`Content/` 目录](content-and-script.zh-Hans.md)来放 PAK。下面是加了一个 PAK 之后的目录结构。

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

你也可以在 `.dollhouse/mods/` 下手动建目录，从[最小清单示例](mod-json.zh-Hans.md#最小示例)和它指定的翻译文件开始。

分享模组时，可以提供整个 `Room Effects/` 目录，也可以[打包成一个 `.fdmod` 文件](packaging.zh-Hans.md)。更新时请保留清单里的 `id`，这样即使改了名称，启动器也能认出原来的模组，保留它的设置和列表位置。

## 加载顺序和警告

启动器会从上到下加载已启用的模组。如果你的模组依赖另一个模组，对方必须已启用、版本兼容，而且排在你的模组前面。

两个 PAK 提供同一份资源时，最后挂载的版本生效。脚本的包装顺序则是排在前面的模组先运行，调用 `Original(...)` 时再交给下一个模组。

模组加载不了时，可以在**模组**选项卡打开它的详情，看看有没有包或依赖方面的警告。申请了[权限](mod-json.zh-Hans.md#权限)的模组，也要等你允许后才会加载。找脚本报错时，客户端看 `runtime.log`，模拟玩家服务器看 `server-runtime.log`。修好之后，可能需要重新启用模组。

- [清单和本地化](mod-json.zh-Hans.md)
- [Content 和 Script 目录](content-and-script.zh-Hans.md)
- [打包模组](packaging.zh-Hans.md)
- [编写 Dollhouse 模组的好习惯](good-mod-practices.zh-Hans.md)
- [将旧版模组迁移到 Dollhouse](migration-from-legacy.zh-Hans.md)
- [脚本补丁入门](../scripting/README.zh-Hans.md)
