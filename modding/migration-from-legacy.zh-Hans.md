# 将旧版模组迁移到 Dollhouse

[English](migration-from-legacy.md)

这篇指南适用于为旧版 ModLoader 制作的模组，也就是使用 `mod.ini`、`Text.ini`、`//@hook` 和 `ModLoader::` API 的模组。先单独复制一份模组，再阅读原来的脚本和元数据。弄清楚有哪些默认值、哪些操作会产生副作用，以及模组对其他模组有哪些依赖，再动手改。

## 转换模组目录

Dollhouse 模组的根目录需要一份 [`mod.json`](mod-json.zh-Hans.md)，`Locales/` 里需要有所选默认语言的翻译文件。AngelScript 放进 `Script/`，Unreal PAK 放进 `Content/`。如果下载包外面还套着几层目录，就从包含 `mod.ini` 的目录开始转换。安装时，把转换后的目录直接放在 `.dollhouse/mods/` 下。

| 旧版项目 | 在 Dollhouse 版本中怎么处理 |
| --- | --- |
| `mod.ini` 元数据 | 把名称、版本和可选的作者移到 `mod.json`。像 `1.2` 这样的版本要写成 `1.2.0`。选一个稳定的小写 ID，例如 `example.room-effects`，再根据所用 API 填上必填的 `minimumModLoaderVersion`。把模组描述放到翻译文件的 `mod.description`。 |
| `[Settings]` | 在 `config` 中声明带类型的字段。结合原包里的 INI 和脚本里的读取代码，确认每项设置的默认值、范围、单位和特殊值。用 `1` 表示的布尔值要转换成 JSON 的 `true`。受支持的单键用 `hotkey`。给启动器里的每个字段添加标签，有需要时再加描述。 |
| `Requires` | 将每个必需模组对应到**它迁移后的清单 ID**，并填写已确认兼容的版本。如果依赖还没迁移，或暂时不知道它的 ID 或版本，就记录下来。Dollhouse 用清单 ID 查找依赖，目录名和显示名称都不能代替它。 |
| `After` 和 `Incompatible` | 把需要的加载顺序或冲突告诉用户。清单里没有直接对应的字段。`dependencies` 只用于缺了就无法运行的模组。 |
| `Publicize` | 可以省掉。Dollhouse 编译补丁时会处理游戏脚本成员的访问权限，仍需确认移植后的代码能访问它用到的成员。 |
| `Text.ini` | 按语言拆成 `Locales/<tag>.json`。翻译键要与脚本里的查找一致，`{KEY}` 等占位符也要保留。 |
| `.uplugin` | 可以从 Dollhouse 版本中省掉旧版描述文件。如果 PAK 或脚本用到了 `/ModName/...` 这样的插件根路径，要单独确认。挂载 PAK 会沿用它内置的挂载点，但 Dollhouse 不会注册旧版的插件根路径。若功能依赖原路径，要确认资源能通过受支持的路径找到，再交付移植版。 |

旧包有时还会附带 DLL、可执行文件或另一份打包清单。先确认模组是否依赖它们，再记录仍需要它们的功能。Dollhouse 的模组包加载的是 PAK 和 AngelScript。

### 清单与翻译示例

假设旧包有下面这份 `mod.ini`，它依赖的模组已经迁移，清单 ID 是 `example.shared-effects`，兼容版本是 `1.0.0`。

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

迁移后可以这样写 `mod.json`。这个例子会使用实时设置，所以要求加载器 `1.3.0`。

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

假设 `Text.ini` 里有一条英文消息和对应的简体中文译文。

```ini
[EN]
RoomEffects.Toast.Enabled=Room effects enabled.

[zh]
RoomEffects.Toast.Enabled=房间特效已开启。
```

把英文消息和必需的标签放入默认翻译文件 `Locales/en.json`。没有文字或配置标签需要翻译的模组，提供一份空的默认翻译文件就够了。

```json
{
  "mod.description": "Adjusts room effects.",
  "config.show_hints.label": "Show hints",
  "config.intensity.label": "Effect intensity",
  "config.toggle_effects.label": "Toggle effects",
  "RoomEffects.Toast.Enabled": "Room effects enabled."
}
```

把简体中文译文放进 `Locales/zh-Hans.json`。其他语言的文件可以只翻译一部分。旧脚本如果会替换占位符，迁移后也要在查到译文后做相同的格式处理。

```json
{
  "mod.description": "调整房间特效。",
  "config.show_hints.label": "显示提示",
  "config.intensity.label": "特效强度",
  "config.toggle_effects.label": "切换特效",
  "RoomEffects.Toast.Enabled": "房间特效已开启。"
}
```

清单、翻译和脚本里的读取代码都改完后，Dollhouse 包里就可以省掉 `mod.ini` 和 `Text.ini`。玩家自己的偏好在启动器中设置。如果用某位玩家的现有设置来测试迁移，先确认哪些值是后来改过的，再决定模组的默认值。

## 先弄清每个 hook 的目的，再选标签

