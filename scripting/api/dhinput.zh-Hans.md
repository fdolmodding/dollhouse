# `DHInput` 输入查询

[English](dhinput.md)

如果模组需要快捷键或按键提示，可以用 `DHInput` 找到按键、检测按下的时机，并获取适合显示给玩家的名字。查找按键和检测输入从加载器 `1.1.0` 起可用，显示名称是在 `1.2.0` 加入的。

```angelscript
FKey DHInput::GetKey(const FString& Name);
FString DHInput::GetKeyDisplayName(FKey Key);
bool DHInput::IsDown(FKey Key);
bool DHInput::WasPressed(FKey Key);
```

| 函数 | 行为 |
| --- | --- |
| `GetKey(Name)` | 接收 Unreal 按键名称，例如 `"F8"`、`"PageUp"`、`"LeftControl"` 或 `"MiddleMouseButton"`。未知名称会得到无效按键。 |
| `GetKeyDisplayName(Key)` | 返回启动器风格的标签，例如 `Page Up`、`Left Ctrl` 或 `Num 0`。有效按键若没有显示标签，则使用引擎名称。未绑定或无效按键返回空字符串。 |
| `IsDown(Key)` | 按键持续按下时返回 `true`。 |
| `WasPressed(Key)` | 在按键刚按下的那一帧返回 `true`。读取不会消耗该次按键事件。 |

这两个查询都读取编号为 `0` 的玩家控制器，所以能否检测到按键取决于游戏把输入交给了谁。控制器不存在或无效、按键无效或未绑定、脚本在模拟玩家服务器上运行时，两个查询都返回 `false`。

```angelscript
void TickModInput()
{
    FKey Key = DHConfig::Get().GetHotkey("toggle_effects");
    if (DHInput::WasPressed(Key))
        DHUtil::ShowToast("Effects hotkey pressed");
}
```

想让玩家自己设置快捷键，可以在 `mod.json` 里添加名为 `toggle_effects` 的 `hotkey` 字段，再在客户端每帧调用一次 `TickModInput()`。如果快捷键是固定的，直接用 `DHInput::GetKey("F8")` 取按键即可。

[脚本 API 入门](README.zh-Hans.md)
