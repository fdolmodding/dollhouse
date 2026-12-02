# `DHLocale` 本地化

[English](dhlocale.md)

如果模组要显示标签或提示，把文字放进[翻译文件](../../modding/mod-json.zh-Hans.md#翻译文件)，这样就能添加译文。从加载器 `1.2.0` 起，可以用 `DHLocale` 直接拿到文字，也可以把翻译键交给游戏处理。

```angelscript
FString DHLocale::GetText(const FString& Key);
FString DHLocale::GetGameKey(const FString& Key);
```

- 想直接显示一条消息时，用 `GetText(Key)`。客户端和模拟玩家服务器都使用启动时的启动器语言。例如语言是 `pt-BR` 时，先查 `pt-BR`，再查 `pt`，最后查模组的默认语言。都找不到时，会返回键本身，并写一次日志提醒。
- 如果游戏字段需要的是翻译键，比如 `DT_HotKey.LanKey`，就用 `GetGameKey(Key)`。先在默认翻译文件中定义自己的键，Dollhouse 会为它生成游戏翻译键，供游戏按自身的语言设置查找。`mod.*` 和 `config.*` 条目留给清单和启动器使用，不会注册为游戏翻译键。
- 游戏翻译键在本次启动期间有效。在模拟玩家服务器上，或者游戏中没有注册对应条目时，`GetGameKey` 会像 `GetText` 一样返回可读文本。

## 示例

在 `mod.json` 中设定 `"defaultLocale": "en"`，然后将以下条目写入 `Locales/en.json`。

```json
{
  "ui.effects_enabled": "Effects enabled",
  "hud.toggle_effects": "Toggle effects"
}
```

可选的 `Locales/zh-Hans.json` 可以翻译这两个键。

```json
{
  "ui.effects_enabled": "特效已启用",
  "hud.toggle_effects": "切换特效"
}
```

```angelscript
void ShowEffectsEnabled()
{
    DHUtil::ShowToast(DHLocale::GetText("ui.effects_enabled"));
}

FString EffectsHotkeyLanguageKey()
{
    return DHLocale::GetGameKey("hud.toggle_effects");
}
```

这个例子里，短时提示直接使用译文。HUD 字段需要翻译键，所以把 `EffectsHotkeyLanguageKey()` 的结果交给它。

[脚本 API 入门](README.zh-Hans.md)
