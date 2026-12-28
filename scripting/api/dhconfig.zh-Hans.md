# `DHConfig` 和 `DHConfigValues` 配置

[English](dhconfig.md)

如果玩家能在启动器里调整模组设置，脚本就可以用 `DHConfig` 读取他们的选择。配置项来自你的 [`mod.json`](../../modding/mod-json.zh-Hans.md)。读取配置需要加载器 `1.1.0` 或更新版本。如果希望玩家在游戏运行期间修改设置并立即生效，需要 `1.3.0`，这个版本也加入了 `Subscribe` 和 `Unsubscribe`。从 `1.6.0` 起，脚本还可以修改自己模组的选项。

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

## 读取配置值

填入准确的字段 `id`，并选择与字段类型对应的读取函数。玩家保存的值仍然有效时，会读到玩家的选择。若玩家还没设置，或者旧的选择已经失效，就会读到清单里的默认值。

| 字段类型 | 读取函数 | 字段缺失或类型不匹配时的返回值 |
| --- | --- | --- |
| `int` | `GetInt` | `0` |
| `float` | `GetFloat` | `0.0` |
| `boolean` | `GetBoolean` | `false` |
| `string` | `GetString` | 空字符串 |
| `select` | `GetSelection` | 空字符串 |
| `multiselect` | `GetSelections` | 空数组 |
| `hotkey` | `GetHotkey` | 无效的 `FKey` |

如果写错字段名或选错读取函数，可以到日志里找相关提示。`select` 字段返回选中的选项 ID，未绑定的快捷键返回无效的 `FKey`。

用 `DHConfig::Get()` 取到 `DHConfigValues` 后，可以把它保存在字段里，也可以传给其他函数。它会记住所属模组，每次读取都能拿到最新设置。如果另外缓存了读取结果，可以在配置变更回调里刷新这份副本。

## 修改配置值

每个读取函数都有对应同一字段类型的写入函数，例如 `int` 用 `SetInt`，`multiselect` 用 `SetSelections`。如果玩家可以在你的模组里直接改选项，比如按快捷键切换，就可以用它们。模组只能修改自己 `mod.json` 里的字段。要修改其他模组的选项，请看 [`DHConfigManager`](dhconfigmanager.zh-Hans.md)。

值符合要求时返回 `true`，即使与当前值相同。值不符合字段规则时返回 `false`，不作任何改动，例如数值超出 `min` 和 `max`。字段缺失或类型不匹配时也一样。向 `SetHotkey` 传入 `FKey()` 这样的无效按键可以解除绑定。

```angelscript
void ToggleNotifications()
{
    DHConfigValues Config = DHConfig::Get();
    Config.SetBoolean("show_notifications", !Config.GetBoolean("show_notifications"));
}
```

读取函数马上就能读到新值，`Subscribe` 注册的回调会在这一帧之后执行。改动会像玩家自己设置的一样保存下来，启动器里也会显示。如果客户端和模拟玩家服务器都修改同一个字段，以最后一次为准，所以只在其中一端修改即可。游玩期间频繁变化的值，请用 [`DHState`](dhstate.zh-Hans.md) 或普通变量。

## 响应实时变更

模组启动时先读取一次初始设置，再用 `Subscribe(Listener, Callback)` 在设置变化时执行同一段代码。回调应是带 `UFUNCTION()` 的无参数 `void` 实例方法，并且不带 RPC 注解。用 `FName` 传入方法名。Dollhouse 会在新设置生效后，在游戏线程上调用它。订阅时不会立即调用，重复注册同一回调也不会多调用一次。

不需要再监听时，将同一个对象和方法名传给 `Unsubscribe`。订阅不会阻止对象被销毁，如果监听对象已销毁或它所在的世界正在清理，Dollhouse 会跳过回调。客户端和模拟玩家服务器可能在不同帧读到同一次保存的变更。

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

请在子系统的启动代码中调用 `StartListening()`，并在清理时调用 `StopListening()`。示例使用[清单指南](../../modding/mod-json.zh-Hans.md)中的 `volume` 字段。

[脚本 API 入门](README.zh-Hans.md)
