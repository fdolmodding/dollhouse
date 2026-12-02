# `DHBinary` 版本信息

[English](dhbinary.md)

排查问题时，可以用 `DHBinary` 查一查当前的 Dollhouse 构建和加载器版本。这两个值都是字符串，从加载器 `1.1.0` 起可用，在客户端和模拟玩家服务器上都能读取。

```angelscript
FString DHBinary::DollhouseVersion();
FString DHBinary::ModLoaderVersion();
```

| 函数 | 返回值 |
| --- | --- |
| `DollhouseVersion()` | Dollhouse 的十位构建时间戳（`yyMMddHHmm`），以字符串形式返回。 |
| `ModLoaderVersion()` | 加载器自身的语义化版本字符串，例如 `"1.3.0"`。 |

如果模组需要较新的 API 功能，就在 [`mod.json` 里填写最低版本](../../modding/mod-json.zh-Hans.md#清单字段)，让 Dollhouse 在加载模组前检查。

```angelscript
void LogVersions()
{
    DHUtil::PrintOnce(
        "versions",
        "Dollhouse " + DHBinary::DollhouseVersion()
            + ", mod loader " + DHBinary::ModLoaderVersion());
}
```

[脚本 API 入门](README.zh-Hans.md)
