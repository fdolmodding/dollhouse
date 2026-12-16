# `DHState` shared session state

[简体中文](dhstate.zh-Hans.md)

Use `DHState` for values that change during play and that other mods may want to read, such as whether a feature is active. Values start from their manifest defaults when the process starts and survive map changes. The client and the Simulated players server each have their own values. Use [`DHConfig`](dhconfig.md) for player preferences saved through the launcher.

## Declare your state

Add a top-level `state` object to `mod.json` and set `minimumModLoaderVersion` to `"1.4.0"` or higher. Here are the properties to add to the manifest for `example.room-effects`.

```json
{
  "minimumModLoaderVersion": "1.4.0",
  "state": {
    "enabled": { "type": "boolean", "default": true, "access": "readWrite" },
    "intensity": { "type": "float", "default": 0.75, "min": 0, "max": 1 }
  }
}
```

Each key is a state ID and each field needs a `type` and `default`. State IDs and type-specific rules follow the manifest’s configuration rules, including numeric `min` and `max`, `select` option IDs, and `null` for an unbound hotkey. State fields need no launcher labels. [Manifest reference](../../modding/mod-json.md)

The owning mod can always write. Other active mods can read and subscribe. Set `"access": "readWrite"` to let them write too. The default is `"readOnly"`.

## Read and write a value

Use `DHState::GetBoolean("enabled")` for your own field or `DHState::FindBoolean("example.room-effects", "enabled")` for a field in another mod. Use the lookup that matches the type declared in the manifest.

| Type | Handle | Own field | Another mod’s field | Value type |
| --- | --- | --- | --- | --- |
| `boolean` | `DHStateBool` | `GetBoolean` | `FindBoolean` | `bool` |
| `int` | `DHStateInt` | `GetInt` | `FindInt` | `int` |
| `float` | `DHStateFloat` | `GetFloat` | `FindFloat` | `float` |
| `string` | `DHStateString` | `GetString` | `FindString` | `FString` |
| `select` | `DHStateSelection` | `GetSelection` | `FindSelection` | `FString` |
| `hotkey` | `DHStateHotkey` | `GetHotkey` | `FindHotkey` | `FKey` |

- `IsValid()` checks whether the handle refers to an available field of the requested type. Missing fields, type mismatches, and unavailable providers, including disabled mods or mods whose scripts were rejected, give invalid handles.
- `CanWrite()` checks whether you may write through the handle. Use it to decide whether a control should be editable.
- `Get()` reads the current value. An invalid handle reads as zero, false, empty text, or an unbound key. A `select` read gives the option ID.
- `Set(Value)` returns `true` for an accepted write, including a write that leaves the value unchanged. An invalid handle, a denied write, or a value outside the field’s constraints returns `false` and leaves the value as it was. Accepted writes are visible to reads immediately. Use `Set(FKey())` to clear a hotkey.

## Listen for changes

From an ordinary script class, pass a handle variable, `this`, and the bare name of a parameterless `void` script method declared on that class. Use the same arguments for `Unsubscribe`. Registering twice adds one subscription. You can use an ordinary script method for the callback.

Read the initial value yourself. Callbacks run at frame dispatch and report net changes, so two writes that restore the original value before dispatch produce no callback. A write made inside a callback can schedule another dispatch. Subscriptions are weak. Unsubscribe when you stop listening or before replacing the handle with one for a different field.

```angelscript
class U_RoomEffectsState : UScriptGameInstanceSubsystem
{
    DHStateBool Enabled;

    UFUNCTION(BlueprintOverride)
    void Initialize()
    {
        Enabled = DHState::GetBoolean("enabled");
        DHState::Subscribe(Enabled, this, ApplyEffects);
        ApplyEffects();
    }

    void ToggleEffects()
    {
        if (Enabled.IsValid())
            Enabled.Set(!Enabled.Get());
    }

    void ApplyEffects()
    {
        if (Enabled.Get())
            DHUtil::Print("Room effects enabled");
        else
            DHUtil::Print("Room effects disabled");
    }

    void StopListening()
    {
        DHState::Unsubscribe(Enabled, this, ApplyEffects);
    }
}
```

In this example `ApplyEffects()` logs the current value. Put your own effect update there and call `StopListening()` from your cleanup code.

## Integrate with another mod

Call `Connect()` after mods finish loading. An optional consumer can use `FindBoolean` without declaring a hard dependency or requiring a particular load order. Use `IsValid()` to decide whether to show the control and `CanWrite()` to decide whether to enable it.

```angelscript
class U_RoomEffectsControls : UObject
{
    DHStateBool Enabled;

    void Connect()
    {
        Enabled = DHState::FindBoolean("example.room-effects", "enabled");
    }

    bool SetEffectsEnabled(bool Value)
    {
        return Enabled.CanWrite() && Enabled.Set(Value);
    }
}
```

[Script API introduction](README.md)
