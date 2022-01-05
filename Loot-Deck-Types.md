## LootCard

**Properties**
| Name | Type | Description |
| --- | --- | --- |
| Name | string | The name of the card |
| Names | [Translation]() | The translations for the name of the card |
| Tag | string | A unique representation for your card (usually a camel case version of the name) |
| Id | integer | The id of the card, usually gotten using [GetCardIdByName](https://wofsauge.github.io/IsaacDocs/rep/Isaac.html#getcardidbyname) |
| Weight | number | The weight of the card, which affects the natural spawning rates of the card compared to other cards |
| Descriptions | [Translation]() | The descriptions of the card to be shown in [External Item Descriptions](https://github.com/wofsauge/External-Item-Descriptions) |
| Callbacks | table\<[Callback](#Callback)\> | All of the callbacks related to the card |

## Callback
**Properties**
| Type | Description |
| --- | --- |
| [ModCallbacks](https://wofsauge.github.io/IsaacDocs/rep/enums/ModCallbacks.html) | The enum of the mod callback |
| function(...[ModCallbacks](https://wofsauge.github.io/IsaacDocs/rep/enums/ModCallbacks.html) args) | The function to run for that mod callback |
| ...[ModCallbacks](https://wofsauge.github.io/IsaacDocs/rep/enums/ModCallbacks.html) optional args | As many optional arguments as the mod callback will take |

**Example**
```lua

local function MC_POST_NEW_ROOM()
   print("Entered a new room")
end

-- This callback doesn't take any optional arguments and doesn't have any function arguments, so it just needs the enum and the callback function
local normalCallback = {
   ModCallbacks.MC_POST_NEW_ROOM,
   MC_POST_NEW_ROOM
}

-- ==================================

local function MC_POST_PLAYER_INIT(_, playerEntity)
   print("Player "..playerEntity.InitSeed.." was initialized")
end

-- This callback has an optional argument (PlayerVariant) and has function arguments (playerEntity)
local normalCallback = {
   ModCallbacks.MC_POST_PLAYER_INIT,
   MC_POST_PLAYER_INIT,
   0
}
```

## LootCardAnimation

**Properties**
| Name | Type |
| --- | --- |
| sprite | [Sprite](https://wofsauge.github.io/IsaacDocs/rep/Sprite.html) |
| frameCount | [Number](https://www.lua.org/pil/2.3.html) |

## FlattenedEntity

**Properties**
| Name | Type |
| --- | --- |
| initSeed | integer |
| _type | string |

## SpawnedEntity

**Properties**
| Name | Type | Description |
| --- | --- | --- |
| effects | table\<[Entities](https://moddingofisaac.com/docs/rep/Entity.html)\> | A table of all of the effects spawned by the [SpawnEntity](Entities-Helpers#SpawnEntity) function |
| entities | table\<[Entities](https://moddingofisaac.com/docs/rep/Entity.html)\> | A table of all of the entities spawned by the [SpawnEntity](Entities-Helpers#SpawnEntity) function |