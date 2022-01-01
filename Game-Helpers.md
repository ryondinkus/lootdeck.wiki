## AreEnemiesInRoom

Gets whether or not there are any alive enemies in the room.

**Arguments**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| room | [Room](https://wofsauge.github.io/IsaacDocs/rep/Room.html) | The room to check |  | `Game():GetRoom()` |

**Returns**
| Type | Description |
| --- | --- |
| boolean | Whether or not there are any enemies in the room |

**Example**
```lua
LootDeckAPI.AreEnemiesInRoom() -- Returns true if in a non-cleared room
```