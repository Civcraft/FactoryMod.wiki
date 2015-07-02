## WARNING: Some of these recipes are still inaccurate, cleaning them up as I go, but roughly everything is in listed here now.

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
New factories for enchanting weapons. For each factory, the creation costs, repair costs, and cost of each type of enchantment is listed, including the probabilities of getting a particular enchantment. Note that each factory ensures at least one enchantment is applied to each input, and contradicting/incompatible enchantments will not be applied.

##Wood Weapons

**Random Wooden Weapon Factory** - _Create_ with 32 Sticks

_Repair_: 3 Sticks

_Create Wooden Sword_:

    Input
        - 1 Wooden Sword
        - 2 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Enchanted Wooden Sword

    Possible Enchantments
        Unbreaking 3 - 27%
        Knockback 2 - 26%
        Sharpness 4 - 3%
        Sharpness 3 - 4%
        Smite 5 - 1.2%
        Smite 4 - 17%
        Smite 3 - 0.3%
        Bane of Arthropods 5 - 1.05%
        Bane of Arthropods 4 - 16%
        Bane of Arthropods 3 - 0.3%
        Fire Aspect 2 - 2%
        Fire Aspect 1 - 0.75%
        Looting 3 - 1.15%
        Looting 2 - 0.7%

##Iron Weapons

**Random Iron Weapon Factory** - _Create_ with 32 Iron Blocks

_Repair_: 6 Iron Blocks

_Create Iron Sword_:

    Input
        - 1 Iron Sword
        - 2 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Iron Sword

    Possible Enchantments
        Unbreaking 3 - 27%
        Knockback 2 - 26%
        Sharpness 4 - 3%
        Sharpness 3 - 4%
        Smite 5 - 1.2%
        Smite 4 - 17%
        Smite 3 - 0.3%
        Bane of Arthropods 5 - 1.05%
        Bane of Arthropods 4 - 16%
        Bane of Arthropods 3 - 0.3%
        Fire Aspect 2 - 2%
        Fire Aspect 1 - 0.75%
        Looting 3 - 1.15%
        Looting 2 - 0.7%

##Diamond Weapons

**Random Diamond Weapon Factory** - _Create_ with 32 Emerald Blocks

_Repair_: 6 Emerald Blocks

_Create Diamond Sword_:

    Input
        - 1 Diamond Sword
        - 2 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Diamond Sword

    Possible Enchantments
        Unbreaking 3 - 27%
        Knockback 2 - 26%
        Sharpness 4 - 3%
        Sharpness 3 - 4%
        Smite 5 - 1.2%
        Smite 4 - 17%
        Smite 3 - 0.3%
        Bane of Arthropods 5 - 1.05%
        Bane of Arthropods 4 - 16%
        Bane of Arthropods 3 - 0.3%
        Fire Aspect 2 - 2%
        Fire Aspect 1 - 0.75%
        Looting 3 - 1.15%
        Looting 2 - 0.7%

_Create Bow_:

    Input
        - 1 Bow
        - 2 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Bow

    Possible Enchantments
        Unbreaking 3 - 16%
        Power 4 - 26%
        Power 3 - 18%
        Flame 1 - 12%
        Punch 2 - 5%
        Punch 1 - 7%
        Infinity - 6%

##Deterministic Weapons

**Sword Enchantment Factory** - _Create_ with 32 Diamond Blocks, 64 Emerald Blocks

_Repair_: 30 Diamond Blocks, 60 Emerald Blocks

_Enchant Sharpness_:

    Input
        - 5 Diamond Swords
        - 50 Emerald Blocks
    Fuel
        - 5 Charcoal
    Output
        - 5 Sharpness 5 Diamond Swords

_Enchant Fire Aspect_:

    Input
        - 5 Diamond Swords
        - 30 Emerald Blocks
    Fuel
        - 5 Charcoal
    Output
        - 5 Fire Aspect 2 Diamond Swords

