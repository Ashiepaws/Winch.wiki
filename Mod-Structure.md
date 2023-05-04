# Overview
With Winch, each mod has it's own folder within the `Mods` folder in the root directory of the game. This folder is where you can put all the content of your mod and have Winch load it into the game automatically when it starts.

# mod_meta.json
Each mod requires a file named `mod_meta.json` which defines some metadata for the mod and allows Winch to know what exactly it has to load and do on startup. It's a basic JSON file which can/must have the following attributes:

| Key | Value | Required? | 
|-|-|:-:|
| ModAssembly     | The name of the .dll file in your mod's folder which should be loaded. | ✔️ |
| Entrypoint      | The name of the method in your Mod Assembly which should be called when the game starts. Format: `<Namespace>.<Class>/<Method>` (Must be a `public static void`) | ❌
| Version         | A version number for your mod in the format `[(alpha \| beta)-](Major).(Minor)`. Recommended. | ❌
| MinWinchVersion | A version number defining the minimum required version of Winch for the mod to load. Same format as `Version` field. | ✔️
| Dependencies    | A string array of mod names which your mod depends on. Minimum versions can be defined using `<ModName>@<MinimumVersion>`.| ❌
| DefaultConfig   | A JSON object representing the default contents of your mod's config file. If undefined, no config file will be generated.| ❌



***



# Assets
Winch features a multitude of automated asset loading mechanisms. All assets which should be loaded by Winch must be placed in a subfolder of an `Assets` folder within the mod's folder depending on the type of asset.
### Example:
```
DREDGE/
└── Mods/
    └── ExampleMod/
        ├── mod_meta.json
        ├── ExampleMod.dll
        └── Assets/
            ├── Items/
            │   ├── General/
            │   │   └── examplemod.item1.json
            │   └── Fish/
            │   │   └── examplemod.fish1.json
            ├── Localization/
            │   └── en.json
            └── Textures/
                └── examplemod.item1.png
```



***



## Localized Strings
DREDGE uses Unity Localization in order to display text in various languages. Winch supports loading custom localized strings using a `Localization` Asset subfolder. You can put JSON files with the name format `<LocaleCode>.json` in this folder and they will be loaded and assigned to the corresponding Locale automatically. The following locales are available (as of DREDGE v1.0.4):

| Locale Code | Language              |
|:-----------:|-----------------------|
| `en`        | English               |
| `fr`        | French                |
| `it`        | Italian               |
| `de`        | German                |
| `es`        | Spanish               |
| `ru`        | Russian               |
| `zh-Hans`   | Chinese (Simplified)  |
| `zh-Hant`   | Chinese (Traditional) |
| `ja-JP`     | Japanese              |
| `ko-KR`     | Korean                |
| `pt-BR`     | Portuguese (Brazil)   |

The content of the localization JSON file is simply a mapping of string identifiers to their corresponding content. Take the following example from the `DisasterButton` Example Mod:

```json
/** en.json **/
{
  "notification.disaster-button": "A sudden chill runs down your spine."
}
```

This registers the string identifier `notification.disaster-button` and it's corresponding English translation.

**Note:** Localized String Identifiers have to be globally unique. It's a good idea to have your mod's name be part of it to avoid conflicts with other mods.



***



