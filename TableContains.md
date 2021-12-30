## Description
Checks if a table contains an element.

## Parameters
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| t | [Table](https://www.lua.org/pil/2.5.html) | The table to search for the element in | ✅ |
| element | any | The element to search for | ✅ |

## Returns
| Type | Description |
| --- | --- |
| [Boolean](https://www.lua.org/pil/2.2.html) | Whether or not the element was found |

## Example

```lua
local bruce = { name = "Bruce", age = 69 }

LootDeckAPI.TableContains(bruce, "Bruce") -- Returns true

LootDeckAPI.TableContains(bruce, "Taylor") -- Returns false
```