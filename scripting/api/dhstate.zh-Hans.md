# `DHState` 共享会话状态

[English](dhstate.md)

用 `DHState` 保存游玩期间会变化、也可能被其他模组读取的值，例如某个功能是否正在运行。进程启动时按清单设置默认值，换地图后继续保留。客户端和模拟玩家服务器各自维护一份状态。需要由启动器保存玩家偏好时，用 [`DHConfig`](dhconfig.zh-Hans.md)。

## 声明状态

在 `mod.json` 的顶层添加 `state` 对象，并将 `minimumModLoaderVersion` 设为 `"1.4.0"` 或更高版本。下面是模组 `example.room-effects` 要加到清单里的属性。

```json
{
  "minimumModLoaderVersion": "1.4.0",
  "state": {
    "enabled": { "type": "boolean", "default": true, "access": "readWrite" },
    "intensity": { "type": "float", "default": 0.75, "min": 0, "max": 1 }
  }
}
```

每个键都是状态 ID，每个字段都要声明 `type` 和 `default`。状态 ID 和类型约束沿用配置项的规则，包括数值的 `min` 和 `max`、`select` 的选项 ID，以及表示未绑定快捷键的 `null`。状态字段无需提供启动器标签。[清单参考](../../modding/mod-json.zh-Hans.md)

字段所属的模组始终可以写入。其他已生效的模组可以读取和订阅。要允许其他模组写入，设为 `"access": "readWrite"`。默认值为 `"readOnly"`。

## 读写状态值

用 `DHState::GetBoolean("enabled")` 读取本模组的字段句柄，或用 `DHState::FindBoolean("example.room-effects", "enabled")` 查找其他模组的字段句柄。查找函数要与清单里声明的类型对应。

| 类型 | 句柄 | 本模组字段 | 其他模组的字段 | 值类型 |
| --- | --- | --- | --- | --- |
| `boolean` | `DHStateBool` | `GetBoolean` | `FindBoolean` | `bool` |
| `int` | `DHStateInt` | `GetInt` | `FindInt` | `int` |
| `float` | `DHStateFloat` | `GetFloat` | `FindFloat` | `float` |
| `string` | `DHStateString` | `GetString` | `FindString` | `FString` |
| `select` | `DHStateSelection` | `GetSelection` | `FindSelection` | `FString` |
| `hotkey` | `DHStateHotkey` | `GetHotkey` | `FindHotkey` | `FKey` |

- `IsValid()` 检查句柄是否指向可用且类型匹配的字段。字段缺失、类型不符或提供方不可用时，句柄无效，例如提供方被停用或脚本被拒绝。
- `CanWrite()` 检查能否通过句柄写入，可用它决定控件是否允许编辑。
- `Get()` 读取当前值。无效句柄会返回零、`false`、空字符串或未绑定的按键。`select` 字段返回选项 ID。
- `Set(Value)` 在写入被接受时返回 `true`，即使新值与当前值相同。句柄无效、写入被拒绝或值不满足字段约束时，返回 `false`，原值保持不变。写入成功后立即可以读到新值。使用 `Set(FKey())` 清除快捷键。

## 监听变化

在普通脚本类中，传入一个句柄变量、`this` 和该类中声明的无参数 `void` 脚本方法名。取消订阅时向 `Unsubscribe` 传入相同的参数。重复注册同一订阅只会保留一次，普通脚本方法就可以作为回调。

注册后主动读取一次初始值。回调在帧派发时执行，只报告最终变化。如果在派发前两次写入又恢复到原值，就不会收到回调。回调中的写入可能触发下一次派发。订阅使用弱引用，结束监听或用另一个字段替换句柄前，请先取消订阅。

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

这个例子里的 `ApplyEffects()` 将当前值写入日志。可以把实际更新特效的代码放在这里，并在清理时调用 `StopListening()`。

## 与其他模组联动

等模组加载完后再调用 `Connect()`。可选联动可以用 `FindBoolean` 查找字段，无需硬依赖或指定加载顺序。用 `IsValid()` 判断是否显示控件，再用 `CanWrite()` 判断是否允许操作。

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

[脚本 API 入门](README.zh-Hans.md)
