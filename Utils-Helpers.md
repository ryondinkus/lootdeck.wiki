These are general, not Binding of Isaac specific helper functions.

[test](#TableContains)

## ConvertBitSet64ToBitSet128

Converts a BitSet64 to a BitSet128. Used in BOI for [tear flags](https://wofsauge.github.io/IsaacDocs/rep/enums/TearFlags.html)

**Arguments**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| x | BitSet64 | The BitSet to convert | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| BitSet128 | The converted BitSet |

**Example**
```lua
LootDeckAPI.ConvertBitSet64ToBitSet128(2) -- Returns BitSet128: 00..004
```

## TableContains

Checks if a table contains an element.

**Arguments**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| t | [Table](https://www.lua.org/pil/2.5.html) | The table to search for the element in | ✅ |
| element | Any | The element to search for | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| [Boolean](https://www.lua.org/pil/2.2.html) | Whether or not the element was found |

**Example**
```lua
local bruce = { name = "Bruce", age = 69 }

LootDeckAPI.TableContains(bruce, "Bruce") -- Returns true

LootDeckAPI.TableContains(bruce, "Taylor") -- Returns false
```

## LengthOfTable

Gets the length of an unordered (dictionary-like) table. This is a replacement for using `#myTable`, since it doesn't work on a non-array-like table.

**Arguments**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| t | [Table](https://www.lua.org/pil/2.5.html) | The table to get the length of | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| [Number](https://www.lua.org/pil/2.3.html) | The number of fields in the table |

**Example**

```lua
local ages = {
   bruce = 69,
   allie = 420,
   edmund = 1
}

LootDeckAPI.LengthOfTable(ages) -- Returns 3
```

## Sign

Gets the sign of a number (negative or positive)

**Arguments**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| x | [Number](https://www.lua.org/pil/2.3.html) | The number to get the sign of | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| [Number](https://www.lua.org/pil/2.3.html) | If the number is negative, it will return `-1`, if it is positive it will return `1`, and if it is 0 it will return `0` |

**Example**

```lua
LootDeckAPI.Sign(-69) -- Returns -1

LootDeckAPI.Sign(420) -- Returns 1

LootDeckAPI.Sign(0) -- Returns 0
```

## SetNestedValue

Sets a value in a table, supporting dot notation for nested values.

**Arguments**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| t | [Table](https://www.lua.org/pil/2.5.html) | The table to set the value in | ✅ |
| key | [String](https://www.lua.org/pil/2.4.html) | The key to set | ✅ |
| value | Any | The value to set the key to |  | [Nil](https://www.lua.org/pil/2.1.html) |

**Returns**
| Type | Description |
| --- | --- |
| [Nil](https://www.lua.org/pil/2.1.html) |  |

**Example**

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

## IsArray

Checks whether a function is an array-like table.

**Arguments**
| Name | Type | Description | Is Required? | 
| --- | --- | --- | :---: |
| t | [Table](https://www.lua.org/pil/2.5.html) | The table to check | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| [Boolean](https://www.lua.org/pil/2.2.html) | Whether or not the table is an array-like table |

**Example**

```lua
local arrayLikeTable = {
   0,
   1,
   2
}

local dictLikeTable = {
   name = "Jerry",
   age = 10
}

LootDeckAPI.IsArray(arrayLikeTable) -- Returns true
LootDeckAPI.IsArray(dictLikeTable) -- Returns false
```

## RunRandomFunction

Has an equally random chance of running any of the functions that are passed into it.

**Arguments**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| rng | [RNG](https://wofsauge.github.io/IsaacDocs/rep/RNG.html) | An RNG object to choose the function |  | Loot Deck's RNG |
| shouldDouble | [Boolean](https://www.lua.org/pil/2.2.html) | Whether or not to run the selected function twice |  | `false` |
| ...functions | [Function](https://www.lua.org/pil/5.html) | Any number of functions to randomly choose from | ✅ |

**Returns**
| Type | Description |
| --- | --- |
| Any | The response from the only (or second, if doubled) call of the function |

**Example**

```lua
function one()
   print("One")
   return 1
end

function two()
   print("Two")
   return 2
end

function three()
   print("Three")
   return 3
end

LootDeckAPI.RunRandomFunction(RNG(), false, one, two, three) -- Prints either "One", "Two", or "Three" and returns 1, 2, or 3 respectively

LootDeckAPI.RunRandomFunction(RNG(), true, one, two, three) -- Prints either "One One", "Two Two", or "Three Three" and returns 1, 2, or 3 respectively
```

## PercentageChance

Calculates a percentage chance and returns `true` or `false` whether or not a random number falls in that chance.

**Arguments**
| Name | Type | Description | Is Required? | Default |
| --- | --- | --- | :---: | --- |
| percent | [Number](https://www.lua.org/pil/2.3.html) | A percent chance, normally 0 through 100 | ✅ |
| max | [Number](https://www.lua.org/pil/2.3.html) | The maximum percentage the `percent` argument |  | 100 |
| rng | [RNG](https://wofsauge.github.io/IsaacDocs/rep/RNG.html) | An RNG object |  | Loot Deck's RNG |

**Returns**
| Type | Description |
| --- | --- |
| [Boolean](https://www.lua.org/pil/2.2.html) | Whether or not the random number was inside the chance |

**Example**

```lua
LootDeckAPI.PercentageChance(25) -- Returns true ~25% of the time

LootDeckAPI.PercentageChance(25 * 2, 35) -- Returns true ~35% of the time since the `max` argument caps the `percent`
```