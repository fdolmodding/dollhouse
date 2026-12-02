# 编写 Dollhouse 模组的好习惯

[English](good-mod-practices.md)

改动越小，越容易和其他模组一起用，游戏更新后也更好维护。下面用街机和房间特效举例，看看补丁该打在哪儿、哪些代码值得每帧运行，以及怎么让玩家的设置真正生效。使用这些写法时，请换成你自己的游戏类和回调。

## 只改需要改的地方

先想清楚你要改变什么。如果只需在方法前后做点事，可以用 [`Inject`](../scripting/inject.zh-Hans.md)。如果要调整返回值，可以用 [`Wrap`](../scripting/wrap.zh-Hans.md)，并调用一次 `Original(...)`。如果改动只涉及方法里的一次调用，可以用 [`ModifyArg`](../scripting/modify-arg.zh-Hans.md) 之类的标签，直接选中那一处。

假设你想把街机票的一次购买总价封顶到 12。这个例子里的游戏方法是这样写的。

```angelscript
class A_Arcade : AActor
{
    int PriceChecks = 0;

    int TicketPrice(int Quantity)
    {
        PriceChecks += 1;
        return Quantity * 4;
    }
}
```

先让原方法算出价格、记录这次查询，再在包装函数里加上限。

```angelscript
[Patch("A_Arcade")]
class ExampleTicketPriceCap
{
    [Wrap("TicketPrice")]
    int CapTicketPrice(int Quantity)
    {
        int Total = Original(Quantity);
        return Total > 12 ? 12 : Total;
    }
}
```

买四张票时，内层方法仍会算出 16，并把 `PriceChecks` 加一，包装函数最后返回 12。位于你内层的其他包装也有机会运行。位于你外层的包装仍然可以调整你的返回值，所以两个模组都改价格时，可以在**模组**选项卡交换顺序试试。

只有确实需要换掉整个方法时，才考虑 [`Replace`](../scripting/replace.zh-Hans.md)。原来的方法体会被丢掉，像计数器这样的副作用也会一起消失，指向原方法内部的补丁也不会执行。两个模组都替换同一个方法时，只有排在前面的生效。把原方法整段抄进替换体也难维护，游戏更新后的修复和新增检查都得自己同步。

## 每帧只做必须做的事

[`DHInput::WasPressed`](../scripting/api/dhinput.zh-Hans.md) 只在刚按下按键的那一帧返回真，所以适合在每帧回调里检查。至于按下之后的操作，可以等真的有输入再做。下面的例子平时只查一个缓存的按键就返回，玩家按下快捷键时才查译文和创建提示。

```angelscript
void TickInput()
{
    if (!DHInput::WasPressed(ToggleKey))
        return;

    bEffectsEnabled = !bEffectsEnabled;
    ShowEffectsStatus(bEffectsEnabled);
}
```

把 `TickInput()` 加到下面的配置子系统里，并在客户端每帧调用一次。设置变了，子系统会更新 `ToggleKey`，而提示由 `ShowEffectsStatus()` 显示。如果通过给游戏的每帧方法打补丁来读取输入，就给处理函数加上 `[Side("client")]`。模拟玩家服务器没有本地输入。

例如，显示房间状态的控件，可以在切换房间或相关值发生变化时更新。平时的每帧回调里，尽量省掉资源查找、对象扫描、创建控件和写日志。如果某项刷新可以晚一点做，就按实际需要的频率设定计时器。按键检查依然放在每帧回调里，这样短按也能检测到。

## 玩家看到的文字都可以翻译

把提示、说明、按钮名称等玩家能看到的文字放进翻译文件。每种状态都写成一句完整的消息，让译者能按自己的语言调整语序和说法。各语言版本共用同一套 ID、字段名和文本键。

以英语为默认语言时，可以把下面的内容放进 `Locales/en.json`。两条 `config.*` 分别对应本文用到的启动器选项。

```json
{
  "config.toggle_effects.label": "Toggle effects",
  "config.volume.label": "Effects volume",
  "effects.enabled": "Room effects are on.",
  "effects.disabled": "Room effects are off."
}
```

再在 `Locales/zh-Hans.json` 中加入对应的简体中文译文。

```json
{
  "config.toggle_effects.label": "切换特效",
  "config.volume.label": "特效音量",
  "effects.enabled": "房间特效已开启。",
  "effects.disabled": "房间特效已关闭。"
}
```

