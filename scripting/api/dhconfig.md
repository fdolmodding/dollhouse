# `DHConfig` and `DHConfigValues`

[简体中文](dhconfig.zh-Hans.md)

If players can change your mod’s options in the launcher, `DHConfig` is how your scripts read those choices. It works with the fields in your [`mod.json`](../../modding/mod-json.md). You can read settings with mod loader `1.1.0` or newer. For changes to take effect while the game is running, you’ll need `1.3.0`, which also adds `Subscribe` and `Unsubscribe`. Scripts can change your mod’s own options from `1.6.0`.

```angelscript
DHConfigValues DHConfig::Get();
void DHConfig::Subscribe(UObject Listener, const FName& Callback);
void DHConfig::Unsubscribe(UObject Listener, const FName& Callback);

struct DHConfigValues
{
    int GetInt(const FString& FieldId) const;
    float GetFloat(const FString& FieldId) const;
    bool GetBoolean(const FString& FieldId) const;
    FString GetString(const FString& FieldId) const;
    FString GetSelection(const FString& FieldId) const;
    TArray<FString> GetSelections(const FString& FieldId) const;
    FKey GetHotkey(const FString& FieldId) const;

    bool SetInt(const FString& FieldId, int Value) const;
    bool SetFloat(const FString& FieldId, float64 Value) const;
    bool SetBoolean(const FString& FieldId, bool Value) const;
    bool SetString(const FString& FieldId, const FString& Value) const;
    bool SetSelection(const FString& FieldId, const FString& ChoiceId) const;
    bool SetSelections(const FString& FieldId, const TArray<FString>& ChoiceIds) const;
    bool SetHotkey(const FString& FieldId, FKey Key) const;
}
```

## Reading values

Use the field’s exact `id` and pick the getter that matches its type. You’ll get the player’s saved choice if it’s still valid, or the default from your manifest if they haven’t set one or their old choice is no longer valid.

| Field type | Getter | If the field is missing or the type differs |
| --- | --- | --- |
| `int` | `GetInt` | `0` |
| `float` | `GetFloat` | `0.0` |
| `boolean` | `GetBoolean` | `false` |
| `string` | `GetString` | Empty string |
| `select` | `GetSelection` | Empty string |
| `multiselect` | `GetSelections` | Empty array |
| `hotkey` | `GetHotkey` | Invalid `FKey` |

If you mistype a field name or pick the wrong getter, check the log for a diagnostic. `GetSelection` returns one option ID. `GetSelections` returns a fresh `TArray<FString>` of selected IDs in ID order, or an empty array when nothing is selected. Editing the array changes only your copy. An unbound hotkey gives you an invalid `FKey`.

Get a `DHConfigValues` from `DHConfig::Get()` and keep it in a field or pass it to another function if that’s convenient. It remembers which mod it belongs to and reads the latest value every time you use a getter. If you cache a getter’s result, refresh that copy in your config change callback.

## Changing values

Each getter has a setter for the same field type, such as `SetInt` for `int` or `SetSelections` for `multiselect`. Use them when players can change an option from inside your mod, for example with a hotkey. Your mod can only set fields from its own `mod.json`. To change the options of other mods, see [`DHConfigManager`](dhconfigmanager.md).

A setter returns `true` if the value is allowed, even if it’s the one already set. It returns `false` and changes nothing if the value breaks the field’s rules, such as a number outside `min` and `max`, or if the field is missing or has another type. Pass an invalid key such as `FKey()` to `SetHotkey` to unbind it.

```angelscript
void ToggleNotifications()
{
    DHConfigValues Config = DHConfig::Get();
    Config.SetBoolean("show_notifications", !Config.GetBoolean("show_notifications"));
}
```

Your getters see the new value right away, and your `Subscribe` callbacks run after the frame. The launcher shows it too, since the change is saved like one the player made. If the client and the Simulated players server both set a field, the last change wins, so set it from one side only. For values that change often during play, use [`DHState`](dhstate.md) or an ordinary variable instead.

## Reacting to live changes

Read the initial values when your mod starts, then use `Subscribe(Listener, Callback)` to call the same code when a setting changes. The callback should be a parameterless `void` instance method marked `UFUNCTION()`, with no RPC annotations. Pass its name as an `FName`. Dollhouse calls it on the game thread after publishing the new values. Subscribing doesn’t call it immediately, and registering the same callback again has no effect.

When you’re done listening, pass the same object and method name to `Unsubscribe`. A subscription won’t keep an object alive, and Dollhouse skips callbacks if the listener is gone or its world is being torn down. The client and the Simulated players server may pick up the same saved change on different frames.

```angelscript
class U_RoomEffectsConfig : UScriptGameInstanceSubsystem
{
    int Volume;

    void StartListening()
    {
        ApplyOptions();
        DHConfig::Subscribe(this, n"ApplyOptions");
    }

    void StopListening()
    {
        DHConfig::Unsubscribe(this, n"ApplyOptions");
    }

    UFUNCTION()
    void ApplyOptions()
    {
        Volume = DHConfig::Get().GetInt("volume");
    }
}
```

Call `StartListening()` from your subsystem's startup code and `StopListening()` during cleanup. This example uses the `volume` field from the [manifest guide](../../modding/mod-json.md).

[Script API introduction](README.md)
