## Description
Sets a value in a table, supporting dot notation for nested values.

## Parameters
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| t | [Table](https://www.lua.org/pil/2.5.html) | The table to set the value in | ✅ |
| key | [String](https://www.lua.org/pil/2.4.html) | The key to set | ✅ |
| value | Any | The value to set the key to |  | [Nil](https://www.lua.org/pil/2.1.html) |

## Returns
| Type | Description |
| --- | --- |
| [Nil](https://www.lua.org/pil/2.1.html) |  |

## Example

```lua
local people = {
   brian = {
      name = "Brian",
      age = 69,
      height = 6.9
   },
   kelly = {
      name = "Kelly",
      age = 21,
      height = 4.2
   }
}

LootDeckAPI.SetNestedValue(people, "brian.age", 42)

assert(people.brian.age == 42) -- Passes
```