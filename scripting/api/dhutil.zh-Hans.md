# `DHUtil` 日志与短时提示

[English](dhutil.md)

想在日志里留条消息，或者在游戏里简单提醒一下玩家，都可以用 `DHUtil`。它从加载器 `1.1.0` 起可用，到 `1.2.0` 就可以自己指定提示停留多久。

```angelscript
void DHUtil::Print(const FString& Message);
void DHUtil::PrintOnce(const FString& Key, const FString& Message);
void DHUtil::ShowToast(const FString& Message, float Seconds = 8.0);
```

| 函数 | 行为 |
| --- | --- |
| `Print(Message)` | 把模组 ID 和消息一起写入日志。客户端看 `runtime.log`，模拟玩家服务器看 `server-runtime.log`。 |
| `PrintOnce(Key, Message)` | 适合经常运行的代码。同一个模组在同一个进程里，每个键只记第一次，之后即使消息变了也不会重复写入。 |
| `ShowToast(Message, Seconds)` | 在画面顶部显示提示，替换该界面里已有的提示。默认停留八秒，时长为零或负数时会跳过。提示只在客户端显示。 |

直接传入你想让玩家看到的文字即可。有译文时，可以先用 [`DHLocale::GetText`](dhlocale.zh-Hans.md) 取出文字。

```angelscript
void ReportEffectsEnabled()
{
    DHUtil::PrintOnce("effects-enabled", "Room effects have been enabled");
    DHUtil::ShowToast("Effects enabled", 2.5);
}
```

[脚本 API 入门](README.zh-Hans.md)
