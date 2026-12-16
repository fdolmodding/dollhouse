# Migrating a legacy mod to Dollhouse

[简体中文](migration-from-legacy.zh-Hans.md)

Use this guide for mods built for the legacy ModLoader that uses `mod.ini`, `Text.ini`, `//@hook`, and the `ModLoader::` API. Start with a separate copy of the mod. Read the original scripts and metadata first so you know what the port needs to preserve, including defaults, side effects, and assumptions about other mods.

## Convert the package

A Dollhouse mod has a [`mod.json`](mod-json.md) at its root and a default translation file in `Locales/`. Put AngelScript in `Script/` and Unreal PAKs in `Content/`. If the download wraps the mod in extra folders, find the folder that contains `mod.ini` and start there. When installed, the converted folder goes directly under `.dollhouse/mods/`.

| Legacy item | What to do in the Dollhouse copy |
| --- | --- |
| `mod.ini` metadata | Move the name, version, and optional author into `mod.json`. Normalize versions like `1.2` to `1.2.0`. Pick a stable lowercase ID such as `example.room-effects` and set the required `minimumModLoaderVersion` for the APIs you use. Move the description to `mod.description` in the locale file. |
| `[Settings]` | Declare typed fields in `config`. Read both the shipped INI and the getters in the script to understand what each setting means, including defaults, ranges, units, and any special values. A boolean stored as `1` becomes JSON `true`. Use `hotkey` for a supported single key. Add launcher labels and, where useful, descriptions. |
| `Requires` | Map each real prerequisite to the **ported mod’s manifest ID** and the versions you’ve checked for compatibility. If a prerequisite hasn’t been ported or its ID or version is unknown, report the gap. Folder names and display names don’t identify a dependency in Dollhouse. |
| `After` and `Incompatible` | Document the order or conflict for users. These keys have no direct manifest equivalent. Use `dependencies` only for mods the port actually needs to run. |
| `Publicize` | Omit it. Dollhouse handles access to game script members while compiling patches. Check that the members your port uses are accessible. |
| `Text.ini` | Split its language sections into `Locales/<tag>.json`. Keep the keys consistent with your scripts and retain placeholders such as `{KEY}`. |
| `.uplugin` | You can leave the legacy descriptor out of the Dollhouse copy. Check any PAK or script that uses a plugin-root path like `/ModName/...`. Mounting a PAK keeps its embedded mount point, and Dollhouse doesn’t register legacy plugin roots. If the old path is required, verify that the assets resolve through a supported path before marking the port ready. |

A legacy package might include a separate DLL, executable, or package manifest. Check whether the mod relies on it and call out any feature that still needs it. Dollhouse’s mod package loads PAKs and AngelScript.

### Example manifest and translations

Suppose the old package has this `mod.ini`, and its prerequisite has been ported as `example.shared-effects` at version `1.0.0`.

```ini
[Mod]
Name=Room Effects
Version=1.2
Author=Example
Requires=SharedEffects

[Settings]
ShowHints=1
Intensity=0.75
ToggleKey=F8
```

Here’s the resulting `mod.json`. In this example the port will use live settings, so it asks for mod loader `1.3.0`.

```json
{
  "manifestVersion": 1,
  "id": "example.room-effects",
  "name": "Room Effects",
  "version": "1.2.0",
  "author": "Example",
  "defaultLocale": "en",
  "minimumModLoaderVersion": "1.3.0",
  "dependencies": {
    "example.shared-effects": "1.0.0"
  },
  "config": [
    { "id": "show_hints", "type": "boolean", "default": true },
    { "id": "intensity", "type": "float", "default": 0.75 },
    { "id": "toggle_effects", "type": "hotkey", "default": "F8" }
  ]
}
```

Say its `Text.ini` has an English string and a Simplified Chinese translation.

```ini
[EN]
RoomEffects.Toast.Enabled=Room effects enabled.

[zh]
RoomEffects.Toast.Enabled=房间特效已开启。
```

Put the English text and required labels in `Locales/en.json`, which is the default catalog. An empty catalog is enough for a mod with no translations or config labels.

```json
{
  "mod.description": "Adjusts room effects.",
  "config.show_hints.label": "Show hints",
  "config.intensity.label": "Effect intensity",
  "config.toggle_effects.label": "Toggle effects",
  "RoomEffects.Toast.Enabled": "Room effects enabled."
}
```

Put the Simplified Chinese text in `Locales/zh-Hans.json`. Other catalogs can be partial. If the legacy scripts replace placeholders, keep that formatting step in the port after looking up the text.

```json
{
  "mod.description": "调整房间特效。",
  "config.show_hints.label": "显示提示",
  "config.intensity.label": "特效强度",
  "config.toggle_effects.label": "切换特效",
  "RoomEffects.Toast.Enabled": "房间特效已开启。"
}
```

Once the manifest, locale files, and script lookups are in place, omit `mod.ini` and `Text.ini` from the Dollhouse package. Use the launcher to set player preferences. If you’re testing a migration with someone’s existing settings, check which values they changed before treating their INI as the mod’s defaults.

