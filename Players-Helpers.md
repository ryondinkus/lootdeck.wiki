These are helper functions that relate to players.
## IsSoulHeartFarty
Check if given player is a character who can only gain Soul Hearts or Black Hearts. Does not work on modded characters.

**Parameters**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| p | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to check | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| [Boolean](https://www.lua.org/pil/2.2.html) | True if the player can only gain Soul/Black Hearts, false otherwise |

**Example**

```lua
local player = Isaac.GetPlayer(0) -- ex. player:GetPlayerType() == PlayerType.PLAYER_XXX

LootDeckAPI.IsSoulHeartFarty(player) -- Returns true
```

## RemoveMaxHearts
Removes a given number of heart containers from a given player. Removes Soul Hearts from characters like ??? and removes Bone Hearts from The Forgotten. Used primarily to remove heart containers given by AddTemporaryHealth().

**Parameters**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to remove heart containers from | ✅ |
| hpValue | integer | The amount of heart containers to remove (1 unit = 1 half container) | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| nil |  |

**Example**
```lua
local player = Isaac.GetPlayer(0) -- player:GetMaxHearts() == 4

LootDeckAPI.RemoveMaxHearts(player, 1) -- player:GetMaxHearts() == 2
```

## GetPlayerMaxHeartTotal
Returns the amount of Heart Containers a player has. If the player can only get Soul/Black Hearts, like ???, it returns the amount of Soul/Black Hearts. If the player is The Forgotten, it returns the amount of Bone Hearts. Primarily used to get player's current max health when adding heart containers with AddTemporaryHealth().

**Parameters**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| p | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to check | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| integer | The amount of heart containers the player has (1 unit = 1 half container) |

**Example**

```lua
local player1 = Isaac.GetPlayer(0) -- player:GetMaxHearts() == 6 and player:GetPlayerType() == PlayerType.PLAYER_ISAAC
local player2 = Isaac.GetPlayer(1) -- player:GetSoulHearts() == 6 and player:GetPlayerType() == PlayerType.PLAYER_XXX

LootDeckAPI.GetPlayerMaxHeartTotal(player1) -- returns 6
LootDeckAPI.GetPlayerMaxHeartTotal(player2) -- returns 6
```

## FindHealthToAdd
Given a player and an amount of Heart Containers to add, determines how many containers will actually be added without going over the player's health cap. This is really only used when adding Heart Containers via [AddTemporaryHealth()](#AddTemporaryHealth), and likely won't have much use outside of that.

**Parameters**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| p | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to check | ✅ |
| hp | integer | The amount of health being added (1 unit = 1 half container) | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| integer | The amount of health to be added when accounting for health cap (1 unit = 1 half container) |

**Example**

```lua
local player = Isaac.GetPlayer(0) -- player:GetMaxHearts() == 6 and player:GetHeartLimit() == 24

LootDeckAPI.FindHealthToAdd(player, 4) -- returns 4
LootDeckAPI.FindHealthToAdd(player, 18) -- returns 18
LootDeckAPI.FindHealthToAdd(player, 100) -- returns 18
```

## AddTemporaryHealth
Given a player and an amount of Heart Containers to add, determines how many containers will actually be added without going over the player's health cap. This is really only used when adding Heart Containers via AddTemporaryHealth(), and likely won't have much use outside of that.

**Parameters**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| p | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to check | ✅ |
| hp | integer | The amount of health being added (1 unit = 1 half container) | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| integer | The amount of health to be added when accounting for health cap (1 unit = 1 half container) |

**Example**

```lua
local player = Isaac.GetPlayer(0) -- player:GetMaxHearts() == 6 and player:GetHeartLimit() == 24

LootDeckAPI.FindHealthToAdd(player, 4) -- returns 4
LootDeckAPI.FindHealthToAdd(player, 18) -- returns 18
LootDeckAPI.FindHealthToAdd(player, 100) -- returns 18
```