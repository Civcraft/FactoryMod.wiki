1.8 completely rewrote the rules on anvil and enchanting tables. In an effort to keep costs experience related (and not involve the lapis cost), enchantment tables are disabled and a brand new set of factories are the only means to enchant tools, weapons, and armor. 

For the anvil cost changes, see the [reset factory](reset-factory) which is designed to help maintain the approximate status quo of high tier tools being sustained indefinitely.

For enchanting, instead of enchantment tables the following factories and recipes allow the creation of enchanted tools. They are meant to be used alongside the more efficient [equipment production factories](home#equipment) that have long been in place.

#Index of Factories and Recipes

1. [Tools](#tools)
    1. [Wood Tools](#wood-tools)
    1. [Iron Tools](#iron-tools)
    1. [Diamond Tools](#diamond-tools)
    1. [Deterministic Tools](#deterministic-tools)
1. [Weapons](#weapons)
    1. [Wood Weapons](#wood-weapons)
    1. [Iron Weapons](#iron-weapons)
    1. [Diamond Weapons](#diamond-weapons)
    1. [Deterministic Weapons](#deterministic-weapons)
1. [Armor](#armor)
    1. [Leather Armor](#leather-armor)
    1. [Iron Armor](#iron-armor)
    1. [Diamond Armor](#diamond-armor)
    1. [Deterministic Armor](#deterministic-armor)

#Tools
New factories for enchanting tools. For each factory, the creation costs, repair costs, and cost of each type of enchantment is listed, including the probabilities of getting a particular enchantment. Note that each factory ensures at least one enchantment is applied to each input, and contradicting/incompatible enchantments will not be applied.

##Wood Tools

**Random Wooden Tool Factory** - _Create_ with 96 Sticks

_Repair_: 9 Sticks

_Create Wooden Pickaxe_:

    Input
        - 1 Wooden Pickaxe
        - 2 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Enchanted Wooden Pickaxe

    Possible Enchantments (can have multiple, will have at least one)
        Efficiency 4 - 10%
        Efficiency 3 - 2%
        Unbreaking 3 - 8%
        Silk Touch - 2%
        Fortune 3 - 42%
        Fortune 2 - 36%

_Create Wooden Spade_:

    Input
        - 1 Wooden Spade
        - 2 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Enchanted Wooden Spade

    Possible Enchantments (can have multiple, will have at least one)
        Efficiency 4 - 10%
        Efficiency 3 - 2%
        Unbreaking 3 - 8%
        Silk Touch - 2%
        Fortune 3 - 42%
        Fortune 2 - 36%

_Create Wooden Axe_:

    Input
        - 1 Wooden Axe
        - 2 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Enchanted Wooden Axe

    Possible Enchantments (can have multiple, will have at least one)
        Efficiency 4 - 10%
        Efficiency 3 - 2%
        Unbreaking 3 - 8%
        Silk Touch - 2%
        Fortune 3 - 42%
        Fortune 2 - 36%

_Create Fishing Rod_:

    Input
        - 1 Fishing Rod
        - 1 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Enchanted Wooden Spade

    Possible Enchantments (can have multiple, will have at least one)
        Unbreaking 3 - 57%
        Lure 3 - 6%
        Lure 2 - 16%
        Luck of the Sea 3 - 5%
        Luck of the Sea 2 - 16%

##Iron Tools

**Random Iron Tool Factory** - _Create_ with 96 Iron Blocks

_Repair_: 9 Iron Block

_Create Iron Pickaxe_:

    Input
        - 1 Iron Pickaxe
        - 2 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Enchanted Iron Pickaxe

    Possible Enchantments
        Efficiency 4 - 10%
        Efficiency 3 - 2%
        Unbreaking 3 - 8%
        Silk Touch - 2%
        Fortune 3 - 42%
        Fortune 2 - 36%

_Create Iron Spade_:

    Input
        - 1 Iron Spade
        - 2 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Iron Spade

    Possible Enchantments
        Efficiency 4 - 10%
        Efficiency 3 - 2%
        Unbreaking 3 - 8%
        Silk Touch - 2%
        Fortune 3 - 42%
        Fortune 2 - 36%

_Create Iron Axe_:

    Input
        - 1 Iron Axe
        - 2 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Iron Axe

    Possible Enchantments
        Efficiency 4 - 10%
        Efficiency 3 - 2%
        Unbreaking 3 - 8%
        Silk Touch - 2%
        Fortune 3 - 42%
        Fortune 2 - 36%

##Diamond Tools

**Random Diamond Tool Factory** - _Create_ with 96 Emerald Blocks

_Repair_: 18 Emerald Blocks

_Create Diamond Pickaxe_:

    Input
        - 1 Diamond Pickaxe
        - 2 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Enchanted Diamond Pickaxe

    Possible Enchantments
        Efficiency 4 - 10%
        Efficiency 3 - 2%
        Unbreaking 3 - 8%
        Silk Touch - 2%
        Fortune 3 - 42%
        Fortune 2 - 36%

_Create Diamond Spade_:

    Input
        - 1 Diamond Spade
        - 2 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Enchanted Diamond Spade

    Possible Enchantments
        Efficiency 4 - 10%
        Efficiency 3 - 2%
        Unbreaking 3 - 8%
        Silk Touch - 2%
        Fortune 3 - 42%
        Fortune 2 - 36%

_Create Diamond Axe_:

    Input
        - 1 Diamond Axe
        - 2 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Enchanted Diamond Axe

    Possible Enchantments
        Efficiency 4 - 10%
        Efficiency 3 - 2%
        Unbreaking 3 - 8%
        Silk Touch - 2%
        Fortune 3 - 42%
        Fortune 2 - 36%

##Deterministic Tools

**Tool Enchantment Factory** - _Create_ with 96 Diamond Blocks, 128 Emerald Blocks

_Repair_: 90 Diamond Blocks, 120 Emerald Blocks

_Enchant Picks E5_:

    Input
        - 5 Diamond Pickaxes
        - 36 Emerald Blocks
    Fuel
        - 5 Charcoal
    Output
        - 5 Efficiency 5 Diamond Pickaxes

_Enchant Picks U3_:

    Input
        - 5 Diamond Pickaxes
        - 39 Emerald Blocks
    Fuel
        - 5 Charcoal
    Output
        - 5 Unbreaking 3 Diamond Pickaxes

_Enchant Picks S1_:

    Input
        - 5 Diamond Pickaxes
        - 75 Emerald Blocks
    Fuel
        - 5 Charcoal
    Output
        - 5 Silk Touch Diamond Pickaxes

_Enchant Picks F3_:

    Input
        - 5 Diamond Pickaxes
        - 40 Emerald Blocks
    Fuel
        - 5 Charcoal
    Output
        - 5 Looting 3 Diamond Pickaxes

_Enchant Axes E5_:

    Input
        - 5 Diamond Axes
        - 36 Emerald Blocks
    Fuel
        - 5 Charcoal
    Output
        - 5 Efficiency 5 Diamond Axes

_Enchant Axes U3_:

    Input
        - 5 Diamond Axes
        - 39 Emerald Blocks
    Fuel
        - 5 Charcoal
    Output
        - 5 Unbreaking 3 Diamond Axes

_Enchant Axes S1_:

    Input
        - 5 Diamond Axes
        - 75 Emerald Blocks
    Fuel
        - 5 Charcoal
    Output
        - 5 Silk Touch Diamond Axes

_Enchant Axes F3_:

    Input
        - 5 Diamond Axes
        - 40 Emerald Blocks
    Fuel
        - 5 Charcoal
    Output
        - 5 Looting 3 Diamond Axes

_Enchant Spades E5_:

    Input
        - 5 Diamond Spades
        - 36 Emerald Blocks
    Fuel
        - 5 Charcoal
    Output
        - 5 Efficiency 5 Diamond Spades

_Enchant Spades U3_:

    Input
        - 5 Diamond Spades
        - 39 Emerald Blocks
    Fuel
        - 5 Charcoal
    Output
        - 5 Unbreaking 3 Diamond Spades

_Enchant Spades S1_:

    Input
        - 5 Diamond Spades
        - 75 Emerald Blocks
    Fuel
        - 5 Charcoal
    Output
        - 5 Silk Touch Diamond Spades

_Enchant Spades F3_:

    Input
        - 5 Diamond Spades
        - 40 Emerald Blocks
    Fuel
        - 5 Charcoal
    Output
        - 5 Looting 3 Diamond Spades

#Weapons


##Wood Weapons


##Iron Weapons


##Diamond Weapons


##Deterministic Weapons


#Armor


##Leather Armor


##Iron Armor


##Diamond Armor


##Deterministic Armor