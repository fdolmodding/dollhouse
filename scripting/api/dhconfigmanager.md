# `DHConfigManager`

[简体中文](dhconfigmanager.zh-Hans.md)

If you’re building a settings menu, `DHConfigManager` lets it show and change the options of every loaded mod. It’s available from mod loader `1.6.0`. For your own mod’s options, use [`DHConfig`](dhconfig.md), which doesn’t need a permission.

```angelscript
TArray<DHConfigOwner> DHConfigManager::GetOwners();
void DHConfigManager::Subscribe(UObject Listener, const FName& Callback);
void DHConfigManager::Unsubscribe(UObject Listener, const FName& Callback);
```

## Ask for permission

Add the `configManager` permission to [`mod.json`](../../modding/mod-json.md#permissions). Scripts that use `DHConfigManager` or its types won’t compile without it, and the mod stays off until the player allows it.

```json
{
  "minimumModLoaderVersion": "1.6.0",
  "permissions": ["configManager"]
}
```

## List the options

`GetOwners()` returns the loaded mods that have config fields, in launcher order. Each one lists its fields in manifest order.

```angelscript
struct DHConfigOwner
{
    FString Id;
    FString Name;
    TArray<DHConfigField> Fields;
}

struct DHConfigField
{
    FString Id;
    FString Label;
    FString Description;
    EDHConfigType Type;
    TArray<DHConfigChoice> Choices;
    bool HasRange;
    float64 Min;
    float64 Max;

    bool IsModified() const;
    bool Reset() const;
    // A getter and setter for each type, listed below.
}

struct DHConfigChoice
{
    FString Id;
    FString Label;
}
```

- `Label`, `Description`, and choice labels come from the mod’s locale files in the game’s current language. Call `GetOwners()` again if the player changes the language. `Description` is empty if the mod doesn’t provide one.
- `Choices` lists the options of a `select` or `multiselect` field in display order.
- `HasRange` is `true` for a number with both a `min` and a `max`. A field with only one of them reports `false`, but setters still enforce that limit.
- `IsModified()` tells you whether the value differs from the default. `Reset()` restores the default.

## Read and change a field

Check `Type`, then use the matching pair. They work like the getters and setters of [`DHConfigValues`](dhconfig.md), without the field ID.

| `EDHConfigType` | Getter | Setter | Value type |
| --- | --- | --- | --- |
| `Boolean` | `GetBoolean()` | `SetBoolean(Value)` | `bool` |
| `Int` | `GetInt()` | `SetInt(Value)` | `int` |
| `Float` | `GetFloat()` | `SetFloat(Value)` | `float64` |
| `String` | `GetString()` | `SetString(Value)` | `FString` |
| `Selection` | `GetSelection()` | `SetSelection(ChoiceId)` | `FString` |
| `Selections` | `GetSelections()` | `SetSelections(ChoiceIds)` | `TArray<FString>` |
| `Hotkey` | `GetHotkey()` | `SetHotkey(Key)` | `FKey` |

Getters always read the current value, so you can keep a `DHConfigField` for as long as its row is on screen. A setter returns `false` and changes nothing if the value isn’t allowed. Accepted changes apply immediately and are saved for the launcher. The mod that owns the option hears about it through its own `DHConfig` subscription.

## Keep a menu up to date

`Subscribe` calls you when any mod’s options change, whether from a script or the launcher. It also calls you when a setter refuses a value, so the menu can go back to showing the real one. The callback follows the same rules as [`DHConfig::Subscribe`](dhconfig.md#reacting-to-live-changes), and `Unsubscribe` takes the same arguments.

```angelscript
class U_OptionsOverview : UScriptGameInstanceSubsystem
{
    UFUNCTION(BlueprintOverride)
    void Initialize()
    {
        DHConfigManager::Subscribe(this, n"Refresh");
    }

    UFUNCTION(BlueprintOverride)
    void Deinitialize()
    {
        DHConfigManager::Unsubscribe(this, n"Refresh");
    }

    UFUNCTION()
    void Refresh()
    {
        TArray<DHConfigOwner> Owners = DHConfigManager::GetOwners();
        for (int OwnerIndex = 0; OwnerIndex < Owners.Num(); ++OwnerIndex)
        {
            DHConfigOwner Owner = Owners[OwnerIndex];
            for (int FieldIndex = 0; FieldIndex < Owner.Fields.Num(); ++FieldIndex)
            {
                if (Owner.Fields[FieldIndex].IsModified())
                    DHUtil::Print(Owner.Name + " changed " + Owner.Fields[FieldIndex].Label);
            }
        }
    }
}
```

This example logs every option that differs from its default. In a real menu, update the rows in `Refresh()` instead.

[Script API introduction](README.md)
