⚠️ These functions are used to render Loot Deck's custom card HUD and animations. They are probably not very useful for outside use, but they are exposed to allow for further customization.

## CreateSprite

Creates a new [Sprite](https://wofsauge.github.io/IsaacDocs/rep/Sprite.html).

**Arguments**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| animationPath | [String](https://www.lua.org/pil/2.4.html) | The path to the `.anm2` file | ✅ |
| spritesheetPath | [String](https://www.lua.org/pil/2.4.html) | The path to a spritesheet to replace |  |
| animationName | [String](https://www.lua.org/pil/2.4.html) | The name of the animation to start on |  |

**Returns**
| Type | Description |
| --- | --- |
| [Sprite](https://wofsauge.github.io/IsaacDocs/rep/Sprite.html) | An initialized sprite |

**Example**
```lua
LootDeckAPI.CreateSprite("gfx/ui/hud.amn2", "gfx/ui/hud.png", "HoloShimmer") -- Creates a sprite, replacing the default spritesheet and playing the "HoloShimmer" animation
```

## GetHUDPositionForCard

Gets the correct card HUD position vector for the specified player, accounting for HUD offset. If the second argument `sprite` is included, it will be resized to half size if the player is 2nd, 3rd, or 4th player.

**Arguments**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| p | [EntityPlayer](https://wofsauge.github.io/IsaacDocs/rep/EntityPlayer.html) | The player holding the card | ✅ |
| sprite | [Sprite](https://wofsauge.github.io/IsaacDocs/rep/Sprite.html) | The sprite to resize |  |

**Returns**
| Type | Description |
| --- | --- |
| [Vector](https://wofsauge.github.io/IsaacDocs/rep/Vector.html) | The screen position to render a card at |

**Example**
```lua
local cardHudVector = LootDeckAPI.GetHUDPositionForCard(Isaac.GetPlayer(0)) -- Returns a bottom right position where the first player's card would show
```

## CreateCardAnimation

If `animationContainer` argument is empty, then a new sprite will be created, otherwise `animationContainer` will be returned.

**Arguments**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| animationContainer | [LootCardAnimation](Loot-Deck-Types#lootcardanimation) | A possible existing lootcard animation |  |
| animationPath | [String](https://www.lua.org/pil/2.4.html) | The path to the `.anm2` file | ✅ |
| animationName | [String](https://www.lua.org/pil/2.4.html) | The name of the animation to start on |  |
| callback | [Function](https://www.lua.org/pil/2.6.html)(animationContainer: [LootCardAnimation](Loot-Deck-Types#lootcardanimation)) | Called if the `animationContainer` was empty and was replaced |  |

**Returns**
| Type | Description |
| --- | --- |
| [Vector](https://wofsauge.github.io/IsaacDocs/rep/Vector.html) | The screen position to render a card at |

**Example**
```lua
local cardHudVector = LootDeckAPI.GetHUDPositionForCard(Isaac.GetPlayer(0)) -- Returns a bottom right position where the first player's card would show
```