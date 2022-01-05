So you've added your own Loot Card, and now you want to give it a ✨Holographic✨ effect. Maybe you want it to something super unique and crazy! Or maybe you just want MC_USE_CARD to run twice. Either way, LootDeckAPI has you covered!

(You should probably check out [Adding a Custom Loot Card](https://github.com/basketini-jones/lootdeck/wiki/Adding-a-Custom-Loot-Card) before reading this)

There are three types of Holographic effects:

1. Running the USE_CARD callback twice on the same frame.
2. Running the USE_CARD callback twice, with a delay between uses.
3. Running an additional piece of code alongside USE_CARD, to create a unique Holographic effect.

## Method 1: Running USE_CARD twice

This is the most basic way to give your card a Holographic effect, and is also the easiest.

In the `USE_CARD` callback of your Loot Card's table, after you pass `Id`, pass `true`.

```lua
callbacks = {
    {
        ModCallbacks.MC_USE_CARD,
        MC_USE_CARD,
        Id,
        true
     },
}
```

This will let LootDeckAPI know to automatically call USE_CARD twice.

## Method 2: Running USE_CARD twice, on delay

This method is very similar to Method 1, but on a delay.

Do the same steps that you would for Method 1, but after passing `true`, pass the number of seconds you want the delay to last.

```lua
callbacks = {
    {
        ModCallbacks.MC_USE_CARD,
        MC_USE_CARD,
        Id,
        true,
        0.5
     },
}
```

This will run USE_CARD twice, with a half second delay between both calls.

## Method 3: Running additional code alongside USE_CARD

If your card doesn't stack with itself naturally, this method will allow you to hardcode your own duplicated interaction.

Unlike the last two Methods, this Method doesn't involve your Loot Card's table at all. In fact, it's very important that you **DON'T** pass `true` in the table.

Go to the function that runs on the USE_CARD callback. After the normal arguments for the function, add an argument called `shouldDouble`. This is a boolean that will be passed as true if the card is Holographic, and false otherwise.

```lua
local function MC_USE_CARD(_, c, p, f, shouldDouble)
    if shouldDouble then
        print("poggie woggie times two")
    else
	print("poggie woggie")
    end
end
```

With this setup, only the Holographic version of your card will print `poggie woggie times two`.