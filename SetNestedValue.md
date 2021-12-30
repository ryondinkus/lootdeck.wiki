## Description
Sets a value in a table, supporting dot notation for nested values.

## Parameters
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| table | [Table](https://www.lua.org/pil/2.5.html) | The table to set the value in | ✅ |
| key | string | The key to set | ✅ |
| value | any | The value to set the key to |  |

## Returns
| Type | Description |
| --- | --- |
| nil |  |

## Example

```lua
local people = { brian = { name = "Brian", age = 69, height = 6.9 }, kelly = { name = "Kelly", age = 21, height = 4.2 } }

LootDeckAPI.SetNestedValue(people, "brian.age", 42) -- Results in { brian = { name = "Brian", age = 42, height = 6.9 }, kelly = { name = "Kelly", age = 21, height = 4.2 } }
```