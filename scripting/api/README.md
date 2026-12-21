# Dollhouse script API

[简体中文](README.zh-Hans.md)

You can call Dollhouse’s API anywhere you write mod code, whether that’s an ordinary function, a subsystem callback, or a patch handler. Use the namespace and function together, as in `DHInput::WasPressed(Key)`, and the loader will supply the API. If you need a value at startup, read it from a function such as `Initialize()`. The game compiler restricts API calls in global initializers.

```angelscript
void LogModLoaderVersion()
{
    DHUtil::PrintOnce("loader-version", DHBinary::ModLoaderVersion());
}
```

For a quick check of the version you’re running, call `LogModLoaderVersion()` from your startup code or a patch handler. Look for your mod’s ID in the log. You’ll see the version once per process.

## Modules

| Module | Purpose | Minimum mod loader version |
| --- | --- | --- |
| [`DHModLoader`](dhmodloader.md) | Query active mods and counts. | `1.1.0` |
| [`DHConfig`](dhconfig.md) | Read typed options and subscribe to live changes. | `1.1.0` for reads, `1.3.0` for live updates and subscriptions, `1.5.0` for multiple selections |
| [`DHState`](dhstate.md) | Share typed values across mods during a session and listen for changes. | `1.4.0` |
| [`DHInput`](dhinput.md) | Resolve keys and query held or newly pressed keys. | `1.1.0`, with key display names in `1.2.0` |
| [`DHLocale`](dhlocale.md) | Resolve mod text and provide keys to the game's translation system. | `1.2.0` |
| [`DHUtil`](dhutil.md) | Write log messages and display toasts. | `1.1.0`, with configurable toast duration in `1.2.0` |
| [`DHBinary`](dhbinary.md) | Read Dollhouse and mod loader versions. | `1.1.0` |

Use the table to work out the minimum version your mod needs, then set `minimumModLoaderVersion` in [`mod.json`](../../modding/mod-json.md). For example, if your script calls `DHConfig::Subscribe`, set it to `"1.3.0"`.

You don’t need to pass your mod ID when you read your own settings or state, look up text, or write a log message. Dollhouse uses the mod that made the call. The loader reserves the API namespaces, the `DHState` handle type names, `DHConfigValues`, and `DollhouseNative`.

[Script patching introduction](../README.md)
