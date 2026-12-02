# `DHUtil`

[简体中文](dhutil.zh-Hans.md)

Use `DHUtil` when you want to leave yourself a note in the log or show the player a quick message. It’s available from mod loader `1.1.0`, and you can choose how long a toast stays on screen starting with `1.2.0`.

```angelscript
void DHUtil::Print(const FString& Message);
void DHUtil::PrintOnce(const FString& Key, const FString& Message);
void DHUtil::ShowToast(const FString& Message, float Seconds = 8.0);
```

| Function | Behavior |
| --- | --- |
| `Print(Message)` | Writes your message with the mod’s ID in front. Look in `runtime.log` on the client or `server-runtime.log` on the Simulated players server. |
| `PrintOnce(Key, Message)` | Handy for code that runs often. The first call for a key logs its message, and later calls with the same key are skipped for that mod and process, even if the message changes. |
| `ShowToast(Message, Seconds)` | Shows a message at the top of the screen for eight seconds by default and replaces any existing toast in that UI. Durations of zero or less skip the toast. Toasts only appear on the client. |

Pass the text you want the player to see. If you’ve translated it, fetch it with [`DHLocale::GetText`](dhlocale.md) first.

```angelscript
void ReportEffectsEnabled()
{
    DHUtil::PrintOnce("effects-enabled", "Room effects have been enabled");
    DHUtil::ShowToast("Effects enabled", 2.5);
}
```

[Script API introduction](README.md)
