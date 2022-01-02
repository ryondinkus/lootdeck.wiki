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
LootDeckAPI.ForEachEntityInRoom(FamiliarVariant.BROTHER_BOBBY, "eggs")
-- this function removes all Brother Bobby familiars who have been tagged with "eggs"
```