## Description
Check if given player is a character who can only gain Soul Hearts or Black Hearts. (Does not work on modded characters)

## Parameters
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| p | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to check | ✅ |

## Returns
| Type | Description |
| --- | --- |
| [Boolean](https://www.lua.org/pil/2.2.html) | True if the player can only gain Soul/Black Hearts, false otherwise |

## Example

```lua
local player = Isaac.GetPlayer(0) -- ex. player:GetPlayerType() == PlayerType.PLAYER_XXX

LootDeckAPI.IsSoulHeartFarty(player) -- Returns true
```