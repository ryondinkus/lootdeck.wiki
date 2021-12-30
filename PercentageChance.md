## Description
Calculates a percentage chance and returns `true` or `false` whether or not a random number falls in that chance.

## Parameters
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| percent | [Number](https://www.lua.org/pil/2.3.html) | A percent chance, normally 0 through 100 | ✅ |
| max | [Number](https://www.lua.org/pil/2.3.html) | The maximum percentage the `percent` argument |  | 100 |
| rng | [RNG](https://wofsauge.github.io/IsaacDocs/rep/RNG.html) | An RNG object |  | Loot Deck's RNG |

## Returns
| Type | Description |
| --- | --- |
| [Boolean](https://www.lua.org/pil/2.2.html) | Whether or not the random number was inside the chance |

## Example

```lua
LootDeckAPI.PercentageChance(25) -- Returns true ~25% of the time

LootDeckAPI.PercentageChance(25 * 2, 35) -- Returns true ~35% of the time since the `max` argument caps the `percent`
```