## Textures
Image files can be put in a `Textures` Asset subfolder to be loaded automatically by Winch and made available as `Texture2D` or `Sprite` objects. Conversion of images to textures is done by the [`ImageConversion.LoadImage()` method available in Unity](https://docs.unity3d.com/ScriptReference/ImageConversion.LoadImage.html). For compatibility with file formats, refer to the original Unity documentation.

In code, the converted `Texture2D` or `Sprite` objects can be accessed using `TextureUtil.GetTexture()` and `TextureUtil.GetSprite()` respectively. The `key` parameter must be equal to the texture filename without the file extension. For example, an image file named `examplemod.exampletexture.png` would be accessible via the key `"examplemod.exampletexture"`.

**Note:** Texture keys must be globally unique. It's a good idea to have your mod's name be part of it to avoid conflicts with other mods.



***



## Items
Winch can load custom items from an `Items` Asset subfolder automatically when the game starts. The items defined here will be loaded into the `ItemManager` game class. Each different type of item must be placed in a different subfolder of the `Items` folder. The following types are supported:

| Subfolder Name | Item Type |
|-|-|
| `General` | General Items such as Trinkets and Quest Items |
| `Fish`    | Items representing catchable fish              |
*Will add all other item types to this list once fully tested.*

Depending on the type of item, various attributes can be set. Refer to the following lists for more information.

### All Item Attributes

| Attribute | Description | Default Value |
|-|-|-|
| `itemNameKey`                  | ID of the Localized String containing the name of the item.                               | None      |
| `itemDescriptionKey`           | ID of the Localized String containing the description of the item.                        | None      |
| `itemInsaneTitleKey`           | ID of the Localized String containing the name of the item when sanity is low.            | None      |
| `itemInsaneDescriptionKey`     | ID of the Localized String containing the description of the item when sanity is low.     | None      |
| `itemType`                     | Defines the type of item. Refer to below for a list of accepted values.                   | `GENERAL` |
| `itemSubtype`                  | Defines the type of item more specifically. Refer to below for a list of accepted values. | `GENERAL` |
| `tooltipTextColor`             | Color of the font showing the name of the item when hovering over it.                     | White     |
| `tooltipNotesColor`            | Color of the font showing the description of the item when hovering over it.              | White     |
| `itemTypeIcon`                 | Name of the Sprite shown as the little icon next to the item name when hovering over it.  | None      |
| `harvestParticlePrefab`        | ???                                                                                       | None      |
| `overrideHarvestParticleDepth` | ???                                                                                       | `false`   |
| `harvestParticleDepthOffset`   | ???                                                                                       | `-3`      |
| `flattenParticleShape`         | ???                                                                                       | `false`   |
| `availableInDemo`              | ???                                                                                       | `false`   |

#### itemType Values
Valid values for the `itemType` field are:
- `NONE`
- `GENERAL`
- `EQUIPMENT`
- `DAMAGE`
- `ALL`

#### itemSubtype Values
Valid values for the `itemSubtype` field are:
- `NONE`
- `FISH`
- `ENGINE`
- `ROD`
- `GENERAL`
- `RELIC`
- `TRINKET`
- `MATERIAL`
- `LIGHT`
- `POT`
- `NET`
- `DREDGE`
- `ALL`

## Type Specific Attributes
### General (Spatial)
| Attribute | Description | Default Value |
|-|-|-|
| `canBeSoldByPlayer` | Whether or not the player is able to sell this item. | `true` |
| `canBeSoldInBulkAction` | Whether or not the player is able to sell this item using "Sell all". | `true` |
| `value` | The value of the item in dollars when sold. | `0` |
| `hasSellOverride` | ??? | `false` |
| `sellOverrideValue` | ??? | `0` |
| `sprite` | Name of the sprite which represents the item in the inventory. | None |
| `itemColor` | Background color overlaid onto occupied inventory slots. | `(65, 65, 65, 255)` |
| `canBeDiscardedByPlayer` | Whether or not the player can discard this item. | `true` |
| `canBeDiscardedDuringQuestPickup` | Whether or not the item can be discarded during a quest pickup window. | `true` |
| `damageMode` | Whether or not an item is damaged. | `NONE` |
| `moveMode` | Determines the type of movement of the item within the inventory more specifically, see list below for more detail. | `FREE` |
| `ignoreDamageWhenPlacing` | Whether or not placing this item can ignore damage. | `false` |
| `isUnderlayItem` | ??? | `false` |
| `forbidStorageTray` | ??? | `false` |
| `dimensions` | Dimensions of the space that the item takes up in the inventory, represented by an array of coordinates relative to (0, 0) | `(0, 0)` |
| `squishFactor` | ??? | `1f` |
| `itemOwnPrerequisites` | ??? | None |
| `researchPrerequisites` | ??? | None |
| `researchPointsRequired` | ??? | `0` |
| `buyableWithoutResearch` | Whether the item can be bought without having been researched. | `true` |

**TODO: Populate damageMode and moveMode documentation tables.**
#### damageMode Values
| Value | Description |
|---|---|
|  |  |
|  |  |
|  |  |

#### moveMode Values
| Value | Description |
|---|---|
|  |  |
|  |  |
|  |  |

***

**TODO: Populate tables for each default item type and specify enumerator values and corresponding purposes- remember to specify inheritance between types.**