## Read each hook before choosing a tag

Make a list of `//@hook` declarations and match each one to its handler and original stub. For every branch in the handler, trace whether it calls the original, how many times, what it passes, what it returns, and what happens before and after. Check what the hook is trying to change. A temporary field assignment or a flag shared between two hooks may have been the legacy loader’s way of reaching one particular instruction.

[Start with the scripting guide](../scripting/README.md) for patch classes, namespace functions, overload selectors, and `[Side]`. Then choose the narrowest tag that preserves the behavior you traced.

| What the hook needs to do | Tag to consider |
| --- | --- |
| Run some code first, then let the normal method run | [`Inject`, `at = "before"`](../scripting/inject.md#whole-method-injection). Use `Return(value)` or `Return()` if a branch must skip the rest of the call. |
| Run code after the method returns normally, without using its result | [`Inject`, `at = "after"`](../scripting/inject.md#whole-method-injection). If the before and after work is independent, use two handlers. |
| Change incoming value arguments, inspect an `&out` parameter or the result, call the original more than once, or keep state across the original call | [`Wrap`](../scripting/wrap.md). This is the direct port for a legacy wrapper. Use `Original(...)` wherever the old hook called its original stub. |
| Run code around a particular call or field access inside the method | [Inner `Inject`](../scripting/inject.md#injection-inside-a-method). Use `target` for a call, or `field` with `on = "read"` or `"write"` for field access. |
| Intercept one call to change several arguments, inspect or alter its result, skip it, or repeat it | [`WrapCall`](../scripting/wrap-call.md). The handler sees the called function’s parameters, and its `Original(...)` continues that call. |
| Adjust one argument to an inner call | [`ModifyArg`](../scripting/modify-arg.md). Choose the parameter with zero-based `arg`. Use `WrapCall` for `&out` or `&inout`. |
| Adjust a numeric literal used by the method | [`ModifyConstant`](../scripting/modify-constant.md). Check that the compiled method still contains the number with the expected type. |
| Adjust a value when a method reads or writes a field | [`ModifyField`](../scripting/modify-field.md). A read patch changes what that expression sees. A write patch changes what gets stored. Check other readers before replacing a set-and-restore pattern with one field patch. |
| Read or change a local at an injection site | [`Local`](../scripting/local.md) is available for offline tests. For a port that runs in the game, look for a call, field access, or whole-method patch that gives you the information you need. |
| Take over the entire method | [`Replace`](../scripting/replace.md), as a last resort. Check what you lose when the original stops running, including updates to the game method and other mods’ patches inside it. |

### Turn a before-only wrapper into an injection

Here the old hook either returned early or recorded an attempt and passed through to the original.

```angelscript
//@hook A_RoomEffects::PlayEffect = U_RoomEffectsHook::PlayEffect_Hook, U_RoomEffectsHook::PlayEffect_Original
UCLASS(Abstract)
class U_RoomEffectsHook : A_RoomEffects
{
    int PlayEffect_Hook(bool bEnabled)
    {
        if (!bEnabled)
            return 0;

        Attempts += 1;
        return PlayEffect_Original(bEnabled);
    }

    int PlayEffect_Original(bool bEnabled)
    {
        return 0;
    }
}
```

The equivalent before handler uses Dollhouse’s uppercase `Return(0)` to skip the call. A plain `return;` would only leave the handler, and the game method would still run.

```angelscript
[Patch("A_RoomEffects")]
class ExampleRoomEffectsPatch
{
    [Inject("PlayEffect", at = "before")]
    void BeforePlayEffect(bool bEnabled)
    {
        if (!bEnabled)
            Return(0);

        Attempts += 1;
    }
}
```

When writing the patch, remove the `//@hook` directive, the legacy hook class’s `UCLASS(Abstract)` and inheritance, and its original stub. Give the patch class and handler their own names. Keep the target name, including any `_Implementation` suffix, and carry over the method’s types, qualifiers, and reference directions. Use the full signature for overloads. For a global function, use `[Patch]` on a namespace of the same name. Ordinary classes and subsystems can keep their annotations. Patch handlers work with the original game object as `this`. Keep mod-owned state and new Unreal callbacks in ordinary script types.

### Look inside the method when the change belongs there

Suppose a legacy hook temporarily halves `Intensity`, runs `UpdateEffects()`, then restores it. If the only intended change is to the argument in `RenderEffect(Intensity)`, patch that argument directly.

```angelscript
[Patch("A_RoomEffects")]
class ExampleEffectStrength
{
    [ModifyArg("UpdateEffects", target = "RenderEffect", arg = 0)]
    float ScaleStrength(float Strength)
    {
        return Strength * 0.5f;
    }
}
```

Check the method body before making this change. If another call reads `Intensity`, or if the selected call only happens in a method that `UpdateEffects` calls indirectly, the two versions won’t behave the same. A short `target` name works for a call on the same class. Qualify a call on another class or namespace and use zero-based `index` if you want one occurrence. Leave `index` out to apply to all compatible matches. When a narrower patch depends on behavior you can’t confirm, keep the known wrapper and record what you still need to check.

### Check side and order

If a legacy hook only customizes the client, use `[Side("client")]`. Use `[Side("server")]` for the Simulated players server. Where both paths do work, keep the relevant conditions or split the handlers. Keep checks such as `HasAuthority()` where they belong in the logic. They describe the object’s network role.

For script wrappers, the old loader put a later-loaded mod on the outside. Dollhouse puts the earlier mod on the outside. If two legacy hooks relied on that order, place the old outer wrapper higher in the **Mods** list. PAKs still follow last-mounted-wins, so check asset overrides separately and call out any order that can’t satisfy both. Within one mod, check script path and declaration order when multiple handlers target the same method.

## Replace legacy loader API calls

Review calls as well as legacy types carried in fields or function signatures. The [Dollhouse script API](../scripting/api/README.md) lists the signatures and minimum loader versions.

| Legacy API | Dollhouse API or migration path |
| --- | --- |
| `ModLoader::Print`, `PrintOnce` | [`DHUtil::Print`, `DHUtil::PrintOnce`](../scripting/api/dhutil.md). Logs are tagged with the calling mod’s ID. Keep useful diagnostics and use a stable key for a message that should appear once. |
| `LoadSettings`, `FModLoaderSettings`, `GetBool`, `GetInt`, `GetFloat`, `GetString` | [`DHConfig::Get()`](../scripting/api/dhconfig.md) returns `DHConfigValues` for the calling mod. Use `GetBoolean`, `GetInt`, `GetFloat`, or `GetString` with each new field ID. The manifest supplies defaults. Refresh cached values through `Subscribe` and `Unsubscribe` on loader `1.3.0` or newer. |
| `GetKey`, `GetKeySetting`, `IsKeyDown`, `WasKeyPressed` | [`DHInput::GetKey`, `IsDown`, `WasPressed`](../scripting/api/dhinput.md). For a configured key, use `DHConfig::Get().GetHotkey(...)`. Use `GetKeyDisplayName` for labels. An unbound shortcut stays unbound. |
| `GetText(key, fallback)` | [`DHLocale::GetText(key)`](../scripting/api/dhlocale.md). Put the old fallback text in the default catalog. Use `GetGameKey` for a game field that expects a translation key, such as `DT_HotKey.LanKey`. |
| `IsModLoaded` | [`DHModLoader::IsModLoaded`](../scripting/api/dhmodloader.md) takes the other mod’s **manifest ID**. Query once mods have loaded so rejected scripts are accounted for. |
| `CreatePanel`, `AddLabel`, `MakeLabel`, `UModLoaderPanel` | For a short message, use [`DHUtil::ShowToast`](../scripting/api/dhutil.md), with a custom duration if needed. A persistent panel with controls needs the game’s widget APIs and its own cleanup. |
| `LoadJson`, `SaveJson` | Use [`DHState`](../scripting/api/dhstate.md) for shared values that only need to last for the current session. Keep saved player options in `DHConfig`. For progress or mod data that must survive a restart, review persistence separately and report any gap. |
| `UModLoaderEvents::OnWorldReady` | There’s no equivalent loader event. Find out what needs to be ready, then use an appropriate game or subsystem callback and check its timing across map changes. |

For the example package, read and cache the shortcut at startup, and update the cached key when settings change. Call `CheckRoomEffectsShortcut` from the client tick with that key. A short press is only reported for one frame.

```angelscript
FKey ReadRoomEffectsShortcut()
{
    return DHConfig::Get().GetHotkey("toggle_effects");
}

void CheckRoomEffectsShortcut(FKey Key)
{
    if (DHInput::WasPressed(Key) && DHConfig::Get().GetBoolean("show_hints"))
        DHUtil::ShowToast(DHLocale::GetText("RoomEffects.Toast.Enabled"));
}
```

The legacy loader and Dollhouse can read input through different paths. Check shortcuts in the title screen, menus, and gameplay wherever the mod uses them. Preserve deliberate checks for left and right modifier keys and the difference between holding a key and pressing it once.

## Check the port before handing it off

- Check that every legacy hook is accounted for. Compare each branch’s original calls, arguments, result, side effects, and client or server behavior. Note any hook that needs a different design.
- Search the converted package for stale INI lookups, `//@hook` directives, original stubs, `ModLoader::` calls, and legacy settings, UI, or event types. Explain anything that still needs attention.
- Verify the manifest IDs and dependency versions, required locale keys, shortcuts after rebinding, and settings changes during play. Check asset paths and mod order together when scripts and PAKs both change game behavior.
- Record the chosen tags and any differences or blockers. Useful handoff details include unsupported APIs, custom asset roots, dependencies that still need ports, duplicate classes from bundled copies, and checks that still need to happen in the game.

[Modding introduction](README.md) · [Good habits for Dollhouse mods](good-mod-practices.md)
