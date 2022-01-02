These are helper functions that relate to Loot Cards.
## GetWeightedLootCardId
Returns the ID of a random Loot Card.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| includeHolos | [Boolean](https://www.lua.org/pil/2.2.html) | If true, include the IDs of Holographic Loot Cards in the selection |  | False |
| rng | [RNG](https://moddingofisaac.com/docs/rep/RNG.html) | An RNG object for determining the selected Loot Card | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| integer | The ID of the selected Loot Card |

**Example**

```lua
LootDeckAPI.GetWeightedLootCardId(false, RNG()) -- returns any integer between A Penny's ID and Rainbow Tapeworm's ID
LootDeckAPI.GetWeightedLootCardId(true, RNG()) -- returns any integer between A Penny's ID and Holographic Rainbow Tapeworm's ID
```

## GetLootcardById
Given the ID of a Loot Card, returns the Loot Card object associated with it.

**Parameters**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| id | integer | The ID associated with the desired Loot Card object | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| Card | The Loot Card object associated with the given ID |

**Example**

```lua
LootDeckAPI.GetLootcardById(98) -- Returns the table associated with penny.lua
```

## IsHolographic
Given a Loot Card ID, returns whether or not the card is holographic.

**Parameters**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| id | integer | The ID of the Loot Card to check | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| [Boolean](https://www.lua.org/pil/2.2.html) | Returns true if the given Loot Card is holographic, false if not |

**Example**

```lua
LootDeckAPI.IsHolographic(98) -- returns false
LootDeckAPI.IsHolographic(173) -- returns false
```

## UseItemEffect
For creating a basic loot card that uses another active item's effect.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| p | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to run the effect on | ✅ |  |
| itemEffect | [CollectibleType](https://moddingofisaac.com/docs/rep/enums/CollectibleType.html) | The item's effect to mimic | ✅ |  |
| sfx | [SoundEffect](https://moddingofisaac.com/docs/rep/enums/SoundEffect.html) | The sound effect to play on use |  | nil |

**Returns**
| Type | Description |
| --- | --- |
| [Nil](https://www.lua.org/pil/2.1.html) |  |

**Example**

```lua
mod:AddCallback(ModCallbacks.MC_USE_CARD function(_, c, p)
    LootDeckAPI.UseItemEffect(p, CollectibleType.COLLECTIBLE_LEMON_MISHAP, SoundEffect.SOUND_SATAN_GROW)
end)
-- This is the use card callback for a custom Loot Card that does the Lemon Mishap effect and plays the sound of Satan Laughing
```

## GiveItem
For creating a basic loot card that gives an item on use. Used primarily for cards that gulp into passives.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| p | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to grant the item to | ✅ |  |
| itemID | [CollectibleType](https://moddingofisaac.com/docs/rep/enums/CollectibleType.html) | The ID of the item to grant | ✅ |  |
| sfx | [SoundEffect](https://moddingofisaac.com/docs/rep/enums/SoundEffect.html) | The sound effect to play on use |  | nil |

**Returns**
| Type | Description |
| --- | --- |
| [Nil](https://www.lua.org/pil/2.1.html) |  |

**Example**

```lua
mod:AddCallback(ModCallbacks.MC_USE_CARD function(_, c, p)
    LootDeckAPI.GiveItem(p, CollectibleType.COLLECTIBLE_DOLLAR, SoundEffect.SOUND_BAD_GAS)
end)
-- This is the use card callback for a custom Loot Card that grants A Dollar and plays a fart sound
```

## FuckYou
Plays an error sound and spawns an object. Used for consolation effects if a Loot Card is not used in proper conditions and fails (i.e. using Dice Shard in the starting room of a new floor).

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| p | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to spawn the item near | ✅ |  |
| type | integer | The type of object to spawn |  | nil |
| variant | integer | The variant of object to spawn |  | nil |
| subtype | integer | The subtype of object to spawn |  | nil |
| uses | integer | The amount of objects to spawn |  | nil |

**Returns**
| Type | Description |
| --- | --- |
| [Nil](https://www.lua.org/pil/2.1.html) |  |

**Example**

```lua
mod:AddCallback(ModCallbacks.MC_USE_CARD function(_, c, p)
    LootDeckAPI.FuckYou(p, EntityType.ENTITY_PICKUP, PickupVariant.PICKUP_COLLECTIBLE, CollectibleType.COLLECTIBLE_POOP, 10)
end)
-- This is the use card callback for a custom Loot Card that plays an error sound and spawns 10 poop collectibles
```