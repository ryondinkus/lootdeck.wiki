## Description
Gets the length of an unordered (dictionary-like) table. This is a replacement for using `#myTable`, since it doesn't work on a non-array-like table.

## Parameters
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| t | [Table](https://www.lua.org/pil/2.5.html) | The table to get the length of | ✅ |

## Returns
| Type | Description |
| --- | --- |
| [Number](https://www.lua.org/pil/2.3.html) | The number of fields in the table |

## Example

```lua
local ages = {
   bruce = 69,
   allie = 420,
   edmund = 1
}

LootDeckAPI.LengthOfTable(ages) -- Returns 3
```