# `DHConfigManager` 所有模组的配置

[English](dhconfigmanager.md)

如果你在做设置菜单，可以用 `DHConfigManager` 显示和修改所有已加载模组的选项。从加载器 `1.6.0` 起可用。只处理自己模组的选项时，用不需要权限的 [`DHConfig`](dhconfig.zh-Hans.md) 就够了。

```angelscript
TArray<DHConfigOwner> DHConfigManager::GetOwners();
void DHConfigManager::Subscribe(UObject Listener, const FName& Callback);
void DHConfigManager::Unsubscribe(UObject Listener, const FName& Callback);
```

## 申请权限

在 [`mod.json`](../../modding/mod-json.zh-Hans.md#权限) 里加上 `configManager` 权限。缺少它时，用到 `DHConfigManager` 或相关类型的脚本无法编译。玩家允许之前，模组会保持关闭。

```json
{
  "minimumModLoaderVersion": "1.6.0",
  "permissions": ["configManager"]
}
```

## 列出选项

`GetOwners()` 按启动器中的顺序返回有配置字段的已加载模组。每个模组的字段按清单中的顺序排列。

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
    // 每种类型的读取和写入函数见下文。
}

struct DHConfigChoice
{
    FString Id;
    FString Label;
}
```

- `Label`、`Description` 和选项标签来自该模组的翻译文件，使用游戏当前的语言。玩家切换语言后，请重新调用 `GetOwners()`。模组没有提供描述时，`Description` 为空。
- `Choices` 按显示顺序列出 `select` 或 `multiselect` 字段的选项。
- 数值字段同时有 `min` 和 `max` 时，`HasRange` 为 `true`。只有其中一个时为 `false`，但写入时仍会检查那个限制。
- `IsModified()` 表示当前值是否与默认值不同，`Reset()` 恢复默认值。

## 读取和修改字段

先看 `Type`，再选用对应的一组函数。它们与 [`DHConfigValues`](dhconfig.zh-Hans.md) 的读写函数用法相同，只是不用传字段 ID。

| `EDHConfigType` | 读取函数 | 写入函数 | 值类型 |
| --- | --- | --- | --- |
| `Boolean` | `GetBoolean()` | `SetBoolean(Value)` | `bool` |
| `Int` | `GetInt()` | `SetInt(Value)` | `int` |
| `Float` | `GetFloat()` | `SetFloat(Value)` | `float64` |
| `String` | `GetString()` | `SetString(Value)` | `FString` |
| `Selection` | `GetSelection()` | `SetSelection(ChoiceId)` | `FString` |
| `Selections` | `GetSelections()` | `SetSelections(ChoiceIds)` | `TArray<FString>` |
| `Hotkey` | `GetHotkey()` | `SetHotkey(Key)` | `FKey` |

读取函数总会返回当前值，所以只要那一行还显示着，就可以一直保留对应的 `DHConfigField`。值不符合要求时，写入函数返回 `false`，不作任何改动。写入成功后立即生效，并会保存下来供启动器读取。选项所属的模组会通过自己的 `DHConfig` 订阅收到通知。

## 让菜单保持最新

任何模组的选项发生变化时，不管来自脚本还是启动器，`Subscribe` 注册的回调都会执行。写入被拒绝时也会执行，方便菜单恢复显示真实的值。回调的要求与 [`DHConfig::Subscribe`](dhconfig.zh-Hans.md#响应实时变更) 相同，取消订阅时向 `Unsubscribe` 传入相同的参数。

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

这个例子会把所有与默认值不同的选项写入日志。做实际菜单时，在 `Refresh()` 里更新各行即可。

[脚本 API 入门](README.zh-Hans.md)
