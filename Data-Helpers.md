Functions relating to saving, persisting, and loading data.

## SaveData

Saves data to Loot Deck's mod data file.

:warning: **This overwrites all existing contents and using this function directly will break functionality of the main Loot Deck mod.**

**Arguments**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| data | [Table](https://www.lua.org/pil/2.5.html) | The data to save | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| [Nil](https://www.lua.org/pil/2.1.html) |  |

**Example**
```lua
LootDeckAPI.SaveData({ myModData: "isCool" }) -- Saves to the current save file's .dat
```