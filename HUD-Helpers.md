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