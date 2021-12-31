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