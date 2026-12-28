# `mod.json` 清单

[English](mod-json.md)

Dollhouse 会从 `mod.json` 里读取模组的名字、依赖，以及要在启动器里显示的设置。把它放在模组根目录，写成 UTF-8 编码的 JSON 对象。加载器会检查重复的键、未知字段和无效值。清单和每份翻译文件最多 1 MiB。

## 最小示例

```json
{
  "manifestVersion": 1,
  "id": "example.room-effects",
  "name": "Room Effects",
  "version": "1.0.0",
  "defaultLocale": "en",
  "minimumModLoaderVersion": "1.0.0"
}
```

这个清单把 `en` 设为默认语言，所以还要附上 `Locales/en.json`。如果没有配置标签需要翻译，文件里写一个空对象（`{}`）就够了。

## 清单字段

| 字段 | 是否必填 | 格式 |
| --- | --- | --- |
| `manifestVersion` | 是 | 整数 `1`，表示清单格式版本。 |
| `id` | 是 | 形如 `author.mod-name` 的稳定 ID，最多 64 个 ASCII 字符。每部分可用小写字母、数字和位于字符之间的单个连字符。 |
| `name` | 是 | 一行非空显示名称，最多 200 个 UTF-8 字节。在所有语言中显示相同的名称。 |
| `version` | 是 | 模组的语义化版本字符串，例如 `"1.1.0"`。 |
| `defaultLocale` | 是 | 必需的 `Locales/<tag>.json` 翻译文件的语言标签，例如 `"en"`、`"pt-BR"` 或 `"zh-Hans"`。 |
| `author` | 否 | 一行非空署名，最多 200 个 UTF-8 字节。 |
| `minimumModLoaderVersion` | 是 | 能提供模组所用功能的最低加载器版本，使用语义化版本字符串。 |
| `dependencies` | 否 | 将必需模组的 ID 映射到版本约束的对象。默认为空对象。 |
| `config` | 否 | 按显示顺序排列的启动器配置字段数组。默认为空数组。 |
| `state` | 否 | 将状态 ID 映射到带类型的会话值的对象。需要加载器 `1.4.0` 或更新版本。[状态字段与访问权限](../scripting/api/dhstate.zh-Hans.md) |
| `permissions` | 否 | 模组加载前需要玩家允许的权限数组。默认为空数组。需要加载器 `1.6.0` 或更新版本。[权限说明](#权限) |

给模组选一个以后能一直用的 `id`。改目录名或显示名称时，可以继续用原来的 ID。如果有两个已安装的模组用了同一个 ID，Dollhouse 会拒绝加载这两个模组。

`minimumModLoaderVersion` 填的是加载器自己的版本号，与 Dollhouse 的构建时间戳分开。例如，订阅配置变更的模组需要 `"1.3.0"` 或更新版本。如果已安装的加载器太旧，启动器会显示当前版本和所需版本，并在挂载 PAK 或编译脚本前阻止模组加载。更新旧清单时，请把 `modLoaderVersion` 改名为 `minimumModLoaderVersion`。如果以前省略了这一项，现在需要补上。

## 依赖

如果模组需要另一个模组才能运行，就在 `dependencies` 里填它的 ID，再写上精确版本，例如 `"1.0.1"`，或版本范围，例如 `">=1.0.1 <2.0.0"`。可以用 `=`、`>`、`>=`、`<` 和 `<=` 比较版本。多个比较式之间用空格隔开，安装的版本要满足其中每一项。

依赖项还必须有效、已启用，并且排在启动器列表中你的模组之前。缺少依赖、版本不兼容或出现循环依赖时，受影响的模组不会加载。如果依赖项的脚本编译失败，本次启动也会跳过依赖它的脚本。

## 权限

有些 API 的影响超出你自己的模组，需要玩家先同意。把用到的权限列在 `permissions` 里，例如 `"permissions": ["characters"]`，并将 `minimumModLoaderVersion` 设为 `"1.6.0"` 或更高版本。

| 权限 | 允许的操作 |
| --- | --- |
| `configManager` | 用 [`DHConfigManager`](../scripting/api/dhconfigmanager.zh-Hans.md) 读取和修改所有模组的选项。 |
| `characters` | 用 [`DHCharacters::AddFluid` 和 `ChangeStamina`](../scripting/api/dhcharacters.zh-Hans.md#修改存档数值) 修改玩家角色存档中的体力和体内液体。 |

玩家打开**模组**选项卡时，启动器会询问新的权限。在你列出的权限全部获得允许之前，整个模组都不会加载，包括它的 PAK，依赖它的模组也不会加载。如果玩家拒绝，模组会被关闭，等玩家重新启用时再询问。玩家也可以在模组详情里撤销权限。

填写未知的权限会让清单无效。脚本用到这些 API 却没有申请对应权限时，无法编译。如果更新后多要了一项权限，模组会等玩家重新答复，所以只申请真正用到的权限。

## 配置

想在启动器里给玩家提供选项，就按显示顺序把它们加到 `config` 里。每个条目包含 `id`、`type` 和 `default`。给每个字段取一个独一无二的 ID，`select` 和 `multiselect` 的每个选项也要在该字段内有自己的 ID。ID 以 ASCII 字母或数字开头，也可以包含下划线和连字符，最长 64 个字符。保留原有 ID，保存的选项和翻译键就能继续使用。

| 类型 | 默认值 | 额外字段 |
| --- | --- | --- |
| `int` | JSON 中的有符号 32 位整数 | 可选的整数上限 `max` 和下限 `min`，包含边界。 |
| `float` | JSON 数值 | 可选的数值上限 `max` 和下限 `min`，包含边界。 |
| `string` | JSON 字符串，可以是 `""` | |
| `boolean` | `true` 或 `false` | |
| `select` | 某个选项 ID | 必填的非空 `options` 数组，按显示顺序列出 ID。 |
| `multiselect` | 由不同选项 ID 组成的数组，`[]` 表示一项也没选 | 必填的非空 `options` 数组，按显示顺序列出 ID。需要加载器 `1.5.0` 或更新版本。 |
| `hotkey` | 受支持的单个按键 ID，例如 `"F8"` 或 `"Enter"`。用 `null` 表示未绑定 | |

数值的默认值要在你设定的范围内。快捷键只能填一个键，像 `"Ctrl+F8"` 这样的组合键用不了。

启动器把玩家的设置保存在 `.dollhouse/launcher.json`。从加载器 `1.1.0` 起，脚本可以用 [`DHConfig`](../scripting/api/dhconfig.zh-Hans.md) 读取玩家的选择或默认值。如果希望游戏运行时也能响应设置变化，需要 `1.3.0` 或更新版本。要在脚本里修改选项，需要 `1.6.0` 或更新版本。

### 含可选字段的示例

```json
{
  "manifestVersion": 1,
  "id": "example.room-effects",
  "name": "Room Effects",
  "version": "1.1.0",
  "author": "Example",
  "defaultLocale": "en",
  "minimumModLoaderVersion": "1.5.0",
  "dependencies": {
    "example.shared": ">=1.0.1 <2.0.0"
  },
  "config": [
    { "id": "volume", "type": "int", "default": 3, "min": 0, "max": 5 },
    { "id": "intensity", "type": "float", "default": 0.75, "min": 0, "max": 1 },
    { "id": "show_notifications", "type": "boolean", "default": true },
    { "id": "room_label", "type": "string", "default": "" },
    { "id": "quality", "type": "select", "default": "high", "options": ["low", "high"] },
    { "id": "effects", "type": "multiselect", "default": ["rain"], "options": ["rain", "fog"] },
    { "id": "toggle_effects", "type": "hotkey", "default": null }
  ]
}
```

这个示例需要兼容版本的 `example.shared`。如果模组能独立运行，可以把 `dependencies` 省掉。

## 翻译文件

用语言标签给翻译文件命名，例如 `en`、`pt-BR` 或 `zh-Hans-CN`。用文本键对应非空白字符串，并在默认文件中为每个配置字段以及 `select` 和 `multiselect` 的每个选项提供标签。描述可以省略。其他语言也可以先翻译一部分。Dollhouse 找不到某个键时，会继续查找更宽泛的语言标签，最后查默认翻译文件。

如果脚本也要显示文字，可以在默认翻译文件中加一个 `ui.effects_enabled` 之类的键，再用 [`DHLocale`](../scripting/api/dhlocale.zh-Hans.md) 读取。这个功能从加载器 `1.2.0` 起可用。

| 键 | 在默认翻译文件中是否必填 |
| --- | --- |
| `mod.description` | 否 |
| `config.<field>.label` | 是 |
| `config.<field>.description` | 否 |
| `config.<field>.options.<option>.label` | 每个选择项都必填 |

下面是上面这个模组的英文翻译文件 `Locales/en.json`。

```json
{
  "mod.description": "Room effects for Arcade.",
  "config.volume.label": "Volume",
  "config.intensity.label": "Intensity",
  "config.show_notifications.label": "Show notifications",
  "config.room_label.label": "Room label",
  "config.quality.label": "Quality",
  "config.quality.options.low.label": "Low",
  "config.quality.options.high.label": "High",
  "config.effects.label": "Weather effects",
  "config.effects.options.rain.label": "Rain",
  "config.effects.options.fog.label": "Fog",
  "config.toggle_effects.label": "Toggle effects"
}
```

[模组入门](README.zh-Hans.md)
