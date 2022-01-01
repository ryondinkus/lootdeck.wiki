Functions relating to saving, persisting, and loading data.

## SaveData

Saves data to Loot Deck's mod data file.

:warning: **This overwrites all existing contents and using this function directly will break functionality of the main Loot Deck mod.**

**Arguments**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| data | table | The data to save | ✅ |

**Returns**
| Type | Description |
| --- | --- |

**Example**
```lua
LootDeckAPI.SaveData({ myModData = "isCool" }) -- Saves to the current save file's .dat
```

## LoadData

Loads the currently stored Loot Deck data from the current save's .dat file.

**Arguments**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |

**Returns**
| Type | Description |
| --- | --- |
| table | The most recently persisted Loot Deck save data |
| `nil` | If no data is saved |

**Example**
```lua
local savedData = LootDeckAPI.LoadData()

assert(savedData.myModData == "isCool") -- Passes
```

## SaveKey

Sets a key to a value in the current save data, then persists the changes.

**Arguments**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| key | string | The key to set the value of | ✅ |
| value | any | The value to set the key to |  |

**Returns**
| Type | Description |
| --- | --- |

**Example**
```lua
LootDeckAPI.SaveKey("anotherCoolMod", "isSomehowCooler")

assert(LootDeckAPI.LoadData().anotherCoolMod == "isSomehowCooler") -- Passes
```

## LoadKey

Gets the value of a key from the saved data.

**Arguments**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| key | string | The key to get the value of | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| any | The value of the key |
| `nil` | If the key isn't found or doesn't exist |

**Example**
```lua
assert(LootDeckAPI.LoadKey("anotherCoolMod") == "isSomehowCooler") -- Passes
```

## FlattenEntityData

Converts any [Entity](https://wofsauge.github.io/IsaacDocs/rep/Entity.html) in a table recursively to a data structure that can be persisted and rehydrated by [RehydrateEntityData](#RehydrateEntityData).

**Arguments**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| data | table | A table usually containing entities that need to be persisted | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| table | The original table with all entities' data flattened |

**Example**
```lua
local myData = {
   Entity(),
   {
      main = Entity(),
      name = "My Entity"
   }
}

local flattenedData = LootDeckAPI.FlattenEntityData(myData)

-- Returns
-- {
--    {
--       savedType = "userdata",
--       initSeed = "<init_seed>"
--    },
--    {
--       main = {
--          savedType = "userdata",
--          initSeed = "<init_seed>"
--       },
--       name = "My Entity"
--    }
-- }
```

## RehydrateEntityData

Converts any entities flattened by [FlattenEntityData](#FlattenEntityData) back into an [Entity](https://wofsauge.github.io/IsaacDocs/rep/Entity.html). 

:warning: **If the entity does not exist within the current room when this function is called, it will be replaces with `nil`**

**Arguments**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| data | table | A table usually containing flattened entities | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| table | The original table with all entities' data rehydrated |

**Example**
```lua
local flattenedData = {
   {
      savedType = "userdata",
      initSeed = "<init_seed>"
   },
   {
      main = {
         savedType = "userdata",
         initSeed = "<init_seed>"
      },
      name = "My Entity"
   }
}

local rehydratedData = LootDeckAPI.RehydrateEntityData(flattenedData )

-- Returns
-- {
--    Entity(),
--    {
--       main = nil, (entity didn't exist anymore)
--       name = "My Entity"
--    }
-- }
```

## SaveGame

Saves each players' Loot Deck data, as well as each familiars' data, to the Loot Deck mod's .dat file.

**Arguments**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |

**Returns**
| Type | Description |
| --- | --- |

**Example**
```lua
LootDeckAPI.SaveGame() -- Used on exit
```