_Enchant Looting_:

    Input
        - 5 Diamond Swords
        - 35 Emerald Blocks
    Fuel
        - 5 Charcoal
    Output
        - 5 Looting 3 Diamond Swords

_Enchant Bane of Arthropods_:

    Input
        - 5 Diamond Swords
        - 50 Emerald Blocks
    Fuel
        - 5 Charcoal
    Output
        - 5 Bane of Arthropods 5 Diamond Swords

#Armor
New factories for enchanting Armor. For each factory, the creation costs, repair costs, and cost of each type of enchantment is listed, including the probabilities of getting a particular enchantment. Note that each factory ensures at least one enchantment is applied to each input, and contradicting/incompatible enchantments will not be applied.

##Leather Armor

**Random Leather Armor Factory** - _Create_ with 64 Leather

_Repair_: 6 Leather

_Create Leather Leggings_:

    Input
        - 1 Leather Legging
        - 1 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Enchanted Leather Legging

    Possible Enchantments
        Unbreaking 3 - 16%
        Protection 3 - 26%
        Projectile Protection 4 - 12%
        Projectile Protection 3 - 18%
        Fire Protection 4 - 6%
        Fire Protection 3 - 7%
        Blast Protection 4 - 5%

_Create Leather Boots_:

    Input
        - 1 Leather Boots
        - 1 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Enchanted Leather Boots

    Possible Enchantments
        Unbreaking 3 - 7%
        Protection 4 - 3%
        Protection 3 - 4%
        Feather Falling 4 - 25%
        Projectile Protection 4 - 24%
        Fire Protection 4 - 13%
        Fire Protection 3 - 14%
        Blast Protection 4 - 10%

_Create Leather Chestplate_:

    Input
        - 1 Leather Chestplate
        - 1 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Enchanted Leather Chestplate

    Possible Enchantments
        Unbreaking 3 - 4%
        Protection 4 - 3%
        Protection 3 - 4%
        Projectile Protection 4 - 27%
        Thorns 2 - 19%
        Thorns 1 - 1%
        Fire Protection 4 - 12%
        Fire Protection 3 - 18%
        Blast Protection 4 - 12%

_Create Leather Helmet_:

    Input
        - 1 Leather Helmet
        - 1 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Enchanted Leather Helmet

    Possible Enchantments
        Unbreaking 3 - 6%
        Protection 4 - 3%
        Protection 3 - 4%
        Projectile Protection 4 - 19%
        Fire Protection 4 - 10%
        Fire Protection 3 - 13%
        Blast Protection 4 - 10%
        Aqua Affinity 1 - 18%
        Respiration 3 - 17%
        Respiration 2 - 1%

##Iron Armor

**Random Iron Armor Factory** - _Create_ with 64 Iron Blocks

_Repair_: 6 Iron Blocks

_Create Iron Leggings_:

    Input
        - 1 Iron Legging
        - 2 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Enchanted Iron Legging

    Possible Enchantments
        Unbreaking 3 - 16%
        Protection 3 - 26%
        Projectile Protection 4 - 12%
        Projectile Protection 3 - 18%
        Fire Protection 4 - 6%
        Fire Protection 3 - 7%
        Blast Protection 4 - 5%

_Create Iron Boots_:

    Input
        - 1 Iron Boots
        - 2 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Enchanted Iron Boots

    Possible Enchantments
        Unbreaking 3 - 7%
        Protection 4 - 3%
        Protection 3 - 4%
        Feather Falling 4 - 25%
        Projectile Protection 4 - 24%
        Fire Protection 4 - 13%
        Fire Protection 3 - 14%
        Blast Protection 4 - 10%

_Create Iron Chestplate_:

    Input
        - 1 Iron Chestplate
        - 2 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Enchanted Iron Chestplate

    Possible Enchantments
        Unbreaking 3 - 4%
        Protection 4 - 3%
        Protection 3 - 4%
        Projectile Protection 4 - 27%
        Thorns 2 - 19%
        Thorns 1 - 1%
        Fire Protection 4 - 12%
        Fire Protection 3 - 18%
        Blast Protection 4 - 12%

