## Description
Returns the amount of Heart Containers a player has. If the player can only get Soul/Black Hearts, like ???, it returns the amount of Soul/Black Hearts. If the player is The Forgotten, it returns the amount of Bone Hearts. Primarily used to get player's current max health when adding heart containers with AddTemporaryHealth().

## Parameters
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| p | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to check | ✅ |

## Returns
| Type | Description |
| --- | --- |
| integer | The amount of heart containers the player has (1 unit = 1 half container) |

## Example

```lua
local player1 = Isaac.GetPlayer(0) -- player:GetMaxHearts() == 6 and player:GetPlayerType() == PlayerType.PLAYER_ISAAC
local player2 = Isaac.GetPlayer(1) -- player:GetSoulHearts() == 6 and player:GetPlayerType() == PlayerType.PLAYER_XXX

LootDeckAPI.GetPlayerMaxHeartTotal(player1) -- returns 6
LootDeckAPI.GetPlayerMaxHeartTotal(player2) -- returns 6

```