显示短时提示时，用 [`DHLocale::GetText`](../scripting/api/dhlocale.zh-Hans.md) 取出整句话。如果所选语言缺少某一条，加载器仍然可以用默认译文。

```angelscript
void ShowEffectsStatus(bool bEnabled)
{
    FString Key = bEnabled ? "effects.enabled" : "effects.disabled";
    DHUtil::ShowToast(DHLocale::GetText(Key));
}
```

有些游戏字段接收的是翻译键，例如 `DT_HotKey.LanKey`。这时用 [`DHLocale::GetGameKey`](../scripting/api/dhlocale.zh-Hans.md)，传入自己在默认翻译文件中定义的键。要显示快捷键时，可以用 `DHInput::GetKeyDisplayName` 取名称，让提示与玩家实际绑定的按键一致。

## 游戏运行时也要应用新设置

玩家调了音量或重新绑定按键后，下次播放特效或按快捷键时就该用新设置。启动时先读一次，之后每当启动器保存变更，就调用同一个更新函数。这样更新逻辑只写一份，每帧回调也能直接用准备好的值。

在 [`mod.json`](mod-json.zh-Hans.md) 的必填信息之外加入下面两项。实时订阅需要模组加载器 1.3.0 或更新版本。

```json
{
  "minimumModLoaderVersion": "1.3.0",
  "config": [
    { "id": "volume", "type": "int", "default": 3, "min": 0, "max": 5 },
    { "id": "toggle_effects", "type": "hotkey", "default": "F8" }
  ]
}
```

```angelscript
class U_ExampleEffectsOptions : UScriptGameInstanceSubsystem
{
    float Gain;
    FKey ToggleKey;
    bool bEffectsEnabled = true;

    UFUNCTION(BlueprintOverride)
    void Initialize()
    {
        ApplyOptions();
        DHConfig::Subscribe(this, n"ApplyOptions");
    }

    UFUNCTION()
    void ApplyOptions()
    {
        DHConfigValues Config = DHConfig::Get();
        Gain = float(Config.GetInt("volume")) / 5.0;
        ToggleKey = Config.GetHotkey("toggle_effects");
    }

    void StopListening()
    {
        DHConfig::Unsubscribe(this, n"ApplyOptions");
    }
}
```

让输入处理代码读取更新后的 `ToggleKey`，让下一个特效使用 `Gain`。如果已经有特效在播放，也可以在 `ApplyOptions()` 里更新它的音量，让玩家马上听到变化。玩家可以清除绑定，这时 `GetHotkey` 会返回无效按键，`WasPressed` 会返回 `false`，让快捷键保持未绑定即可。

`Subscribe` 要等设置变化才会触发，所以 `Initialize()` 先主动调用一次 `ApplyOptions()`。代码停用监听对象时，调用 `StopListening()`。如果客户端和模拟玩家服务器都使用这个设置，各自收到变化后在自己的帧中应用即可。回调的具体要求见 [`DHConfig`](../scripting/api/dhconfig.zh-Hans.md)。

## 用好加载器已经提供的 API

[Dollhouse 脚本 API](../scripting/api/README.zh-Hans.md) 已经处理了一些常见工作。`DHConfig` 会根据默认值和玩家保存的设置得出当前配置，`DHInput` 读取游戏里的输入状态，`DHUtil` 会给日志加上你的模组 ID。玩家可以在同一个地方管理设置，你也少写一些需要维护的代码。

比如，房间特效模组可以在另一个灯光模组已经生效时，跳过自己的灯光功能。等模组加载完成，或执行房间初始化时，用对方清单里的 ID 查询状态，再根据返回值决定要不要应用自己的灯光。其他特效照常运行。

```angelscript
bool ShouldApplyLocalLighting()
{
    if (DHModLoader::IsModLoaded("example.room-lighting"))
    {
        DHUtil::PrintOnce("lighting-provider", "Using example.room-lighting for lighting.");
        return false;
    }

    return true;
}
```

这条日志解释了为什么跳过灯光。`PrintOnce` 让它不用每次换房间都写一遍。对于每次发生都值得记录的事件，可以用 `Print`，并写清当时的情况。如果缺了某个模组就完全无法运行，请在 [`dependencies`](mod-json.zh-Hans.md#依赖) 里声明它，这样启动器会在启动前检查版本和加载顺序。

[模组入门](README.zh-Hans.md)
