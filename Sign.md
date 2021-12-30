## Description
Gets the sign of a number (negative or positive)

## Parameters
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| x | [Number](https://www.lua.org/pil/2.3.html) | The number to get the sign of | ✅ |

## Returns
| Type | Description |
| --- | --- |
| [Number](https://www.lua.org/pil/2.3.html) | If the number is negative, it will return `-1`, if it is positive it will return `1`, and if it is 0 it will return `0` |

## Example

```lua
LootDeckAPI.Sign(-69) -- Returns -1

LootDeckAPI.Sign(420) -- Returns 1

LootDeckAPI.Sign(0) -- Returns 0
```