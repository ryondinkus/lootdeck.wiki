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
| Callbacks | table<Callback>

    callbacks = {
        {
            ModCallbacks.MC_USE_CARD,
            MC_USE_CARD,
            Id
        },
        {
            ModCallbacks.MC_POST_NEW_ROOM,
            MC_POST_NEW_ROOM
        }
    }

## Callback
**Properties**
| Name | Type | Description |
| --- | --- | --- |
| 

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