列出所有 `//@hook` 声明，找到对应的处理函数和指向原方法的占位函数。逐个分支追踪它是否调用原方法、调用几次、传入什么、返回什么，以及调用前后还做了哪些事。特别留意 hook 真正想改变的地方。临时改字段，或两个 hook 之间传一个标志，有时只是旧加载器用来影响某条内部指令的办法。

[脚本补丁入门](../scripting/README.zh-Hans.md)介绍了补丁类、命名空间函数、重载和 `[Side]` 的写法。看清行为后，再选能保留它的最小改动。

| 原来的 hook 要做什么 | 可以用什么标签 |
| --- | --- |
| 先做点事，再照常运行方法 | [`Inject`，`at = "before"`](../scripting/inject.zh-Hans.md#整方法注入)。某个分支需要跳过剩余调用时，用 `Return(value)` 或 `Return()`。 |
| 方法正常返回后做点事，不用读取结果 | [`Inject`，`at = "after"`](../scripting/inject.zh-Hans.md#整方法注入)。前后的操作互不依赖时，可以拆成两个处理函数。 |
| 改传入的值参数、读 `&out` 或返回值、多次调用原方法、跨调用保留状态 | [`Wrap`](../scripting/wrap.zh-Hans.md)。这是旧包装 hook 最直接的迁移方式。原来调用占位函数的地方改用 `Original(...)`。 |
| 在方法里某次调用或字段访问的前后执行代码 | [内部 `Inject`](../scripting/inject.zh-Hans.md#方法内部注入)。调用用 `target`，字段访问用 `field`，再通过 `on = "read"` 或 `"write"` 指定读写。 |
| 接管某次调用，修改多个参数、读取或调整结果、跳过调用或重复调用 | [`WrapCall`](../scripting/wrap-call.zh-Hans.md)。处理函数取得的是被调用函数的参数，`Original(...)` 会继续那一次调用。 |
| 只调整内部调用的一个参数 | [`ModifyArg`](../scripting/modify-arg.zh-Hans.md)。用从零开始的 `arg` 选参数。遇到 `&out` 或 `&inout` 时，用 `WrapCall`。 |
| 调整方法用到的某个数值常量 | [`ModifyConstant`](../scripting/modify-constant.zh-Hans.md)。先确认编译后仍有该数值，且类型符合预期。 |
| 调整方法读到或写入的字段值 | [`ModifyField`](../scripting/modify-field.zh-Hans.md)。读补丁改变表达式拿到的值，写补丁改变最终存下的值。用它替换「先改字段、调用后恢复」的写法前，先看看还有没有其他代码在读该字段。 |
| 在注入位置读取或修改局部变量 | [`Local`](../scripting/local.zh-Hans.md) 可用于离线测试。要在游戏中运行时，可以找能提供所需信息的调用、字段访问或整方法补丁。 |
| 接管整个方法 | 最后才考虑 [`Replace`](../scripting/replace.zh-Hans.md)。先确认原方法不再运行后会失去哪些行为，包括游戏后续更新，以及其他模组打在原方法内部的补丁。 |

### 把只做前置工作的包装改成注入

这个旧 hook 有两条路径：直接返回，或者记录一次尝试，然后调用原方法。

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

改成前置处理函数后，用大写的 `Return(0)` 跳过剩余调用。小写的 `return;` 只会退出处理函数，游戏方法仍会执行。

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

写补丁时，去掉 `//@hook`、旧 hook 类的 `UCLASS(Abstract)` 和继承声明，以及原方法的占位函数。给补丁类和处理函数取自己的名字，保留目标名称（包括任何 `_Implementation` 后缀），并沿用原方法的类型、限定符和引用方向。遇到重载时写完整签名。要修补全局函数，就在同名的命名空间上写 `[Patch]`。普通类和子系统可以继续保留原有注解。处理函数里的 `this` 仍是游戏对象，模组自己的状态和新增的 Unreal 回调可以放在普通脚本类型里。

### 改动在方法里面，就先看看内部能不能直接改

假设旧 hook 先把 `Intensity` 减半，再调用 `UpdateEffects()`，结束后恢复原值。如果真正要改的只是 `RenderEffect(Intensity)` 的参数，可以直接修补那一个参数。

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

动手前先看看方法体。如果另一个调用也读了 `Intensity`，或者选中的调用只出现在 `UpdateEffects` 间接调用的别的方法里，两种写法的行为就会不同。同一类的调用可以直接写名称，其他类或命名空间里的调用要写限定名称。只想选中一处时，用从零开始的 `index`。省略时会应用到所有兼容的匹配位置。暂时无法确认更窄的补丁能否保留原行为时，先保留已经理解的包装逻辑，并记下还要核对的地方。

### 检查运行端和加载顺序

旧 hook 只改客户端时，可以用 `[Side("client")]`。模拟玩家服务器用 `[Side("server")]`。如果两端各有工作要做，就保留相应的判断，或拆成两个处理函数。`HasAuthority()` 之类的判断应留在逻辑里，它检查的是对象的网络角色。

旧加载器会把后加载的包装放在外层，Dollhouse 则把排在前面的包装放在外层。如果两个旧 hook 依赖这一顺序，就把原先位于外层的模组放到**模组**列表更靠上的位置。PAK 仍由最后挂载的资源覆盖前面的资源，所以脚本顺序和资源覆盖都要检查。如果同一个顺序无法兼顾两者，应在交付说明中写清楚。同一个模组里有多个处理函数指向同一方法时，也要检查脚本路径和声明顺序。

## 替换旧版加载器的 API

除了函数调用，也要检查字段和函数签名里是否还用了旧版类型。函数签名和最低版本见 [Dollhouse 脚本 API](../scripting/api/README.zh-Hans.md)。

| 旧版 API | Dollhouse 写法或迁移方式 |
| --- | --- |
| `ModLoader::Print`、`PrintOnce` | [`DHUtil::Print`、`DHUtil::PrintOnce`](../scripting/api/dhutil.zh-Hans.md)。日志会标上调用方的模组 ID。保留有用的诊断，需要只记一次的消息就给它用一个稳定的键。 |
| `LoadSettings`、`FModLoaderSettings`、`GetBool`、`GetInt`、`GetFloat`、`GetString` | [`DHConfig::Get()`](../scripting/api/dhconfig.zh-Hans.md) 返回调用方模组的 `DHConfigValues`。用新的字段 ID 调用 `GetBoolean`、`GetInt`、`GetFloat` 或 `GetString`。默认值由清单提供。加载器 `1.3.0` 起可通过 `Subscribe` 和 `Unsubscribe` 管理变更订阅，及时更新缓存值。 |
| `GetKey`、`GetKeySetting`、`IsKeyDown`、`WasKeyPressed` | [`DHInput::GetKey`、`IsDown`、`WasPressed`](../scripting/api/dhinput.zh-Hans.md)。配置里的按键用 `DHConfig::Get().GetHotkey(...)`，按键名称用 `GetKeyDisplayName`。玩家清除绑定后，让快捷键保持未绑定。 |
| `GetText(key, fallback)` | [`DHLocale::GetText(key)`](../scripting/api/dhlocale.zh-Hans.md)。把旧代码的回退文字放到默认翻译文件。像 `DT_HotKey.LanKey` 这样的游戏字段需要翻译键，就用 `GetGameKey`。 |
| `IsModLoaded` | [`DHModLoader::IsModLoaded`](../scripting/api/dhmodloader.zh-Hans.md) 接收对方的**清单 ID**。等模组加载完再查，这样脚本被拒绝的模组也会反映在结果里。 |
| `CreatePanel`、`AddLabel`、`MakeLabel`、`UModLoaderPanel` | 短时提示用 [`DHUtil::ShowToast`](../scripting/api/dhutil.zh-Hans.md)，需要时可指定时长。长期显示、带交互控件的面板需要用游戏自己的控件 API，并处理清理。 |
| `LoadJson`、`SaveJson` | 只需在当前会话内保留的共享值可以用 [`DHState`](../scripting/api/dhstate.zh-Hans.md)。需要保存的玩家选项用 `DHConfig`。游玩进度或重启后仍需保留的模组数据，要另行检查持久化需求，并记录缺口。 |
| `UModLoaderEvents::OnWorldReady` | 加载器没有对应的事件。先弄清楚代码在等什么准备好，再找合适的游戏或子系统回调，并检查换地图时的执行时机。 |

这个例子会在启动时读取并缓存快捷键，设置变化后再刷新。客户端每帧用缓存的按键调用 `CheckRoomEffectsShortcut`，因为刚按下的状态只在那一帧可见。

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

旧加载器和 Dollhouse 的输入来源可能不同。如果模组在标题界面、菜单和游玩中都用到了快捷键，就分别检查。原本有意区分左右修饰键，或区分按住和按一下的逻辑，也要保留。

## 交付前检查

- 确认每个旧 hook 都有交代。逐分支对照原方法调用、参数、返回值、副作用，以及客户端和服务器上的行为。需要重新设计的 hook 也要记下来。
- 在迁移后的包里查找旧的 INI 读取、`//@hook`、原方法占位函数、`ModLoader::` 调用，以及旧的设置、界面和事件类型。还有待处理的地方应说明原因。
- 检查清单 ID、依赖版本、必需的翻译键、重新绑定后的快捷键，以及游戏运行中调整的设置。脚本和 PAK 都会改变游戏行为时，要一起检查资源路径和模组顺序。
- 记录各 hook 选了什么标签，有哪些行为变化或阻碍。交付说明可以列出尚不支持的 API、自定义资源根路径、仍需迁移的依赖、打包副本导致的重复类，以及还要在游戏中验证的项目。

[模组入门](README.zh-Hans.md) · [编写 Dollhouse 模组的好习惯](good-mod-practices.zh-Hans.md)
