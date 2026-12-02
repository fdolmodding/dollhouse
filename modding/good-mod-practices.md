# Good habits for Dollhouse mods

[简体中文](good-mod-practices.zh-Hans.md)

A small change is easier to share with other mods and easier to keep working after a game update. The examples below use an arcade and a room-effects mod to show where to patch, when to do work, and how to respect the player’s choices. Adapt the game class names and callback wiring to your mod.

## Keep patches as narrow as you can

Start with the behavior you want to change. If you only need to do something around a method, use [`Inject`](../scripting/inject.md). If you need to adjust a result, use [`Wrap`](../scripting/wrap.md) and call `Original(...)` once. When your change belongs to a particular call inside the method, tags such as [`ModifyArg`](../scripting/modify-arg.md) let you target that spot.

Say you want to cap the price of an arcade ticket order at 12. Here’s the game method in this example.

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

Let the original calculate the price and count the request, then apply the cap in your wrapper.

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

For four tickets, the inner method still computes 16 and increments `PriceChecks`, and the wrapper returns 12. Any other wrappers inside yours get a chance to run. A wrapper outside yours can still adjust your returned value, so if two mods change pricing, try both orders in the **Mods** tab.

Save [`Replace`](../scripting/replace.md) for cases where the whole method really needs to go. It discards the original body, including side effects like the counter, and stops patches aimed inside that body from running. If two mods replace the same method, only the earlier one wins. Copying the entire original body into a replacement is costly to maintain too. It can miss a fix or a new check added by a later game update.

## Keep per-frame work small

A tick is a good place to check whether a key was just pressed, because [`DHInput::WasPressed`](../scripting/api/dhinput.md) only reports the press during that frame. The work that follows can wait until there’s actually something to do. Here the idle path checks one cached key and returns. The mod looks up text and creates a toast only when the player presses the shortcut.

```angelscript
void TickInput()
{
    if (!DHInput::WasPressed(ToggleKey))
        return;

    bEffectsEnabled = !bEffectsEnabled;
    ShowEffectsStatus(bEffectsEnabled);
}
```

Add `TickInput()` to the options subsystem shown below and call it once per client tick. The subsystem refreshes `ToggleKey` when settings change, and `ShowEffectsStatus()` handles the toast. If you’re patching a tick method for input, scope that handler with `[Side("client")]`. The Simulated players server has no local input.

For a widget that shows room state, update it when the room changes or when a relevant value changes. Keep asset lookups, object scans, widget creation, and logging off the idle tick path. If you need to refresh something periodically and it can wait, give it a timer at the pace it actually needs. Keep the key check on the tick so a short press still gets noticed.

## Translate what the player sees

Put your toasts, hints, button labels, and other player-facing text in your locale files. Write a complete message for each state so translators can use the phrasing and word order that fit their language. Keep IDs, field names, and text keys stable across languages.

For an English default locale, put this in `Locales/en.json`. The two `config.*` entries label the launcher options used in this guide.

```json
{
  "config.toggle_effects.label": "Toggle effects",
  "config.volume.label": "Effects volume",
  "effects.enabled": "Room effects are on.",
  "effects.disabled": "Room effects are off."
}
```

Then add the matching entries to `Locales/zh-Hans.json`.

```json
{
  "config.toggle_effects.label": "切换特效",
  "config.volume.label": "特效音量",
  "effects.enabled": "房间特效已开启。",
  "effects.disabled": "房间特效已关闭。"
}
```

When you show a toast, ask [`DHLocale::GetText`](../scripting/api/dhlocale.md) for the finished line. If a translation is missing from the selected language, the loader can still use the default text.

```angelscript
void ShowEffectsStatus(bool bEnabled)
{
    FString Key = bEnabled ? "effects.enabled" : "effects.disabled";
    DHUtil::ShowToast(DHLocale::GetText(Key));
}
```

For a game field that expects a translation key, such as `DT_HotKey.LanKey`, use [`DHLocale::GetGameKey`](../scripting/api/dhlocale.md) with your own key from the default catalog. When you need to display a shortcut, get the label from `DHInput::GetKeyDisplayName` so it reflects the key the player actually chose.

## Apply settings while the game is running

If a player changes the volume or rebinds a key, the next effect or press should use the new choice. Read the initial settings once and call the same update function when the launcher saves a change. That keeps the work in one place and lets your tick use values that are already ready.

Add these properties to your [`mod.json`](mod-json.md) alongside the required metadata. Live subscriptions need mod loader 1.3.0 or newer.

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

In your mod, let the input handler read the refreshed `ToggleKey` and let the next effect use `Gain`. If an effect is already playing, update its gain in `ApplyOptions()` too, so the change reaches what the player is hearing. A player can clear the binding. `GetHotkey` then returns an invalid key and `WasPressed` returns `false`. Let the shortcut stay unbound.

`Subscribe` waits for a change, which is why `Initialize()` calls `ApplyOptions()` first. Call `StopListening()` when your code deactivates the listener. If you handle settings on both the client and the Simulated players server, each side should apply what it receives on its own frame. See [`DHConfig`](../scripting/api/dhconfig.md) for callback requirements.

## Use the loader API for shared responsibilities

Use the [Dollhouse script API](../scripting/api/README.md) for what it already handles. `DHConfig` resolves defaults and saved settings, `DHInput` uses the game’s input state, and `DHUtil` tags log lines with your mod ID. These helpers give players one place to manage their choices and give you fewer things to maintain in each mod.

For example, suppose your room-effects mod can skip its lighting feature when a separate lighting mod is active. Ask the loader using that mod’s manifest ID once the mods have finished loading, or when your room setup runs. Use the return value to decide whether to apply your own lighting. The rest of your effects can still run.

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

The log line explains why the mod skipped lighting. `PrintOnce` keeps it from repeating at every room change. Use `Print` for events where each occurrence matters, and include enough context to trace what happened. If another mod is required for yours to work at all, declare it in [`dependencies`](mod-json.md#dependencies) so the launcher can check its version and load order before startup.

[Modding introduction](README.md)
