# `DHInput`

[简体中文](dhinput.zh-Hans.md)

If your mod needs a shortcut or a button prompt, `DHInput` can find the key, tell you when it’s pressed, and give you a label to show the player. Key lookups and input checks are available from mod loader `1.1.0`. Display names came in `1.2.0`.

```angelscript
FKey DHInput::GetKey(const FString& Name);
FString DHInput::GetKeyDisplayName(FKey Key);
bool DHInput::IsDown(FKey Key);
bool DHInput::WasPressed(FKey Key);
```

| Function | Behavior |
| --- | --- |
| `GetKey(Name)` | Takes an Unreal key name such as `"F8"`, `"PageUp"`, `"LeftControl"`, or `"MiddleMouseButton"`. An unknown name produces an invalid key. |
| `GetKeyDisplayName(Key)` | Returns a launcher-style label such as `Page Up`, `Left Ctrl`, or `Num 0`. Valid keys without a display label use their engine name. Unbound or invalid keys return empty text. |
| `IsDown(Key)` | Returns `true` while the key is held. |
| `WasPressed(Key)` | Returns `true` during the frame when the key went down. Reads do not consume the press. |

The checks read input from player controller `0`, so whether they see a key depends on where the game sends its input. Both return `false` if the controller is missing or invalid, the key is invalid or unbound, or the script is on the Simulated players server.

```angelscript
void TickModInput()
{
    FKey Key = DHConfig::Get().GetHotkey("toggle_effects");
    if (DHInput::WasPressed(Key))
        DHUtil::ShowToast("Effects hotkey pressed");
}
```

To try this with a configurable key, add a `hotkey` field called `toggle_effects` to `mod.json`, then call `TickModInput()` once per client tick. For a fixed shortcut, you can get the key directly with `DHInput::GetKey("F8")`.

[Script API introduction](README.md)
