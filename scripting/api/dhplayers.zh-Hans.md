# `DHPlayers` 和 `DHPlayer` 玩家

[English](dhplayers.md)

想知道房间里有哪些人，可以用 `DHPlayers` 取得玩家列表。它还能在本地玩家的画面里隐藏其他玩家。需要加载器 `1.6.0` 或更新版本。

```angelscript
TArray<DHPlayer> DHPlayers::GetPlayers();
DHPlayer DHPlayers::GetLocal();
bool DHPlayers::SetHidden(int PlayerId, bool bHidden);
bool DHPlayers::IsHidden(int PlayerId);
TArray<int> DHPlayers::GetHidden();

struct DHPlayer
{
    int Id;
    FString Name;
    bool bLocal;

    bool IsValid() const;
    AActor GetState() const;
}
```

| 函数 | 行为 |
| --- | --- |
| `GetPlayers()` | 返回房间里的所有玩家，客户端和模拟玩家服务器都能用。还没有分配 ID 的玩家不会列出。 |
| `GetLocal()` | 返回当前客户端的玩家。不在房间里或在模拟玩家服务器上时，返回值的 `IsValid()` 为 `false`。 |
| `SetHidden(PlayerId, bHidden)` | 隐藏或显示另一名玩家，只影响本地玩家。玩家已处于你要求的状态时返回 `true`，即使这次没有任何改动。 |
| `IsHidden(PlayerId)` | 返回本地玩家是否隐藏了该玩家。 |
| `GetHidden()` | 返回所有被隐藏玩家的 ID，其中可能包括已经离开的玩家。 |

对本地玩家自己、在房间外或在模拟玩家服务器上调用 `SetHidden` 时，会返回 `false`。游戏会在函数返回前就对改动作出反应。隐藏列表随房间一起结束。

## 使用玩家数据

`DHPlayer` 是调用那一刻的快照，需要最新列表时请再调用一次 `GetPlayers()`。`Id` 就是游戏自己的函数使用的编号，也是要传给 `SetHidden` 的值。每次调用 `GetState()` 都会重新查找该玩家在游戏里的 `APlayerDataBase` 对象。玩家离开后结果为空，使用前先用 `IsValid` 检查。

```angelscript
void LogPlayers()
{
    TArray<DHPlayer> Players = DHPlayers::GetPlayers();
    for (int Index = 0; Index < Players.Num(); ++Index)
        DHUtil::Print(Players[Index].Name + (Players[Index].bLocal ? " (you)" : ""));
}

void ToggleHidden(int PlayerId)
{
    if (!DHPlayers::SetHidden(PlayerId, !DHPlayers::IsHidden(PlayerId)))
        DHUtil::Print("That player can't be hidden");
}
```

[脚本 API 入门](README.zh-Hans.md)
