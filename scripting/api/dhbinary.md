# `DHBinary`

[简体中文](dhbinary.zh-Hans.md)

If you’re troubleshooting a mod, it helps to know which Dollhouse build and loader are running. `DHBinary` gives you both as strings, starting with mod loader `1.1.0`. You can read them in the client or on the Simulated players server.

```angelscript
FString DHBinary::DollhouseVersion();
FString DHBinary::ModLoaderVersion();
```

| Function | Returns |
| --- | --- |
| `DollhouseVersion()` | Dollhouse's ten-digit build stamp (`yyMMddHHmm`), as text. |
| `ModLoaderVersion()` | The loader's own semantic version as text, such as `"1.3.0"`. |

If your mod needs a newer API feature, set its minimum loader version in [`mod.json`](../../modding/mod-json.md#manifest-fields) so Dollhouse can check it before loading the mod.

```angelscript
void LogVersions()
{
    DHUtil::PrintOnce(
        "versions",
        "Dollhouse " + DHBinary::DollhouseVersion()
            + ", mod loader " + DHBinary::ModLoaderVersion());
}
```

[Script API introduction](README.md)
