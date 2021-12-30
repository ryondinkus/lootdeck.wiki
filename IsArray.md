## Description
Checks whether a function is an array-like table.

## Parameters
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| t | [Table](https://www.lua.org/pil/2.5.html) | The table to check | ✅ |

## Returns
| Type | Description |
| --- | --- |
| [Boolean](https://www.lua.org/pil/2.2.html) | Whether or not the table is an array-like table |

## Example

```lua
local arrayLikeTable = {
   0,
   1,
   2
}

local dictLikeTable = {
   name = "Jerry",
   age = 10
}

LootDeckAPI.IsArray(arrayLikeTable) -- Returns true
LootDeckAPI.IsArray(dictLikeTable) -- Returns false
```