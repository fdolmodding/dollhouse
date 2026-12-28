# `DHPlayers` and `DHPlayer`

[简体中文](dhplayers.zh-Hans.md)

If your mod needs to know who is in the room, `DHPlayers` gives you the list. It can also hide another player on the local player’s screen. You’ll need mod loader `1.6.0` or newer.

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

| Function | Behavior |
| --- | --- |
| `GetPlayers()` | Returns everyone in the room, on the client and on the Simulated players server. Players who don’t have an ID yet are left out. |
| `GetLocal()` | Returns the player of this client. Outside a room and on the Simulated players server, the result isn’t `IsValid()`. |
| `SetHidden(PlayerId, bHidden)` | Hides or shows another player for the local player only. Returns `true` if the player is now in the state you asked for, even if nothing had to change. |
| `IsHidden(PlayerId)` | Returns whether the local player has hidden that player. |
| `GetHidden()` | Returns the IDs of all hidden players, which can include players who have left. |

`SetHidden` returns `false` for the local player, outside a room, and on the Simulated players server. The game reacts to the change before the call returns. The hidden list lasts as long as the room does.

## Working with a player

A `DHPlayer` is a snapshot from the moment you asked, so call `GetPlayers()` again when you need a current list. `Id` is the number the game’s own functions use, and it’s what you pass to `SetHidden`. `GetState()` looks up the game’s `APlayerDataBase` object for that player each time you call it. Check the result with `IsValid`, since it’s empty once the player has left.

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

[Script API introduction](README.md)
