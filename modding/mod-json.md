# The `mod.json` manifest

[简体中文](mod-json.zh-Hans.md)

Dollhouse reads `mod.json` to find out what your mod is called, what it needs, and which options to show players. Put it at the top of your mod folder as a UTF-8 JSON object. The loader checks for duplicate keys, unknown fields, and invalid values. The manifest and each locale file can be up to 1 MiB.

## A minimal example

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

This manifest uses `en` as its default language, so include `Locales/en.json` alongside it. An empty object (`{}`) is enough when the mod has no config labels to translate.

## Manifest fields

| Field | Required | Format |
| --- | --- | --- |
| `manifestVersion` | Yes | Integer `1`. Identifies the manifest format. |
| `id` | Yes | Stable ID in the form `author.mod-name`, at most 64 ASCII characters. Each part uses lowercase letters, digits, and single hyphens between characters. |
| `name` | Yes | One nonempty display line, up to 200 UTF-8 bytes. The same name appears in every language. |
| `version` | Yes | The mod release as a SemVer string, such as `"1.1.0"`. |
| `defaultLocale` | Yes | Tag for the required `Locales/<tag>.json` catalog, such as `"en"`, `"pt-BR"`, or `"zh-Hans"`. |
| `author` | No | One nonempty credit line, up to 200 UTF-8 bytes. |
| `minimumModLoaderVersion` | Yes | The oldest mod loader version that provides the features your mod uses, as a SemVer string. |
| `dependencies` | No | Object mapping required mod IDs to version constraints. Defaults to an empty object. |
| `config` | No | Array of launcher configuration fields in display order. Defaults to an empty array. |
| `state` | No | Object mapping state IDs to typed session values. Use mod loader `1.4.0` or newer. [State fields and access rules](../scripting/api/dhstate.md) |
| `permissions` | No | Array of permissions the player has to allow before the mod loads. Defaults to an empty array. Use mod loader `1.6.0` or newer. [Permissions](#permissions) |

Pick an `id` you can keep across releases, even if you rename the folder or change the display name. If two installed packages share an ID, Dollhouse rejects both.

For `minimumModLoaderVersion`, use the loader’s version number, which is separate from the Dollhouse build stamp. For example, a mod that uses live config subscriptions needs `"1.3.0"` or newer. If the installed loader is too old, the launcher shows both versions and blocks the mod before it mounts PAKs or compiles scripts. If you’re updating an older manifest, rename `modLoaderVersion` to `minimumModLoaderVersion`, or add the new field if you previously left it out.

## Dependencies

If your mod needs another one, list its ID in `dependencies` along with an exact version such as `"1.0.1"` or a range such as `">=1.0.1 <2.0.0"`. You can use `=`, `>`, `>=`, `<`, and `<=`. Separate comparisons with spaces and make sure they all hold for the installed version.

The required mod also needs to be valid, enabled, and earlier in the launcher list. Missing dependencies, incompatible versions, or cycles keep the affected mods from loading. If a required mod’s scripts fail to compile, scripts that depend on it are skipped for that launch.

## Permissions

Some API functions reach beyond your own mod, so the player has to agree first. List what you need in `permissions` and set `minimumModLoaderVersion` to `"1.6.0"` or higher, as in `"permissions": ["characters"]`.

| Permission | Allows |
| --- | --- |
| `configManager` | Reading and changing the options of every mod with [`DHConfigManager`](../scripting/api/dhconfigmanager.md). |
| `characters` | Changing the saved stamina and stored fluid of the player’s characters with [`DHCharacters::AddFluid` and `ChangeStamina`](../scripting/api/dhcharacters.md#changing-saved-values). |

The launcher asks about new permissions when the player opens the **Mods** tab. Until everything you list is allowed, none of the mod loads, including its PAKs, and neither do mods that depend on it. If the player denies the request, the mod is turned off and the launcher asks again when they turn it back on. Players can also revoke permissions in the mod’s details.

An unknown permission makes the manifest invalid. A script that uses one of these APIs without its permission won’t compile. If an update asks for another permission, the mod waits for a new answer, so ask only for what you use.

## Configuration

To give players options in the launcher, add them to `config` in the order you want them to appear. Each entry has an `id`, `type`, and `default`. Give each field a unique ID, and give each option in a `select` or `multiselect` field a unique ID within that field. IDs start with an ASCII letter or digit and can also contain underscores and hyphens, up to 64 characters total. Keeping those IDs stable preserves saved choices and translation keys.

| Type | Default value | Additional fields |
| --- | --- | --- |
| `int` | A signed 32-bit JSON integer | Optional inclusive integer `min` and `max`. |
| `float` | A JSON number | Optional inclusive numeric `min` and `max`. |
| `string` | A JSON string, including `""` | |
| `boolean` | `true` or `false` | |
| `select` | One of the option IDs | Required nonempty `options` array of IDs in display order. |
| `multiselect` | An array of distinct option IDs. `[]` selects nothing. | Required nonempty `options` array of IDs in display order. Requires mod loader `1.5.0` or newer. |
| `hotkey` | A supported single key ID such as `"F8"` or `"Enter"`, or `null` for unbound | |

Choose numeric defaults within the bounds you set. A hotkey takes a single key, so a chord like `"Ctrl+F8"` won’t work.

The launcher saves players’ choices in `.dollhouse/launcher.json`. From mod loader `1.1.0` onward, your script can read those choices and defaults with [`DHConfig`](../scripting/api/dhconfig.md). If your mod should react to changes while the game is open, use `1.3.0` or newer. To change options from your script, use `1.6.0` or newer.

### Example with optional fields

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

The example needs a compatible `example.shared` package. Leave out `dependencies` if your mod can run on its own.

## Locale catalogs

Name each locale file after its language tag, such as `en`, `pt-BR` or `zh-Hans-CN`. Use text keys with nonblank strings, and give every config field and every option in a `select` or `multiselect` field a label in your default file. Descriptions are optional. You can translate only some entries at first. If a key is missing, Dollhouse checks less specific tags and then the default file.

If your script displays its own text, give it a key like `ui.effects_enabled` in the default locale file. Read it with [`DHLocale`](../scripting/api/dhlocale.md) on mod loader `1.2.0` or newer.

| Key | Required in the default catalog |
| --- | --- |
| `mod.description` | No |
| `config.<field>.label` | Yes |
| `config.<field>.description` | No |
| `config.<field>.options.<option>.label` | Yes, for each `select` or `multiselect` option |

Here’s the English locale file for the example above.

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

[Modding introduction](README.md)
