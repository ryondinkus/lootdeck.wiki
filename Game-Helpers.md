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

## GetSecretRoomDoorPosition

Gets the position of a still-hidden secret room door.

ℹ️ The doors are found in the order of the [DoorSlot](https://wofsauge.github.io/IsaacDocs/rep/enums/DoorSlot.html) enum, so multiple calls to this function will always return the same door unless the room has changed or a door has been revealed.

**Arguments**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| room | [Room](https://wofsauge.github.io/IsaacDocs/rep/Room.html) | The room to check |  | `Game():GetRoom()` |

**Returns**
| Type | Description |
| --- | --- |
| [Vector](https://wofsauge.github.io/IsaacDocs/rep/Vector.html) | The position of a found secret room door |
| `nil` | If no hidden secret room door is found |

**Example**
```lua
local secretRoomPosition = LootDeckAPI.GetSecretRoomDoorPosition()

if secretRoomPosition then
   Isaac.Explode(secretRoomPosition, Isaac.GetPlayer(0), 40)
end
```

## GetTintedRockPosition

Gets the position of a tinted rock in the room.

ℹ️ The tinted rocks are found in the order of the grid, so multiple calls to this function will always return the same tinted rock unless the rock has been removed.

**Arguments**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| room | [Room](https://wofsauge.github.io/IsaacDocs/rep/Room.html) | The room to check |  | `Game():GetRoom()` |

**Returns**
| Type | Description |
| --- | --- |
| [Vector](https://wofsauge.github.io/IsaacDocs/rep/Vector.html) | The position of a tinted rock |
| `nil` | If no tinted rock is found |

**Example**
```lua
local tintedRockPosition = LootDeckAPI.GetTintedRockPosition()

if tintedRockPosition then
   Isaac.Explode(tintedRockPosition, Isaac.GetPlayer(0), 40)
end
```

## AreTrinketsOnGround

Gets if there are any trinkets currently on the ground.

**Arguments**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |

**Returns**
| Type | Description |
| --- | --- |
| boolean | Whether or not there are any trinkets on the ground |

**Example**
```lua
LootDeckAPI.AreTrinketsOnGround() -- Returns true in a room with trinkets on the ground
```

## OpenAllDoors

Opens all doors in a room.

**Arguments**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| p | [EntityPlayer](https://wofsauge.github.io/IsaacDocs/rep/EntityPlayer.html) | The player to try to open the doors | ✅ |  |
| force | boolean | Whether or not to force the unlocking of locked doors (regardless of key amount) |  | `true` |
| revealSecretDoors | boolean | Whether or not to explode secret doors |  | `true` |
| room | [Room](https://wofsauge.github.io/IsaacDocs/rep/Room.html) | The room to open the doors in |  | `Game():GetRoom()` |

**Returns**
| Type | Description |
| --- | --- |

**Example**
```lua
LootDeckAPI.OpenAllDoors(Isaac.GetPlayer(0), true, false) -- Opens all doors, forcing the locked ones open and ignoring secret rooms
```

## IsFloorBossKilled

Gets if the final boss of the floor has been cleared.

**Arguments**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |

**Returns**
| Type | Description |
| --- | --- |
| boolean | Whether or not the final boss of the floor has been killed |

**Example**
```lua
LootDeckAPI.IsFloorBossKilled() -- Returns true if the final boss of the floor was killed
```

## IsInChallenge

Gets if the current run is a certain challenge.

ℹ️ `challengeName` is case sensitive.

**Arguments**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| challengeName | string | The name of the challenge to check | ✅ |  |

**Returns**
| Type | Description |
| --- | --- |
| boolean | Whether or not the current run is the challenge |

**Example**
```lua
LootDeckAPI.IsInChallenge("Gimme the Loot") -- Returns true only in the "Gimme the Loot" challenge
```