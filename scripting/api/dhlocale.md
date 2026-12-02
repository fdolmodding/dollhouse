# `DHLocale`

[简体中文](dhlocale.zh-Hans.md)

If your mod displays a label or message, keep the text in your [locale files](../../modding/mod-json.md#locale-catalogs) so it can be translated. With mod loader `1.2.0` or newer, use `DHLocale` to get the text yourself or hand the game a key to translate later.

```angelscript
FString DHLocale::GetText(const FString& Key);
FString DHLocale::GetGameKey(const FString& Key);
```

- Use `GetText(Key)` when you need a message you can show right away. It uses the launcher language from startup on both the client and the Simulated players server. For `pt-BR`, for instance, it checks `pt-BR`, then `pt`, then your mod’s default language. If the key is missing everywhere, it returns the key itself and writes a warning once.
- Use `GetGameKey(Key)` when the game expects a translation key, as it does for `DT_HotKey.LanKey`. Start with a custom key in your default locale file. Dollhouse creates a game key for it and the game translates that key using its own language. The `mod.*` and `config.*` entries are reserved for the manifest and launcher, so they aren’t registered as game keys.
- A game key is good for the current launch. On the Simulated players server, or if the game has no registered row for the key, `GetGameKey` falls back to the same text as `GetText`.

## Example

With `"defaultLocale": "en"` in `mod.json`, put these entries in `Locales/en.json`.

```json
{
  "ui.effects_enabled": "Effects enabled",
  "hud.toggle_effects": "Toggle effects"
}
```

The optional `Locales/zh-Hans.json` can translate both keys.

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

In this example, the toast gets translated text directly. The HUD field expects a key, so give it the result of `EffectsHotkeyLanguageKey()`.

[Script API introduction](README.md)
