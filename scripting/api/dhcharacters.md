# `DHCharacters` and `DHFluid`

[简体中文](dhcharacters.zh-Hans.md)

Use `DHCharacters` to read a character’s stamina and fluid levels, or to set the rules the game follows for them. It’s available from mod loader `1.6.0`.

```angelscript
void DHCharacters::SetFluidCapacity(const FString& Name, int Ml);
void DHCharacters::SetFluidStorage(bool bEnabled);
void DHCharacters::SetStaminaCostScale(float64 Scale);
void DHCharacters::ClearRules();

DHFluid DHCharacters::GetFluid(const FString& Name);
bool DHCharacters::GetStamina(const FString& Name, int& Current, int& Maximum);

bool DHCharacters::AddFluid(const FString& Name, int Womb, int Stomach);
bool DHCharacters::ChangeStamina(const FString& Name, int Amount);

struct DHFluid
{
    int Womb;
    int Stomach;
    int Capacity;
}
```

`Name` is the game’s own name for the character. Replace `"CharacterName"` in the examples with it. Upper and lower case don’t matter. Fluid amounts are in milliliters.

## Setting rules

| Function | Behavior |
| --- | --- |
| `SetFluidCapacity(Name, Ml)` | Sets how much a character can hold, counting both stored amounts together. An empty name covers every character without a capacity of their own. The capacity is `0` if no mod sets one, and negative amounts count as `0`. |
| `SetFluidStorage(bEnabled)` | Chooses whether gameplay adds to the stored amount. It’s off if no mod sets it. Turning it off keeps what is already stored. |
| `SetStaminaCostScale(Scale)` | Scales the stamina cost of actions and drinks. `1.0` is the game’s own cost and `0.0` makes them free, which is what you get if no mod sets it. Costs are rounded to the nearest whole number. Negative scales are ignored and logged. |
| `ClearRules()` | Takes back every rule your mod has set. |

Rules last until the process ends and aren’t saved. The client and the Simulated players server each have their own, so set fluid rules on both by leaving `[Side]` off your startup code. The stamina cost only matters on the client.

Dollhouse keeps the rules of each mod separately. If two mods set the same one, the mod that is earlier in the launcher list wins, whichever called last. Capacities are compared name by name. Dollhouse’s built-in mods use these rules too and come after all installed mods, so yours take priority.

```angelscript
class U_RoomEffectsRules : UScriptWorldSubsystem
{
    UFUNCTION(BlueprintOverride)
    void Initialize()
    {
        DHCharacters::SetFluidCapacity("", 1000);
        DHCharacters::SetFluidCapacity("CharacterName", 2500);
        DHCharacters::SetFluidStorage(true);
        DHCharacters::SetStaminaCostScale(0.5);
    }
}
```

## Reading values

`GetFluid` returns both stored amounts and the capacity. `GetStamina` fills in the two variables you pass and returns `false`, with both set to zero, for a character the game doesn’t know. The Simulated players server only knows capacities, so the other values are zero there.

```angelscript
void LogStamina()
{
    int Current = 0;
    int Maximum = 0;
    if (DHCharacters::GetStamina("CharacterName", Current, Maximum))
        DHUtil::Print("Character has " + Current + " of " + Maximum + " stamina");
}
```

## Changing saved values

`AddFluid` and `ChangeStamina` change what the game saves for the player’s characters. Add the `characters` permission to [`mod.json`](../../modding/mod-json.md#permissions) before you call them, or your scripts won’t compile. The other functions don’t need it.

```json
{
  "minimumModLoaderVersion": "1.6.0",
  "permissions": ["characters"]
}
```

Pass a negative amount to take some away. Results stay between zero and the capacity or maximum stamina, and reaching a limit still counts as success. `AddFluid` works even while `SetFluidStorage` is off. `ChangeStamina` uses the exact amount you pass, without the cost scale.

Both functions return `false` and log the reason if the game doesn’t know the character. They only change characters of the player running the client, so they also return `false` on the Simulated players server.

```angelscript
void RestoreStamina()
{
    if (DHCharacters::ChangeStamina("CharacterName", 1))
        DHUtil::ShowToast("Character recovered 1 stamina");
}
```

[Script API introduction](README.md)
