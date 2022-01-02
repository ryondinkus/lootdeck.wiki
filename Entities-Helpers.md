These are helper functions that relate to entities other than pickups and players.
## ClearChosens
Helper function for using FindRandomEnemy with noDupes. Resets chosen enemy counter in case of multiple FindRandomEnemy calls, for example with The Tower card.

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
Gets a table with every enemy in the room.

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
LootDeckAPI.ClearChosens(Isaac.GetPlayer(0).Position, false, function(entity, data) 
    return entity.HasFullHealth()
end) -- this function returns all enemies in the room that have full health
```

## ListEnemiesInRoom
Gets a table with every enemy in the room.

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
LootDeckAPI.ClearChosens(Isaac.GetPlayer(0).Position, false, function(entity, data) 
    return entity.HasFullHealth()
end) -- this function returns all enemies in the room that have full health
```