## Description
Removes a given number of heart containers from a given player. Removes Soul Hearts from characters like ??? and removes Bone Hearts from The Forgotten. Used primarily to remove heart containers given by AddTemporaryHealth().

## Parameters
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to remove heart containers from | ✅ |
| hpValue | integer | The amount of heart containers to remove (1 unit = 1 half container) | ✅ |

## Returns
| Type | Description |
| --- | --- |
| nil |  |

## Example

```lua
local player = Isaac.GetPlayer(0) -- player:GetMaxHearts() == 4

LootDeckAPI.RemoveMaxHearts(player, 1) -- player:GetMaxHearts() == 2

```