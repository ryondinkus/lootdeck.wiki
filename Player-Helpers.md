These are helper functions that relate to players.
## IsSoulHeartBart
Check if given player is a character who can only gain Soul Hearts or Black Hearts. Does not work on modded characters.

**Parameters**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to check | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| boolean | True if the player can only gain Soul/Black Hearts, false otherwise |

**Example**

```lua
local player = Isaac.GetPlayer(0) -- player:GetPlayerType() == PlayerType.PLAYER_XXX

LootDeckAPI.IsSoulHeartBart(player) -- Returns true
```

## RemoveMaxHearts
Removes a given number of heart containers from a given player. Removes Soul Hearts from characters that only gain Soul/Black Hearts, like ???, and removes Bone Hearts from The Forgotten. Used primarily to remove heart containers given by [AddTemporaryHealth](#AddTemporaryHealth).

**Parameters**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to remove heart containers from | ✅ |
| hp | integer | The amount of heart containers to remove (1 unit = 1 half container) | ✅ |

**Returns**
| Type | Description |
| --- | --- |

**Example**
```lua
local player = Isaac.GetPlayer(0) -- player:GetMaxHearts() == 4

LootDeckAPI.RemoveMaxHearts(player, 2) -- player:GetMaxHearts() == 2
```

## GetTotalHearts
Returns the total number of Black, Broken, Eternal, Golden, Red, Bone, Jar, Rotten, and Soul hearts a player has.

**Parameters**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to check | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| integer | The total number of (half) hearts a player has |

**Example**
```lua
LootDeckAPI.GetTotalHearts(Isaac.GetPlayer(0)) -- 5 total hearts
```

## GetPlayerMaxHeartTotal
Returns the amount of Heart Containers a player has. If the player can only get Soul/Black Hearts, like ???, it returns the amount of Soul/Black Hearts. If the player is The Forgotten, it returns the amount of Bone Hearts. Primarily used to get player's current max health when adding heart containers with [AddTemporaryHealth](#AddTemporaryHealth).

**Parameters**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to check | ✅ |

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
Given a player and an amount of Heart Containers to add, determines how many containers will actually be added without going over the player's health cap. This is really only used when adding Heart Containers via [AddTemporaryHealth](#AddTemporaryHealth), and likely won't have much use outside of that.

**Parameters**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to check | ✅ |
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
Adds a given amount of Heart Containers to a given player. These heart containers disappear when entering a new room.

**Parameters**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to add health to | ✅ |
| hp | integer | The amount of heart containers being added (1 unit = 1 half container) | ✅ |

**Returns**
| Type | Description |
| --- | --- |

**Example**

```lua
local player = Isaac.GetPlayer(0)

LootDeckAPI.AddTemporaryHealth(player, 4) -- This adds two full temporary heart containers to the player
```

## GetPlayerOrSubPlayerByType
Checks if a given player is a certain PlayerType, or if they have a subplayer of that PlayerType, then returns that player/subplayer. Can be useful for access either part of The Forgotten, regardless of which subplayer is active.

**Parameters**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to check | ✅ |
| type | [PlayerType](https://moddingofisaac.com/docs/rep/enums/PlayerType.html) | The player type to check for | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player or subplayer of the given type |
| `nil` | If neither the player nor subplayer are of the given type |

**Example**

```lua
local player1 = Isaac.GetPlayer(0) -- Isaac:GetPlayerType() == PlayerType.PLAYER_THEFORGOTTEN
-- The Forgotten is the current active subplayer
local player2 = Isaac.GetPlayer(1) -- Isaac:GetPlayerType() == PlayerType.PLAYER_THESOUL
-- The Soul is the current active subplayer

LootDeckAPI.GetPlayerOrSubPlayerByType(player1, PlayerType.PLAYER_THEFORGOTTEN) -- Returns the active subplayer
LootDeckAPI.GetPlayerOrSubPlayerByType(player1, PlayerType.PLAYER_THESOUL) -- Returns the inactive subplayer
LootDeckAPI.GetPlayerOrSubPlayerByType(player2, PlayerType.PLAYER_THEFORGOTTEN) -- Returns the inactive subplayer
LootDeckAPI.GetPlayerOrSubPlayerByType(player2, PlayerType.PLAYER_THESOUL) -- Returns the active subplayer
```

## TakeSelfDamage
Deals "self-damage" to a given player, which ignores invincibility frames and does not give any damage-related penalties (i.e. lowering Devil Deal chance). Self-damage also cannot kill the player, and will leave them at half a heart, unless specified otherwise.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to deal damage to | ✅ |
| damage | integer | The amount of damage to deal (1 unit = 1 half heart) | ✅ |
| canKill | boolean | Damage will be able to kill the player |  | `false` |
| prioritizeRedHearts | boolean | Damage dealt will prioritize Red Hearts over Soul Hearts if the player has both |  | `false` |

**Returns**
| Type | Description |
| --- | --- |

**Example**

```lua
local player = Isaac.GetPlayer(0) -- Isaac:GetHearts() == 2

LootDeckAPI.TakeSelfDamage(player, 1) -- player:GetHearts() == 1
LootDeckAPI.TakeSelfDamage(player, 1) -- player:GetHearts() == 1
LootDeckAPI.TakeSelfDamage(player, 1, true) -- player:GetHearts() == 0
```

## CheckHolyMantleDamage
Checks if damage being dealt would be blocked by Holy Mantle. Holy Mantle does not block any type of self-damage, except for Curse Room Doors.

**Parameters**
| Name | Type | Description | Is Required? |
| --- | --- | --- | :---: |
| damageAmount | number | The amount of damage being dealt | ✅ |
| damageFlags | [DamageFlag](https://moddingofisaac.com/docs/rep/enums/DamageFlag.html) | The DamageFlags associated with the damage | ✅ |
| damageSource | [EntityRef](https://moddingofisaac.com/docs/rep/EntityRef.html) | The source of the damage | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| boolean | Returns true if damage would be blocked by Holy Mantle, false if not |

**Example**

```lua
LootDeckAPI.CheckHolyMantleDamage(40, 0, nil) -- Returns true
LootDeckAPI.CheckHolyMantleDamage(40, DamageFlag.DAMAGE_CURSED_DOOR, nil) -- Returns true
LootDeckAPI.CheckHolyMantleDamage(40, DamageFlag.DAMAGE_IV_BAG, nil) -- Returns false
```

## HolyMantleEffect
Triggers a Holy Mantle effect, creating the mantle poof + sound effect and adding 60s of invincibility to the given player. Can be passed EffectVariants and SoundEffects to be used instead.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to trigger the Holy Mantle effect on | ✅ |
| sfx | [SoundEffect](https://moddingofisaac.com/docs/rep/enums/SoundEffect.html) | The SoundEffect to play |  | [`SoundEffect.SOUND_HOLY_MANTLE`](https://wofsauge.github.io/IsaacDocs/rep/enums/SoundEffect.html#SOUND_HOLY_MANTLE) |
| effectVariant | [EffectVariant](https://moddingofisaac.com/docs/rep/enums/EffectVariant.html) | The EffectVariant to play on the player |  | [`EffectVariant.POOF02`](https://wofsauge.github.io/IsaacDocs/rep/enums/EffectVariant.html#POOF02) |
| effectSubType | integer | The subtype of the above EffectVariant |  | `11` |

**Returns**
| Type | Description |
| --- | --- |

**Example**

```lua
local player = Isaac.GetPlayer(0)

LootDeckAPI.HolyMantleEffect(player) -- Plays default Holy Mantle effect on player
LootDeckAPI.HolyMantleEffect(player, SoundEffect.SOUND_FART, EffectVariant.BOMB_EXPLOSION) -- Plays explosion effect and fart sound on player
```

## RevivePlayerPostPlayerUpdate
This function is intended to be run every frame via MC_POST_PLAYER_UPDATE, and revives the given player after they die.

**Parameters**
| Name | Type | Description | Is Required? |
| --- | --- | --- | :---: |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to revive | ✅ |
| tag | string | Name of a data tag to attach to the player, usually the tag of the item or card associated with the revive effect | ✅ |
| callback | function | The function to be run on player revival |  |

**Returns**
| Type | Description |
| --- | --- |

**Example**

```lua
mod:AddCallback(ModCallbacks.MC_POST_PLAYER_UPDATE, function(_, player)
    LootDeckAPI.RevivePlayerPostPlayerUpdate(player, "item", function()
        print("You are alive :) :) :)")
    end)
end)
```

## HasActiveItem
Checks all item slots of a given player to see if they have an active item. Includes Schoolbag and pocket actives.

**Parameters**
| Name | Type | Description | Is Required? |
| --- | --- | --- | :---: |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to check | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| boolean | Returns true if active item is found, false otherwise |

**Example**

```lua
local player1 = Isaac.GetPlayer(0) -- player:GetPlayerType() == PlayerType.PLAYER_CAIN
local player2 = Isaac.GetPlayer(1) -- player:GetPlayerType() == PlayerType.PLAYER_CAIN_B

LootDeckAPI.HasActiveItem(player1) -- Returns false
LootDeckAPI.HasActiveItem(player2) -- Returns true
```

## TriggerOnRoomEntryPEffectUpdate
This function is intended to be run every frame via MC_POST_PEFFECT_UPDATE. It allows you to run a function at the start of every room with active enemies, Challenge Room wave, Boss Rush wave, Greed Mode wave, and whenever an enemy is spawned, as long as the player is holding a certain item.

**Parameters**
| Name | Type | Description | Is Required? |
| --- | --- | --- | :---: |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to check for running the function | ✅ |
| collectibleId | [CollectibleType](https://moddingofisaac.com/docs/rep/enums/CollectibleType.html) | The item that the player must have for the function to run | ✅ |
| initialize | function(player: [EntityPlayer](https://wofsauge.github.io/IsaacDocs/rep/EntityPlayer.html)) | A function that runs when the effect is first triggered | ✅ |
| callback | function | A function that runs every frame after being triggered | ✅ |
| tag | string | Name of a data tag to attach to the player, usually the tag of the item or card associated with the revive effect | ✅ |

**Returns**
| Type | Description |
| --- | --- |

**Example**

```lua
local function Initialize()
    print("eggs")
end

mod:AddCallback(ModCallbacks.MC_POST_PEFFECT_UPDATE, function(_, player)
    LootDeckAPI.TriggerOnRoomEntryPEffectUpdate(p, CollectibleType.COLLECTIBLE_SAD_ONION, Initialize, function()
        print("benedict")
    end, "item");
end)

-- This block of code will print "eggs benedict benedict benedict benedict..." as long as the player is holding The Sad Onion.
```

## ForEachPlayer
Runs a given function on every player in the room. Optionally, can run on players who are only holding a specific item.

**Parameters**
| Name | Type | Description | Is Required? |
| --- | --- | --- | :---: |
| callback | function(player: [EntityPlayer](https://wofsauge.github.io/IsaacDocs/rep/EntityPlayer.html), playerData: table) | The function to run on every player. p refers to the player, and is optional. | ✅ |
| collectibleId | [CollectibleType](https://moddingofisaac.com/docs/rep/enums/CollectibleType.html) | The collectible that the player must have for the function to run |  |

**Returns**
| Type | Description |
| --- | --- |
| any | Returns whatever the callback parameter returns |

**Example**

```lua
local player1 = Isaac.GetPlayer(0) -- player:GetPlayerType() == PlayerType.PLAYER_ISAAC
local player2 = Isaac.GetPlayer(1) -- player:GetPlayerType() == PlayerType.PLAYER_MAGDELENE

LootDeckAPI.ForEachPlayer(function(player)
    print(player:GetPlayerType())
end)
-- prints "0" "1"
```

## GetStartingItemsFromPlayer
Given a player, returns their starting items. Does not work on Eden, Tainted Eden, or modded characters.

**Parameters**
| Name | Type | Description | Is Required? |
| --- | --- | --- | :---: |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to check for running the function | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| table | A table of [CollectibleType](https://moddingofisaac.com/docs/rep/enums/CollectibleType.html)s that the player starts with |

**Example**

```lua
local player = Isaac.GetPlayer(1) -- player:GetPlayerType() == PlayerType.PLAYER_MAGDELENE

LootDeckAPI.GetStartingItemsFromPlayer(player) -- Returns {CollectibleType.COLLECTIBLE_YUM_HEART}
```

## GetPlayerInventory
Gets a list all of the item IDs in a given player's inventory, in order of ID.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to check | ✅ |  |
| blacklist | table | A list of [CollectibleType](https://moddingofisaac.com/docs/rep/enums/CollectibleType.html)s to not include in the inventory table |  |  |
| ignoreId | integer | An Id of a single [CollectibleType](https://moddingofisaac.com/docs/rep/enums/CollectibleType.html) to not include in the inventory table |  |  |
| ignoreActives | boolean | Active items will not be included in the inventory table |  | `false` |
| ignoreStartingItems | boolean | Character starting items will not be included in the inventory table. Doesn't work with Eden, Tainted Eden, or modded characters |  | `false` |
| ignoreQuestItems | boolean | Quest items will not be included in the inventory table |  | `false` |

**Returns**
| Type | Description |
| --- | --- |
| table | A list of collectible IDs |

**Example**

```lua
local player = Isaac.GetPlayer(1) -- player:GetPlayerType() == PlayerType.PLAYER_THELOST

LootDeckAPI.GetPlayerInventory(player) -- Returns {CollectibleType.COLLECTIBLE_HOLY_MANTLE, CollectibleType.COLLECTIBLE_ETERNAL_D6}
LootDeckAPI.GetPlayerInventory(player, {}, CollectibleType.COLLECTIBLE_HOLY_MANTLE) -- Returns {CollectibleType.COLLECTIBLE_ETERNAL_D6}
LootDeckAPI.GetPlayerInventory(player, {}, nil, true) -- Returns {CollectibleType.COLLECTIBLE_HOLY_MANTLE}
LootDeckAPI.GetPlayerInventory(player, {}, nil, false, true) -- Returns {}
```

## GetRandomItemIdInInventory
Gets a random item ID from a given player's inventory.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to check | ✅ |  |
| blacklist | table | A list of [CollectibleType](https://moddingofisaac.com/docs/rep/enums/CollectibleType.html)s to not include in the selection |  |  |
| ignoreId | integer | An Id of a single [CollectibleType](https://moddingofisaac.com/docs/rep/enums/CollectibleType.html) to not include in the selection |  |  |
| ignoreActives | boolean | Active items will not be selected |  | `false` |
| ignoreStartingItems | boolean | Character starting items will not be selected. Doesn't work with Eden, Tainted Eden, or modded characters |  | `false` |
| ignoreQuestItems | boolean | Quest items will not be selected |  | `false` |

**Returns**
| Type | Description |
| --- | --- |
| [CollectibleType](https://moddingofisaac.com/docs/rep/enums/CollectibleType.html) | The chosen collectible ID |

**Example**

```lua
local player = Isaac.GetPlayer(1) -- player:GetPlayerType() == PlayerType.PLAYER_THELOST

LootDeckAPI.GetRandomItemIdInInventory(player) -- Returns {CollectibleType.COLLECTIBLE_ETERNAL_D6}
LootDeckAPI.GetRandomItemIdInInventory(player, {}, nil, true) -- Returns {CollectibleType.COLLECTIBLE_HOLY_MANTLE}
```

## GetPlayerSpriteOffset
Finds the sprite offset of a given player relative to their position (flying offset, position offset, Tainted Forgotten's offset)

**Parameters**
| Name | Type | Description | Is Required? |
| --- | --- | --- | :---: |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to check | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| [Vector](https://moddingofisaac.com/docs/rep/Vector.html) | The player's offset vector |

**Example**

```lua
local player1 = Isaac.GetPlayer(0) -- player:GetPlayerType() == PlayerType.PLAYER_ISAAC
local player2 = Isaac.GetPlayer(1) -- player:GetPlayerType() == PlayerType.PLAYER_THELOST

LootDeckAPI.GetPlayerSpriteOffset(player1) -- Returns Vector(0,0)
LootDeckAPI.GetPlayerSpriteOffset(player2) -- Returns Vector(0,-4)
```

## AddActiveCharge
Gives a charge amount to a given player's active item. The active is selected based on priority of [ActiveSlots](https://moddingofisaac.com/docs/rep/enums/ActiveSlot.html)

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to give a charge | ✅ |  |
| value | integer | The amount of charge to add to the active | ✅ |  |
| animate | boolean | Plays EffectVariant.BATTERY and SoundEffect.SOUND_BATTERYCHARGE |  | `false` |

**Returns**
| Type | Description |
| --- | --- |
| boolean | True if the charge is successfully added, false if not |

**Example**

```lua
local player = Isaac.GetPlayer(0) -- player:GetActiveCharge() == 2

LootDeckAPI.AddActiveCharge(player, 1) -- player:GetActiveCharge() == 3
```

## GetPlayerControllerIndex
Returns the ControllerIndex of a given player

**Parameters**
| Name | Type | Description | Is Required? |
| --- | --- | --- | :---: |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to check | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| integer | The player's ControllerIndex |

**Example**

```lua
local player1 = Isaac.GetPlayer(0)
local player2 = Isaac.GetPlayer(1)

LootDeckAPI.GetPlayerControllerIndex(player1) -- Returns 0
LootDeckAPI.GetPlayerControllerIndex(player2) -- Returns 1
```