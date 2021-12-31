These are helper functions that relate to pickups.
## CanPickupPickup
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

LootDeckAPI.CanPickupPickup(player, redHeart) -- Returns false
LootDeckAPI.CanPickupPickup(player, soulHeart) -- Returns true
```

## CanBuyPickup
Checks if a given pickup can be bought by a player. Includes Devil Deals.

**Parameters**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to check | ✅ |
| pickup | [EntityPickup](https://moddingofisaac.com/docs/rep/EntityPickup.html) | The pickup to check | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| [Boolean](https://www.lua.org/pil/2.2.html) | True if the player can buy the pickup, false otherwise |

**Example**

```lua
local player = Isaac.GetPlayer(0) -- player:GetCoins() == 5

LootDeckAPI.CanBuyPickup(player, bomb) -- Returns true
LootDeckAPI.CanBuyPickup(player, collectible) -- Returns false
```

## CalculateRefund
Given a price, returns a list of pickups that could be used to "buy" the item. Includes Pennies, Health Up Pills, Soul Hearts, and Blended Hearts. Pretty much exclusively used for Credit Card refunds.

**Parameters**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| price | integer | The price of a pickup | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| [Table](https://www.lua.org/pil/2.5.html) | Returns a table with Type, Variant, SubType, and amount for each unique pickup in the price |

**Example**

```lua
LootDeckAPI.CalculateRefund(15) -- Returns {EntityType.ENTITY_PICKUP, PickupVariant.PICKUP_COIN, CoinSubType.COIN_PENNY, 15}
LootDeckAPI.CalculateRefund(-1) -- Returns {EntityType.ENTITY_PICKUP, PickupVariant.PICKUP_PILL, Isaac.AddPillEffectToPool(PillEffect.PILLEFFECT_HEALTH_UP), 1}
LootDeckAPI.CalculateRefund(-4) -- Returns {EntityType.ENTITY_PICKUP, PickupVariant.PICKUP_PILL, Isaac.AddPillEffectToPool(PillEffect.PILLEFFECT_HEALTH_UP), 1, EntityType.ENTITY_PICKUP, PickupVariant.PICKUP_HEART, HeartSubType.HEART_SOUL, 2}
```

## CustomCoinPrePickupCollision
Used for handling collision logic with a custom coin pickup. Meant to run every MC_PRE_PICKUP_COLLISION callback.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| pi | [EntityPickup](https://moddingofisaac.com/docs/rep/EntityPickup.html) | The pickup being collided with | ✅ |  |
| e | [Entity](https://moddingofisaac.com/docs/rep/Entity.html) | The entity colliding with the pickup | ✅ |  |
| amount | integer | The amount of coins to add on pickup | ✅ |  |
| sfx | [SoundEffect](https://moddingofisaac.com/docs/rep/enums/SoundEffect.html) | The sound effect to play on pickup |  | nil |
| isFinished | function | A custom function to run on pickup (when the collision is finished) |  | nil |

**Returns**
| Type | Description |
| --- | --- |
| [Nil](https://www.lua.org/pil/2.1.html) |  |

**Example**

```lua
mod:AddCallback(ModCallbacks.MC_PRE_PICKUP_COLLISION, function(_, pi, e)
    helper.CustomCoinPrePickupCollision(pi, e, 3, SoundEffect.SOUND_PENNYPICKUP, function(p)
        print("eggs")
    end)
end)
-- This is the collision callback for a custom coin that adds 3 Coin and prints "eggs" to the console on pickup
```

## CustomCoinPickupUpdate
Used for handling update logic on a custom coin pickup. Meant to run every MC_POST_PICKUP_UPDATE callback.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| pi | [EntityPickup](https://moddingofisaac.com/docs/rep/EntityPickup.html) | The pickup being updated | ✅ |  |
| sfx | [SoundEffect](https://moddingofisaac.com/docs/rep/enums/SoundEffect.html) | The sound effect to play when the pickup hits the ground on spawn |  | nil |

**Returns**
| Type | Description |
| --- | --- |
| [Nil](https://www.lua.org/pil/2.1.html) |  |

**Example**

```lua
local function MC_POST_PICKUP_UPDATE(_, pi)
    helper.CustomCoinPickupUpdate(pi, SoundEffect.SOUND_MOM_VOX_EVILLAUGH)
end
-- This is the update callback for a custom coin that plays Mom's laugh when it hits the ground
```

## GlyphOfBalance
Given a player, returns a pickup variant and subtype based on what Glyph of Balance would spawn. If no conditions for Glyph of Balance are met, returns either a Full Red Heart, Bomb, Key, or Penny.

**Parameters**
| Name | Type | Description | Is Required? |
| --- | --- | --- | :---: |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to check | ✅ |
| rng | [RNG](https://moddingofisaac.com/docs/rep/RNG.html) | An RNG object for determining certain pickup spawns | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| [Table](https://www.lua.org/pil/2.5.html) | Returns a table with a pickup Variant and SubType |

**Example**

```lua
local player = Isaac.GetPlayer(0) -- player:GetPlayerType() == PlayerType.PLAYER_ISAAC

LootDeckAPI.GlyphOfBalance(player, RNG()) -- returns {PickupVariant.PICKUP_KEY, KeySubType.KEY_NORMAL}
```

## IsCoin
Given a pickup, returns if it's a coin or not. Works on custom Loot Deck coins.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| pickup | [EntityPickup](https://moddingofisaac.com/docs/rep/EntityPickup.html) | The pickup to check | ✅ |  |
| customOnly | [Boolean](https://www.lua.org/pil/2.2.html) | If true, only check for custom Loot Deck coins and exclude base game coins |  | false |

**Returns**
| Type | Description |
| --- | --- |
| [Boolean](https://www.lua.org/pil/2.2.html) | Returns true if pickup is a coin, false otherwise |

**Example**

```lua
-- pickup1 is a Red Heart
-- pickup2 is a Penny
-- pickup3 is a Charged Penny

LootDeckAPI.IsCoin(pickup1) -- returns false
LootDeckAPI.IsCoin(pickup2) -- returns true
LootDeckAPI.IsCoin(pickup2, true) -- returns false
LootDeckAPI.IsCoin(pickup3, true) -- returns true
```