# Dollhouse

[English](README.md)

Dollhouse 是适用于受支持的独立版游戏的 Windows x64 启动器和模组加载器。你可以使用本地档案，按需开启内置的玩法修正，也可以安装模组来新增或替换 Unreal 资源，或修改游戏脚本。

## 开始使用

1. 在 [Releases 页面](https://github.com/fdolmodding/dollhouse/releases)下载 `Dollhouse.exe`。
2. 把它放进受支持的独立版游戏根目录，然后双击打开。Dollhouse 会在启动前检查原版游戏的可执行文件。Steam Playtest 版本暂不支持。
3. 在**游戏**选项卡里选择玩法设置，再通过 Dollhouse 启动游戏。要启用模组、调整顺序或修改设置，可以打开**模组**选项卡。启动时遇到问题，可以到**日志**选项卡查看。

Dollhouse 会将设置和本地档案保存在 `.dollhouse/` 下。换用新版 `Dollhouse.exe` 时，请保留这个目录。

## 安装模组

把模组目录或 `.fdmod` 模组包直接放进 `.dollhouse/mods/`。如果安装的是目录，清单应位于 `.dollhouse/mods/<mod>/mod.json`。打开**模组**选项卡启用它。如果这个模组有依赖，就把依赖项排在它上面。修改模组文件或加载顺序后，重新启动游戏即可生效。

## 制作模组

打开**模组**选项卡，点击**新建模组**，就能生成一份带清单、翻译文件和 AngelScript 示例的模组。

- [模组入门](modding/README.zh-Hans.md)介绍如何创建和打包模组。
- [打包指南](modding/packaging.zh-Hans.md)介绍如何分享、安装和解包单个 `.fdmod` 文件。
- [游戏资源和脚本](assets/README.zh-Hans.md)介绍如何浏览 PAK 并找到已编译的脚本缓存。
- [清单参考](modding/mod-json.zh-Hans.md)介绍 `mod.json`、设置、依赖和翻译。
- [脚本补丁入门](scripting/README.zh-Hans.md)演示如何用 AngelScript 修改游戏行为。
- [脚本 API 参考](scripting/api/README.zh-Hans.md)介绍输入查询、设置读取、本地化等功能。
- [编写模组的好习惯](modding/good-mod-practices.zh-Hans.md)介绍如何让模组更容易和其他模组一起使用。
- [旧版模组迁移指南](modding/migration-from-legacy.zh-Hans.md)介绍如何迁移使用 `mod.ini`、`Text.ini` 或 `//@hook` 的模组。
