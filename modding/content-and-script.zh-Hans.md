# `Content` 和 `Script` 目录

[English](content-and-script.md)

需要打包资源或脚本时，把 `Content/` 和 `Script/` 建在 [`mod.json`](mod-json.zh-Hans.md) 旁边。两个目录都可以再建子目录。Dollhouse 不区分扩展名大小写，也会跳过链接文件和目录，包括目录联接点。

```text
RoomEffects/
├── mod.json
├── Locales/
│   └── en.json
├── Content/
│   └── Effects/
│       └── RoomEffects.pak
└── Script/
    ├── RoomEffects.as
    └── Helpers/
        └── Formatting.as
```

## `Content/` 存放 Unreal PAK

把烘焙好的资源打包成与你的游戏版本兼容的 PAK，再放到 `Content/` 下的任意位置。Dollhouse 会沿用归档里自带的挂载点。如果要替换游戏资源，请确保归档中的资源解析后能找到与原版相同的游戏内路径。在 `Content/` 下挪动 PAK 不会改变这个路径。

游戏自带的 PAK 最先挂载，接着才按启动器列表从上到下挂载已启用的模组。如果一个模组里有多个 PAK，Dollhouse 会按相对路径升序挂载，排序时忽略大小写。几个归档包含同一份资源时，最后挂载的版本生效。给文件加 `_P.pak` 后缀不会改变模组的优先级。想看一个模组覆盖了哪些资源，或者哪些资源有冲突，可以打开 **Mods** 选项卡。

## `Script/` 存放 AngelScript

把 AngelScript 写成 UTF-8 编码的 `.as` 文件，放进 `Script/`，每个文件最多 4 MiB。补丁处理函数和普通脚本可以放在同一文件里，也可以分进子目录。第一次写补丁时，可以从[脚本补丁指南](../scripting/README.zh-Hans.md)开始。

Dollhouse 会按照启动器列表逐个编译已启用的模组，再链接通过检查的补丁。同一模组里，处理函数按脚本路径以及它们在文件中出现的顺序排列。如果脚本报错，模组的 PAK 可能已经挂载，并会留到游戏退出。修改文件后重新启动游戏即可。

[模组入门](README.zh-Hans.md)
