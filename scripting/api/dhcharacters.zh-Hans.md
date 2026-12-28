# `DHCharacters` 和 `DHFluid` 角色

[English](dhcharacters.md)

用 `DHCharacters` 可以读取角色的体力和液体量，也可以设定游戏处理它们时遵循的规则。从加载器 `1.6.0` 起可用。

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

`Name` 是游戏内部使用的角色名，不区分大小写。使用示例时，请把 `"CharacterName"` 换成它。液体量的单位是毫升。

## 设定规则

| 函数 | 行为 |
| --- | --- |
| `SetFluidCapacity(Name, Ml)` | 设定角色的总容量，两处的量合并计算。名称留空时，适用于所有没有单独设定容量的角色。没有模组设定时容量为 `0`，负数按 `0` 处理。 |
| `SetFluidStorage(bEnabled)` | 决定游戏过程中是否会增加液体量。没有模组设定时为关闭。关闭后，已有的量会保留。 |
| `SetStaminaCostScale(Scale)` | 调整动作和饮料的体力消耗倍率。`1.0` 是游戏原本的消耗，`0.0` 表示不消耗，没有模组设定时就是 `0.0`。消耗会四舍五入到整数。负数会被忽略并写入日志。 |
| `ClearRules()` | 撤回你的模组设定过的所有规则。 |

规则在进程结束前一直有效，不会存档。客户端和模拟玩家服务器各有一份，所以设定液体规则的启动代码不要加 `[Side]`，让两端都执行。体力消耗只在客户端起作用。

Dollhouse 会分别保存每个模组的规则。两个模组设定同一条规则时，以启动器列表中排在前面的为准，与谁最后调用无关。容量按角色名逐个比较。Dollhouse 的内置模组也使用这些规则，它们排在所有已安装模组之后，所以你的设定优先。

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

## 读取数值

`GetFluid` 返回两处的液体量和总容量。`GetStamina` 会把结果写入你传入的两个变量。如果游戏不认识这个角色，它会返回 `false`，两个变量都为零。模拟玩家服务器只知道容量，其他数值在那里都是零。

```angelscript
void LogStamina()
{
    int Current = 0;
    int Maximum = 0;
    if (DHCharacters::GetStamina("CharacterName", Current, Maximum))
        DHUtil::Print("Character has " + Current + " of " + Maximum + " stamina");
}
```

## 修改存档数值

`AddFluid` 和 `ChangeStamina` 会改动游戏为玩家角色保存的数据。调用前要在 [`mod.json`](../../modding/mod-json.zh-Hans.md#权限) 里加上 `characters` 权限，否则脚本无法编译。其他函数不需要这个权限。

```json
{
  "minimumModLoaderVersion": "1.6.0",
  "permissions": ["characters"]
}
```

传入负数表示减少。结果会限制在零到容量或体力上限之间，碰到边界也算成功。即使 `SetFluidStorage` 处于关闭状态，`AddFluid` 也有效。`ChangeStamina` 使用你传入的准确数值，不受消耗倍率影响。

如果游戏不认识这个角色，两个函数都会返回 `false` 并在日志中写明原因。它们只能修改当前客户端玩家自己的角色，所以在模拟玩家服务器上也返回 `false`。

```angelscript
void RestoreStamina()
{
    if (DHCharacters::ChangeStamina("CharacterName", 1))
        DHUtil::ShowToast("Character recovered 1 stamina");
}
```

[脚本 API 入门](README.zh-Hans.md)
