These are helper functions that relate to entities other than pickups and players.
## ClearChosens
Helper function for using [FindRandomEnemy](#FindRandomEnemy) with noDupes. Resets chosen enemy counter in case of multiple FindRandomEnemy calls, for example with The Tower card.

**Parameters**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| pos | [Vector](https://moddingofisaac.com/docs/rep/Vector.html) | The center of the radius to check for enemies, usually the player position | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| [Nil](https://www.lua.org/pil/2.1.html) |  |

**Example**

```lua
LootDeckAPI.ClearChosens(Isaac.GetPlayer(0).Position) -- Clears the chosen tag from all room enemies
```

## ListEnemiesInRoom
Gets a table with every enemy in the room, including bosses.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| pos | [Vector](https://moddingofisaac.com/docs/rep/Vector.html) | The center of the radius to check for enemies, usually the player position | ✅ |
| ignoreVulnerability | [Boolean](https://www.lua.org/pil/2.2.html)| If true, selects vulnerable and invulnerable enemies (such as Grimaces). Otherwise, only selects vulnerable enemies. |  | false |
| filter | [Function](https://www.lua.org/pil/5.html)| A function to filter out enemies that meet a certain condition. Takes the entity and the entity's data as parameters. Return true for the enemy to be included, false if not. |  | nil |


**Returns**
| Type | Description |
| --- | --- |
| [Table](https://www.lua.org/pil/2.5.html) | A table of enemies in the room as [Entities](https://moddingofisaac.com/docs/rep/Entity.html) |

**Example**
```lua
LootDeckAPI.ListEnemiesInRoom(Isaac.GetPlayer(0).Position, false, function(entity, data) 
    return entity.HasFullHealth()
end) -- this function returns all enemies in the room that have full health
```

## ListBossesInRoom
Gets a table with every boss in the room.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| pos | [Vector](https://moddingofisaac.com/docs/rep/Vector.html) | The center of the radius to check for bosses, usually the player position | ✅ |
| ignoreMiniBosses | [Boolean](https://www.lua.org/pil/2.2.html)| If true, selects bosses and mini-bosses enemies (such as the Seven Deadly Sins). Otherwise, only selects bosses. |  | false |
| filter | [Function](https://www.lua.org/pil/5.html)| A function to filter out bosses that meet a certain condition. Takes the entity and the entity's data as parameters. Return true for the boss to be included, false if not. |  | nil |


**Returns**
| Type | Description |
| --- | --- |
| [Table](https://www.lua.org/pil/2.5.html) | A table of bosses in the room as [Entities](https://moddingofisaac.com/docs/rep/Entity.html) |

**Example**
```lua
LootDeckAPI.ListBossesInRoom(Isaac.GetPlayer(0).Position, false, function(entity, data) 
    return entity.HasFullHealth()
end) -- this function returns all bosses in the room that have full health
```

## FindRandomEnemy
Gets a table with every enemy in the room, including bosses.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| pos | [Vector](https://moddingofisaac.com/docs/rep/Vector.html) | The center of the radius to check for enemies, usually the player position | ✅ |
| rng| [RNG](https://moddingofisaac.com/docs/rep/RNG.html) | The RNG object for enemy selection | ✅ |
| tag | [String](https://www.lua.org/pil/2.4.html) | The selected enemy will be marked with a GetData() tag of the passed string |  | nil |
| filter | [Function](https://www.lua.org/pil/5.html) | A function to filter out enemies that meet a certain condition. Takes the entity and the entity's data as parameters. Return true for the enemy to be included, false if not. |  | nil |


**Returns**
| Type | Description |
| --- | --- |
| [Entity](https://moddingofisaac.com/docs/rep/Entity.html) | The selected enemy |

**Example**
```lua
LootDeckAPI.FindRandomEnemy(Isaac.GetPlayer(0).Position, RNG(), "eggs", function(entity, data) 
    return entity.HasFullHealth()
end) -- this function returns a random enemy in the room with full health, and marks it with GetData()[eggs] = true
```

## StaggerSpawn
Runs a given function multiple times over the course of a given time interval. Usually used for spawning multiple entities over time.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| key | [String](https://www.lua.org/pil/2.4.html) | A string tag to distinguish the stagger effect from any others | ✅ |
| p | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player to run the function on | ✅ |
| interval | integer | The amount of time between function calls, in frames. (30 frames = 1 second) | ✅ |
| occurences[sic | integer | The total amount of times the function is called | ✅ |
| callback | [Function](https://www.lua.org/pil/5.html) | The function to run every occurrence. Noah is gonna tell me what the parameters for this function are later | ✅ |
| onEnd | [Function](https://www.lua.org/pil/5.html) | An optional function to run after StaggerSpawn is completed. Takes the player as a parameter. |  | nil |
| noAutoDecrement | integer | If `1` is passed, the spawn counter won't decrement automatically, and will have to be decremented manually if you want it to end. |  | nil |


**Returns**
| Type | Description |
| --- | --- |
| [Nil](https://www.lua.org/pil/2.1.html) |  |

**Example**
```lua
LootDeckAPI.StaggerSpawn("eggs", Isaac.GetPlayer(0), 30, 5, function(player) 
    Isaac.Spawn(EntityType.ENTITY_EFFECT, EffectVariant.POOF01, 0, player.Position, Vector.Zero, nil)
end, function(player)
    Isaac.Spawn(EntityType.ENTITY_EFFECT, EffectVariant.PLAYER_CREEP_LEMON_MISHAP, 0, player.Position, Vector.Zero, nil)
end)
-- this function spawns a poof on the player 5 times every second, then makes a Lemon Mishap piss puddle on the ground
```

## ClearStaggerSpawn
Helper for [StaggerSpawn](#StaggerSpawn). Call it manually after StaggerSpawn is complete to clear the relevant data tags off the player.

**Parameters**
| Name | Type | Description | Is Required? |
| --- | --- | --- | :---: |
| tag | [String](https://www.lua.org/pil/2.4.html) | The string name for the data tags to remove. This will be the same as `key` in `StaggerSpawn` | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| [Nil](https://www.lua.org/pil/2.1.html) |  |

**Example**
```lua
LootDeckAPI.StaggerSpawn("eggs")
-- this function clears out the StaggerSpawn data tags from the previous example
```

## ForEachEntityInRoom
Runs a given function on each entity in the room.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| callback( [Entity](https://moddingofisaac.com/docs/rep/Entity.html) entity ) | [Function](https://www.lua.org/pil/5.html) | The function to run on each entity. Takes the currently selected entity as a parameter | ✅ |
| entityType | [EntityType](https://moddingofisaac.com/docs/rep/enums/EntityType.html) | Only runs the function on entities of this Type |  | nil |
| entityVariant | integer | Only runs the function on entities of this Variant |  | nil |
| entitySubType | integer | Only runs the function on entities of this SubType |  | nil |
| extraFilters( [Entity](https://moddingofisaac.com/docs/rep/Entity.html) entity ) | [Function](https://www.lua.org/pil/5.html) | A function to filter out enemies that meet a certain condition. Return true for the enemy to be included, false if not. |  | nil |

**Returns**
| Type | Description |
| --- | --- |
| [Nil](https://www.lua.org/pil/2.1.html) |  |

**Example**
```lua
LootDeckAPI.ForEachEntityInRoom(function(entity) 
    entity:Kill()
end, nil, nil, nil, function(entity)
    entity:HasFullHealth
end)
-- this function kills all entities in the room that are at full health.
```

## RemoveHitFamiliars
Removes all familiars of a given Variant with a given tag. Used for removing Holy Shield familiars granted by Holy Card after taking 1 hit.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| id | [FamiliarVariant](https://moddingofisaac.com/docs/rep/enums/FamiliarVariant.html) | The familiar variant to remove |  | nil |
| hitTag | [String](https://www.lua.org/pil/2.4.html) | Familiars with this data tag will be removed | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| [Nil](https://www.lua.org/pil/2.1.html) |  |

**Example**
```lua
LootDeckAPI.RemoveHitFamiliars(FamiliarVariant.BROTHER_BOBBY, "eggs")
-- this function removes all Brother Bobby familiars who have been tagged with "eggs"
```

## Spawn
A custom Spawn() function we use for pickups spawned by Loot Cards. Pickups spawned with this function won't be rerolled into Loot Cards when playing the "Gimme The Loot" challenge.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| type | [EntityType](https://moddingofisaac.com/docs/rep/enums/EntityType.html) | The type of entity to spawn | ✅ |
| variant | integer | The variant of entity to spawn |  | nil |
| subType | integer | The subtype of entity to spawn |  | nil |
| position | [Vector](https://moddingofisaac.com/docs/rep/Vector.html) | The position for the entity to spawn at | ✅ |
| velocity | [Vector](https://moddingofisaac.com/docs/rep/Vector.html) | The velocity for the entity to spawn at | ✅ |
| spawner | [Entity](https://moddingofisaac.com/docs/rep/Entity.html) | The spawner of the entity, if any |  | nil |
| seed | int | The seed for spawning the entity |  | nil |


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
| p | [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html) | The player spawning the entity | ✅ |
| spawnType | [EntityType](https://moddingofisaac.com/docs/rep/enums/EntityType.html) | The type of entity to spawn | ✅ |
| spawnVariant | integer | The variant of entity to spawn |  | nil |
| spawnSubtype | integer | The subtype of entity to spawn |  | nil |
| uses | integer | The amount of entities to spawn |  | 1 |
| position | [Vector](https://moddingofisaac.com/docs/rep/Vector.html) | The position for the entity to spawn at |  | p.Position |
| sound | [SoundEffect](https://moddingofisaac.com/docs/rep/enums/SoundEffect.html) | The SFX to play on spawn |  | nil |
| effect | [EffectVariant](https://moddingofisaac.com/docs/rep/enums/EffectVariant.html) | The effect to create on spawn |  | nil |
| effectAmount | integer | The amount of effects to create |  | 1 |

**Returns**
| Type | Description |
| --- | --- |
| [Table](https://www.lua.org/pil/2.5.html) | A table with two sub-tables. Table 1 has a list of spawned [EffectVariants](https://moddingofisaac.com/docs/rep/enums/EffectVariant.html), and Table 2 has a list of spawned [Entities](https://moddingofisaac.com/docs/rep/Entity.html). |

**Example**
```lua
LootDeckAPI.SpawnEntity(Isaac.GetPlayer(0), EntityType.ENTITY_PICKUP, PickupVariant.PICKUP_TAROTCARD, Card.CARD_FOOL, 10, SoundEffect.SOUND_FART, EffectVariant.POOP_EXPLOSION, 2)
-- This function spawns 10 fool cards, plays a fart sound, and creates 2 poop explosions
```

## GetEntityByInitSeed
Given an InitSeed, finds an entity in the room with a matching InitSeed.

**Parameters**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| initSeed | integer | The InitSeed of the desired entity | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| [Entity](https://moddingofisaac.com/docs/rep/Entity.html) | The entity with the matching InitSeed |
| [Nil](https://www.lua.org/pil/2.1.html) | If no entities with the desired InitSeed are found |

**Example**
```lua
LootDeckAPI.GetEntityByInitSeed(94325761) -- returns the entity with the InitSeed 94325761, if any
```