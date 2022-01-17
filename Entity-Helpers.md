These are helper functions that relate to entities other than pickups and players.

## ListEnemiesInRoom
Gets a table with every enemy in the room, including bosses.

This function ignores the following enemies, as we do not count them as alive and vulnerable enemies:

- [ENTITY_BOMBDROP](https://wofsauge.github.io/IsaacDocs/rep/enums/EntityType.html#ENTITY_BOMBDROP)
- [ENTITY_SHOPKEEPER](https://wofsauge.github.io/IsaacDocs/rep/enums/EntityType.html#ENTITY_SHOPKEEPER)
- [ENTITY_FIREPLACE](https://wofsauge.github.io/IsaacDocs/rep/enums/EntityType.html#ENTITY_FIREPLACE)
- [ENTITY_STONEHEAD](https://wofsauge.github.io/IsaacDocs/rep/enums/EntityType.html#ENTITY_STONEHEAD)
- [ENTITY_POKY](https://wofsauge.github.io/IsaacDocs/rep/enums/EntityType.html#ENTITY_POKY)
- [ENTITY_ETERNALFLY](https://wofsauge.github.io/IsaacDocs/rep/enums/EntityType.html#ENTITY_ETERNALFLY)
- [ENTITY_STONE_EYE](https://wofsauge.github.io/IsaacDocs/rep/enums/EntityType.html#ENTITY_STONE_EYE)
- [ENTITY_CONSTANT_STONE_SHOOTER](https://wofsauge.github.io/IsaacDocs/rep/enums/EntityType.html#ENTITY_CONSTANT_STONE_SHOOTER)
- [ENTITY_BRIMSTONE_HEAD](https://wofsauge.github.io/IsaacDocs/rep/enums/EntityType.html#ENTITY_BRIMSTONE_HEAD)
- [ENTITY_WALL_HUGGER](https://wofsauge.github.io/IsaacDocs/rep/enums/EntityType.html#ENTITY_WALL_HUGGER)
- [ENTITY_GAPING_MAW](https://wofsauge.github.io/IsaacDocs/rep/enums/EntityType.html#ENTITY_GAPING_MAW)
- [ENTITY_BROKEN_GAPING_MAW](https://wofsauge.github.io/IsaacDocs/rep/enums/EntityType.html#ENTITY_BROKEN_GAPING_MAW)
- [ENTITY_POOP](https://wofsauge.github.io/IsaacDocs/rep/enums/EntityType.html#ENTITY_POOP)
- [ENTITY_MOVABLE_TNT](https://wofsauge.github.io/IsaacDocs/rep/enums/EntityType.html#ENTITY_MOVABLE_TNT)
- [ENTITY_QUAKE_GRIMACE](https://wofsauge.github.io/IsaacDocs/rep/enums/EntityType.html#ENTITY_QUAKE_GRIMACE)
- [ENTITY_BOMB_GRIMACE](https://wofsauge.github.io/IsaacDocs/rep/enums/EntityType.html#ENTITY_BOMB_GRIMACE)
- [ENTITY_SPIKEBALL](https://wofsauge.github.io/IsaacDocs/rep/enums/EntityType.html#ENTITY_SPIKEBALL)
- [ENTITY_DUSTY_DEATHS_HEAD](https://wofsauge.github.io/IsaacDocs/rep/enums/EntityType.html#ENTITY_DUSTY_DEATHS_HEAD)
- [ENTITY_BALL_AND_CHAIN](https://wofsauge.github.io/IsaacDocs/rep/enums/EntityType.html#ENTITY_BALL_AND_CHAIN)
- [ENTITY_GENERIC_PROP](https://wofsauge.github.io/IsaacDocs/rep/enums/EntityType.html#ENTITY_GENERIC_PROP)
- [ENTITY_FROZEN_ENEMY](https://wofsauge.github.io/IsaacDocs/rep/enums/EntityType.html#ENTITY_FROZEN_ENEMY)

ℹ️ This function returns charmed enemies, use the `filter` function to filter out any charmed enemies

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| ignoreVulnerability | boolean | If `true`, selects vulnerable and invulnerable enemies (such as Grimaces). Otherwise, only selects vulnerable enemies. |  | `false` |
| filter | function(enemy: [Entity](https://moddingofisaac.com/docs/rep/Entity.html), entityData: table): boolean | A function to filter out enemies that meet a certain condition. Takes the entity and the entity's data as parameters. Return true for the enemy to be included, false if not. |  |  |


**Returns**
| Type | Description |
| --- | --- |
| table | A table of enemies in the room as [Entities](https://moddingofisaac.com/docs/rep/Entity.html) |

**Example**
```lua
LootDeckAPI.ListEnemiesInRoom(false, function(entity, data) 
    return entity.HasFullHealth()
end) -- this function returns all enemies in the room that have full health
```

## ListBossesInRoom
Gets a table with every boss in the room.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| ignoreMiniBosses | boolean | If true, selects bosses and mini-bosses enemies (such as the Seven Deadly Sins). Otherwise, only selects bosses. |  | `false` |
| filter | function(enemy: [Entity](https://moddingofisaac.com/docs/rep/Entity.html), entityData: table): boolean | A function to filter out bosses that meet a certain condition. Takes the entity and the entity's data as parameters. Return true for the boss to be included, false if not. |  |  |


**Returns**
| Type | Description |
| --- | --- |
| table | A table of bosses in the room as [Entities](https://moddingofisaac.com/docs/rep/Entity.html) |

**Example**
```lua
LootDeckAPI.ListBossesInRoom(false, function(entity, data) 
    return entity.HasFullHealth()
end) -- this function returns all bosses in the room that have full health
```

## GetRandomEnemy
Gets a random enemy in the room, optionally tagging the enemy to force different enemy selections with multiple calls.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| rng | [RNG](https://moddingofisaac.com/docs/rep/RNG.html) | A custom RNG object for enemy selection |  | Loot Deck's RNG |
| tag | string | The selected enemy will not already have this `enemy:GetData()` tag and the tag will be set on the enemy if the enemy is chosen. |  |  |
| filter | function(enemy: [Entity](https://moddingofisaac.com/docs/rep/Entity.html), entityData: table): boolean | A function to filter out enemies that meet a certain condition. Takes the entity and the entity's data as parameters. Return true for the enemy to be included, false if not. |  |  |


**Returns**
| Type | Description |
| --- | --- |
| [Entity](https://moddingofisaac.com/docs/rep/Entity.html) | The selected enemy |

**Example**
```lua
LootDeckAPI.GetRandomEnemy(RNG(), "eggs", function(entity, data) 
    return entity.HasFullHealth()
end) -- this function returns a random enemy in the room with full health, and marks it with GetData()["eggs"] = true
```

## ClearChosenEnemies
Helper function for using [GetRandomEnemy](#GetRandomEnemy). Resets chosen enemy counter in case of multiple [GetRandomEnemy](#GetRandomEnemy) calls, for example with The Tower card.

**Parameters**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| tag | string | The tag used in [GetRandomEnemy](#GetRandomEnemy) to mark the enemies as "chosen" | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| integer | The number of enemies the tag was found and removed from |

**Example**

```lua
LootDeckAPI.ClearChosenEnemies("eggs") -- Clears the "eggs" tag from all room enemies
```

## StaggerSpawn
Runs a given function multiple times over the course of a given time interval. Usually used for spawning multiple entities over time.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| tag | string | A string tag to distinguish the stagger effect from any others. If this the data tag for `tag` is set to a number, the `callback` will be called `player:GetData()[tag]` times each occurrence | ✅ |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to run the function on | ✅ |
| interval | integer | The amount of time between function calls, in frames. (30 frames = 1 second) | ✅ |
| occurences | integer | The total amount of times the function will be called | ✅ |
| callback | function(counterTag: string, previousResult: any): any | The function to run every occurrence. `counterTag` is the data tag on the `player` that counts how many occurrences remain, and `previousResult` is the result of the previous call of callback (if the data tag for `tag` is greater than 1) | ✅ |
| onEnd | function | An optional function to run after StaggerSpawn is completed |  |  |
| noAutoDecrement | boolean | If `true` is passed, the spawn counter won't decrement automatically and will have to be decremented manually if you want it to end |  | `false` |


**Returns**
| Type | Description |
| --- | --- |

**Example**
```lua
local player = Isaac.GetPlayer(0)
LootDeckAPI.StaggerSpawn("eggs", player , 30, 5, function() 
    Isaac.Spawn(EntityType.ENTITY_EFFECT, EffectVariant.POOF01, 0, player.Position, Vector.Zero, nil)
end, function()
    Isaac.Spawn(EntityType.ENTITY_EFFECT, EffectVariant.PLAYER_CREEP_LEMON_MISHAP, 0, player.Position, Vector.Zero, nil)
end)
-- this function spawns a poof on the player 5 times every second, then makes a Lemon Mishap piss puddle on the ground
```

## StopStaggerSpawn
Helper for [StaggerSpawn](#StaggerSpawn). Call it manually after [StaggerSpawn](#StaggerSpawn) is complete to clear the relevant data tags off the player.

**Parameters**
| Name | Type | Description | Is Required? |
| --- | --- | --- | :---: |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to clear the tag from | ✅ |
| tag | string | The data tag to remove. This will be the same as `tag` in [StaggerSpawn](#StaggerSpawn) | ✅ |

**Returns**
| Type | Description |
| --- | --- |

**Example**
```lua
LootDeckAPI.StopStaggerSpawn(Isaac.GetPlayer(0), "eggs")
-- this function clears out the StaggerSpawn data tags from the previous example
```

## ForEachEntityInRoom
Runs a given function on each entity in the room.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| callback | function(entity: [Entity](https://moddingofisaac.com/docs/rep/Entity.html), entityData: table) | The function to run on each entity. Takes the currently selected entity and its data as parameters | ✅ |
| entityType | [EntityType](https://moddingofisaac.com/docs/rep/enums/EntityType.html) | Only runs the function on entities of this Type |  |  |
| entityVariant | integer | Only runs the function on entities of this Variant |  |  |
| entitySubType | integer | Only runs the function on entities of this SubType |  |  |
| extraFilters | function(entity: [Entity](https://moddingofisaac.com/docs/rep/Entity.html), entityData: table) | A function to filter out enemies that meet a certain condition. Return true for the enemy to be included, false if not. |  |  |

**Returns**
| Type | Description |
| --- | --- |

**Example**
```lua
LootDeckAPI.ForEachEntityInRoom(function(entity) 
    entity:Kill()
end, nil, nil, nil, function(entity)
    return entity:HasFullHealth()
end)
-- this function kills all entities in the room that are at full health.
```

## RemoveHitFamiliars
Removes all familiars of a given Variant with a given tag. Used for removing Holy Shield familiars granted by Holy Card after taking 1 hit.

**Parameters**
| Name | Type | Description | Is Required? |
| --- | --- | --- | :---: |
| hitTag | string | Familiars with this data tag will be removed | ✅ |
| variant | [FamiliarVariant](https://moddingofisaac.com/docs/rep/enums/FamiliarVariant.html) | The familiar variant to remove |  |

**Returns**
| Type | Description |
| --- | --- |

**Example**
```lua
LootDeckAPI.RemoveHitFamiliars("eggs", FamiliarVariant.BROTHER_BOBBY)
-- this function removes all Brother Bobby familiars who have been tagged with "eggs"
```

## Spawn
A custom [Spawn](https://wofsauge.github.io/IsaacDocs/rep/Isaac.html#spawn) function we use for pickups spawned by Loot Cards. Pickups spawned with this function won't be rerolled into Loot Cards when playing the "Gimme The Loot" challenge.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| type | [EntityType](https://moddingofisaac.com/docs/rep/enums/EntityType.html) | The type of entity to spawn | ✅ |
| variant | integer | The variant of entity to spawn |  | `0` |
| subType | integer | The subtype of entity to spawn |  | `0` |
| position | [Vector](https://moddingofisaac.com/docs/rep/Vector.html) | The position for the entity to spawn at | ✅ |
| velocity | [Vector](https://moddingofisaac.com/docs/rep/Vector.html) | The velocity for the entity to spawn at | ✅ |
| spawner | [Entity](https://moddingofisaac.com/docs/rep/Entity.html) | The spawner of the entity, if any |  |  |
| seed | integer | The seed for spawning the entity |  |  |


**Returns**
| Type | Description |
| --- | --- |
| [Entity](https://moddingofisaac.com/docs/rep/Entity.html) | The spawned entity |

**Example**
```lua
LootDeckAPI.Spawn(EntityType.ENTITY_PICKUP, PickupVariant.PICKUP_COIN, CoinSubType.COIN_PENNY, Isaac.GetPlayer(0).Position, Vector.Zero)
-- this function spawns a penny at the players position, even during the "Gimme The Loot" challenge
```

## SpawnEntity
Used for basic loot cards that spawn entities. Can specify the amount and any special effects that come with the spawn

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| player | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player spawning the entity | ✅ |
| type | [EntityType](https://moddingofisaac.com/docs/rep/enums/EntityType.html) | The type of entity to spawn | ✅ |
| variant | integer | The variant of entity to spawn |  | `0` |
| subType | integer | The subtype of entity to spawn |  | `0` |
| count | integer | The amount of entities to spawn |  | `1` |
| position | [Vector](https://moddingofisaac.com/docs/rep/Vector.html) | The position for the entity to spawn at |  | `player.Position` |
| sfx | [SoundEffect](https://moddingofisaac.com/docs/rep/enums/SoundEffect.html) | The SFX to play on spawn |  |  |
| effect | [EffectVariant](https://moddingofisaac.com/docs/rep/enums/EffectVariant.html) | The effect to create on spawn |  |  |
| effectCount | integer | The amount of effects to create |  | `1` |

**Returns**
| Type | Description |
| --- | --- |
| [SpawnedEntity](Loot-Deck-Types#SpawnedEntity) | A table with a list of the spawned effects and one with a list of spawned entities |

**Example**
```lua
LootDeckAPI.SpawnEntity(Isaac.GetPlayer(0), EntityType.ENTITY_PICKUP, PickupVariant.PICKUP_TAROTCARD, Card.CARD_FOOL, 10, SoundEffect.SOUND_FART, EffectVariant.POOP_EXPLOSION, 2)
-- This function spawns 10 fool cards, plays a fart sound, and creates 2 poop explosions
```

## GetEntityByInitSeed
Given an InitSeed, finds an entity in the room with a matching InitSeed.

**Parameters**
| Name | Type | Description | Is Required? |
| --- | --- | --- | :---: |
| initSeed | integer | The InitSeed of the desired entity | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| [Entity](https://moddingofisaac.com/docs/rep/Entity.html) | The entity with the matching InitSeed |
| `nil` | If no entities with the desired InitSeed are found |

**Example**
```lua
LootDeckAPI.GetEntityByInitSeed(94325761) -- returns the entity with the InitSeed 94325761, if any
```