The process for making a Loot Card is very similar to the process for making a normal card, but with a few extra steps to make sure our mod recognizes your custom card as a Loot Card.

## Part 1: Mod Folder Setu[p](https://mootball.ryanspenis.com/)

Your mod folder should be set up mostly the same as usual, with a couple differences to ensure it works with our API.

1. In `metadata.xml`, change the `<name>` tag to something that comes after `Loot Deck` alphabetically. This will make it so that our mod loads first. Since the game loads mods that start with capital letters first, a good way to ensure this is to make your mod name all lowercase.

2. In `resources/gfx/ui/`, create a folder called `lootcard_fronts`. This is where you'll store the .PNGs for your Loot Card fronts.

## Part 2: pocketitems.xml

Add two new cards to `content/pocketitems.xml`. One should be your regular loot card, and one should be the holographic version of it.

```xml
<pocketitems>
     ...
	<card name="Loster Soul"
        	description="u up?"
        	hud="Loster Soul"
		type="special"
		mimiccharge="1"
		pickup="904"
	/>
	<card name="Loster Soul"
		description="u up?"
		hud="Holographic Loster Soul"
		type="special"
		mimiccharge="1"
		pickup="905"
	/>
     ...
</pocketitems>
```

Some extra notes:
- The `name` of each of your cards should be the same, but the `hud` attribute should be `Holographic {{normal_card_name}}`
- The `type` attribute must always be `"special"`
- Your normal card should have the attribute `pickup` set to `904` and your holographic card should be set to `905`

## Part 3: LUA

The Loot Deck API offers a single function to add a new loot card. The cool part is, adding one loot card through the API adds _two_ new loot cards: a regular loot card, __and__ a ✨holographic✨ loot card.

To register a card with Loot Deck, see the example code below.

```lua
-- These are all of the translations for your card's name
local Names = {
    en_us = "Cool New Loot Card",
    spa = "Genial Nueva Tarjeta de Botín"
}

-- This is the main (normally English) name for your card
local Name = Names.en_us

-- This is a unique identifier for your card, usually a camel case representation of your card's name
local Tag = "coolNewLootCard"

-- This is the id of your card
local Id = Isaac.GetCardIdByName(Name)

-- This is the weight of your card, used to change how often the loot card will be naturally spawned
local Weight = 1

-- These are the EID descriptions for your card. As with names, you can add multiple translations.
local Descriptions = {
    en_us = "Is cooler than Lost Soul.",
    spa = "Is cooler than Lost Soul."
}

-- This is where all of the functions specific to your card effect go
local function MC_USE_CARD(_, c, p)
	print("poggie woggie")
end

-- Create a table that stores all of your card's attributes and functions in this structure
local lootCard = {
    Name = Name,
    Names = Names,
    Tag = Tag,
    Id = Id,
    Weight = Weight,
    Descriptions = Descriptions,
    callbacks = {
        {
            ModCallbacks.MC_USE_CARD,
            MC_USE_CARD,
            Id,
            true
        }
    }
}

-- Finally, pass the table through this function, and it will be registered!
LootDeckAPI.RegisterLootCard(lootCard)
```
Some extra notes:

- The `callbacks` field in `lootCard` is another table, which stores all of your card's callbacks. To add a callback to this list, structure it like this:

```lua
callbacks = {
    -- Every callback gets put into its own table
    {
        ModCallbacks.MC_USE_CARD, -- The enumeration for the callback to use
        MC_USE_CARD, -- The function to run on the callback
        Id, -- Any optional arguments that the callback takes
        true -- Boolean value, for Holographic card functionality. If true, the Holographic version of this card 
             -- will automatically run its USE_CARD callback twice on use. See Making Holographic Effects for more information.
     },
     -- Additional callbacks get listed in no particular order
     {
        ModCallbacks.MC_POST_NEW_ROOM,
        MC_POST_NEW_ROOM
     }
}
```

## Part 4: Card Fronts

Now that your card functionality is fully implemented, all it needs is a graphic! 

1. Create your card front in the same way you'd make any other card front. For Loot Card templates, see Additional Resources.

2. Save your card front as a PNG. You **MUST** make the filename the same as card's `Tag` (as seen in Part 3), otherwise LootDeckAPI won't be able to find your graphic!

3. Put the card front into `resources/gfx/ui/lootcard_fronts`.

Some extra notes:
- If you're making multiple Loot Cards, all of their card fronts must be separate files.