_Create Iron Helmet_:

    Input
        - 1 Iron Helmet
        - 2 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Enchanted Iron Helmet

    Possible Enchantments
        Unbreaking 3 - 6%
        Protection 4 - 3%
        Protection 3 - 4%
        Projectile Protection 4 - 19%
        Fire Protection 4 - 10%
        Fire Protection 3 - 13%
        Blast Protection 4 - 10%
        Aqua Affinity 1 - 18%
        Respiration 3 - 17%
        Respiration 2 - 1%

##Diamond Armor

**Random Diamond Armor Factory** - _Create_ with 64 Emerald Blocks

_Repair_: 6 Emerald Blocks

_Create Diamond Leggings_:

    Input
        - 1 Diamond Legging
        - 3 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Enchanted Diamond Legging

    Possible Enchantments
        Unbreaking 3 - 16%
        Protection 3 - 26%
        Projectile Protection 4 - 12%
        Projectile Protection 3 - 18%
        Fire Protection 4 - 6%
        Fire Protection 3 - 7%
        Blast Protection 4 - 5%

_Create Diamond Boots_:

    Input
        - 1 Diamond Boots
        - 3 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Enchanted Diamond Boots

    Possible Enchantments
        Unbreaking 3 - 7%
        Protection 4 - 3%
        Protection 3 - 4%
        Feather Falling 4 - 25%
        Projectile Protection 4 - 24%
        Fire Protection 4 - 13%
        Fire Protection 3 - 14%
        Blast Protection 4 - 10%

_Create Diamond Chestplate_:

    Input
        - 1 Diamond Chestplate
        - 3 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Enchanted Diamond Chestplate

    Possible Enchantments
        Unbreaking 3 - 4%
        Protection 4 - 3%
        Protection 3 - 4%
        Projectile Protection 4 - 27%
        Thorns 2 - 19%
        Thorns 1 - 1%
        Fire Protection 4 - 12%
        Fire Protection 3 - 18%
        Blast Protection 4 - 12%

_Create Diamond Helmet_:

    Input
        - 1 Diamond Helmet
        - 3 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 1 Enchanted Diamond Helmet

    Possible Enchantments
        Unbreaking 3 - 6%
        Protection 4 - 3%
        Protection 3 - 4%
        Projectile Protection 4 - 19%
        Fire Protection 4 - 10%
        Fire Protection 3 - 13%
        Blast Protection 4 - 10%
        Aqua Affinity 1 - 18%
        Respiration 3 - 17%
        Respiration 2 - 1%

##Deterministic Armor

**Armour Enchantment Factory** - _Create_ with 64 Diamond Blocks, 96 Emerald Blocks

_Repair_: 6 Diamond Blocks, 9 Emerald Blocks

_Enchant P4 Chest_:

    Input
        - 5 Diamond Chest Plates
        - 44 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 5 Protection 4 Diamond Chest Plates

_Enchant P4 Legs_:

    Input
        - 5 Diamond Leggings
        - 42 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 5 Protection 4 Diamond Leggings

_Enchant P4 Boots_:

    Input
        - 5 Diamond Boots
        - 36 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 5 Protection 4 Diamond Boots

_Enchant P4 Helmet_:

    Input
        - 5 Diamond Helmets
        - 32 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 5 Protection 4 Diamond Helmets

_Enchant U3 Chest_:

    Input
        - 5 Diamond Chest Plates
        - 44 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 5 Unbreaking 3 Diamond Chest Plates

_Enchant U3 Legs_:

    Input
        - 5 Diamond Leggings
        - 42 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 5 Unbreaking 3 Diamond Leggings

_Enchant U3 Boots_:

    Input
        - 5 Diamond Boots
        - 36 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 5 Unbreaking 3 Diamond Boots

_Enchant U3 Helmet_:

    Input
        - 5 Diamond Helmets
        - 32 Emerald Blocks
    Fuel
        - 20 Charcoal
    Output
        - 5 Unbreaking 3 Diamond Helmets