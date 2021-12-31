These are helper functions that relate to pickups.
## FeckDechoEdmundMcmillen
Checks if a given pickup can be picked up by a player, namely hearts and batteries.

**Parameters**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to check | ✅ |
| pickup | [EntityPickup](https://moddingofisaac.com/docs/rep/EntityPickup.html) | The pickup to check | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| [Boolean](https://www.lua.org/pil/2.2.html) | True if the player can take the pickup, false otherwise |

**Example**

```lua
local player = Isaac.GetPlayer(0) -- player:GetPlayerType() == PlayerType.PLAYER_XXX

LootDeckAPI.FeckDechoEdmundMcmillen(player, redHeart) -- Returns false
LootDeckAPI.FeckDechoEdmundMcmillen(player, soulHeart) -- Returns true
```