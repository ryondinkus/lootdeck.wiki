## Description
Has an equally random chance of running any of the functions that are passed into it.

## Parameters
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| rng | [RNG](https://wofsauge.github.io/IsaacDocs/rep/RNG.html) | An RNG object to choose the function |  | Loot Deck's RNG |
| shouldDouble | [Boolean](https://www.lua.org/pil/2.2.html) | Whether or not to run the selected function twice |  | `false` |
| ...functions | [Function](https://www.lua.org/pil/5.html) | Any number of functions to randomly choose from | ✅ |

## Returns
| Type | Description |
| --- | --- |
| Any | The response from the only (or second, if doubled) call of the function |

## Example

```lua
function one()
   print("One")
   return 1
end

function two()
   print("Two")
   return 2
end

function three()
   print("Three")
   return 3
end

LootDeckAPI.RunRandomFunction(RNG(), false, one, two, three) -- Prints either "One", "Two", or "Three" and returns 1, 2, or 3 respectively

LootDeckAPI.RunRandomFunction(RNG(), true, one, two, three) -- Prints either "One One", "Two Two", or "Three Three" and returns 1, 2, or 3 respectively
```