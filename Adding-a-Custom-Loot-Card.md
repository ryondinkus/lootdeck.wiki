The Loot Deck API offers a single function to add a new loot card. The cool part is, adding one loot card through the API adds _two_ new loot cards: a regular loot card, __and__ a ✨holographic✨ loot card.

1. Make sure your mod is named so that it will be loaded **_after_** the Loot Deck mod.

2. To register a card with Loot Deck, see the example code:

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
local Descriptions = {
    en_us = "Is cooler than Lost Soul.",
    spa = "Is cooler than Lost Soul."
}
local WikiDescription = LootDeckHelpers.GenerateEncyclopediaPage("You already knowwwwwwwwwwwwwwwwwwwwwwwww")

local function MC_USE_CARD(_, c, p)
	print("poggie woggie")
end

LootDeckAPI.RegisterLootCard({
    Name = Name,
    Names = Names,
    Tag = Tag,
	Id = Id,
    Weight = Weight,
	Descriptions = Descriptions,
	WikiDescription = WikiDescription,
    callbacks = {
        {
            ModCallbacks.MC_USE_CARD,
            MC_USE_CARD,
            Id,
            true
        }
    }
})
```

3. Add two new cards to `content/pocketitems.xml`. One should be your regular loot card, and one should be the holographic version of it.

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

A few things to note:
- Your normal card should have the attribute `pickup` set to `904` and your holographic card should be set to `905`
- The names of each of your cards should be the same, but the `hud` attribute should be `Holographic {{normal_card_name}}`

4. 