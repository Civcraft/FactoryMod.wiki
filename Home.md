1.  [What is FactoryMod?](https://github.com/gmlaxfanatic/FactoryMod/wiki#what-is-factoymod)
1.  [Summary of Current Iteration](https://github.com/gmlaxfanatic/FactoryMod/wiki#summary-of-factorymod-131-live-58)
1.  [Tutorial](https://github.com/gmlaxfanatic/FactoryMod/wiki#tutorial)
1.  [Description of a Factory](https://github.com/gmlaxfanatic/FactoryMod/wiki#factories)
1.  [Description of a Recipe](https://github.com/gmlaxfanatic/FactoryMod/wiki#recipes)
1.  [List of Current Factories and Recipes](https://github.com/gmlaxfanatic/FactoryMod/wiki#factory-list)

##What is FactoyMod?

FactoryMod is a serverside minecraft mod that enables the creation of specialized crafting machines that can consume and produce any goods or enchantments desired. It is motivated by a desire to complixify the Minecraft technology tree. It adds the following elements to minecraft gameplay:

-  A form of [**Capitol Goods**](http://en.wikipedia.org/wiki/Capital_good) where communal investment in a factory can benefit an entire community.
-  **Permanence of capitol** in factories since they cannot be moved. This creates a substantial cost for people to move away from each other, forcing cooperation (or subjugation) between neighbors.
-  A **custom tech tree** which can also be dynamically modified, making it so that high level technologies can be made extremely hard to get.
-  A **endgame resource sink** since factories require repairing to keep functional.
-  The possibility of **using alternatives to XP for enchanting.**

##Summary of FactoryMod 1.3.1 (Live 5/8)

A factory and recipe list can be found [here](https://github.com/gmlaxfanatic/FactoryMod/wiki#factory-list). It contains the following features.

1.  No vanilla recipes were removed
2.  There are efficient factories for all iron, **gold** and diamond tools and armor.Gold factories produce items with unbreaking III and a varity of other enchantments of a more utilitarian variety, search [the config](https://github.com/gmlaxfanatic/FactoryMod/blob/master/config.yml) for detailed information.
3.  There are efficient factories for many crafted food items. 
4.  There are factories which produce XP from crops, **baked goods**, and **mob drops**. Experience gain has been disabled from all regular sources. XP orbs appear to behave normally but you will not gain experience from them, you will only gain experience when XP bottles are thrown, and but you get 10 XP now!
5.  To complement the removal of dying sheep there are factories for each kind of dye which **dye at a 1 dye:16 wool ratio**. Now wool traders can monopolize the market even more!
6.  Added in smelting factories for Stone, Coal, Iron, Gold and Diamond. Factories produce goods at 25% more than can be achieved otherwise, taking into account if the ore can be mined with fortune III or not.

The building costs of all factories are decreased 10-fold from what would be implemented for 2.0 in order to speed up testing.

The purpose of these changes is to minimize the effect factories have on vanilla playstyle while still achieving the goals set out for factories (outlined on [here](https://github.com/gmlaxfanatic/FactoryMod/wiki#what-is-factoymod)). This is because removing vanilla recipes was glitchy and unfriendly to new users (see ttk's morning updates on this).

The current implementation does not require the use of upgrade recipes, so you simply build [the factory](https://github.com/gmlaxfanatic/FactoryMod/wiki#factory-list) for the thing you want to produce.

-  [Old FactoryMod 1.2.2](https://github.com/gmlaxfanatic/FactoryMod/wiki/Home/679aff5bf95b2ce2739686e0a8d6fde66024c80e#summary-of-current-iteration-factorymod-122)
-  [Old FactoryMod 1.2](https://github.com/gmlaxfanatic/FactoryMod/wiki/Home/237809d8f7f834c9ac2dcc29932fdfa4c391a6a6#summary-of-current-iteration-factorymod-12)
-  Old FactoryMod 1.1 [tech trees](https://github.com/gmlaxfanatic/FactoryMod/wiki/Old-Tech-Tree)

##Tutorial

###[Here is an outdated image based guide.](http://imgur.com/a/LW3S8) The in game mechanics remain the same, but the factories and recipes have since changed, so look [here](https://github.com/gmlaxfanatic/FactoryMod/wiki#factory-list) for that information.

![](http://i.imgur.com/3ZKjQMH.png?1)

1.  Place a furnace, crafting table and chest in a line like above.
2.  Insert the **exact** amount of materials required for the factory into the chest, either reference the Tech Trees below or this [Factory List](https://github.com/gmlaxfanatic/FactoryMod/wiki/Factory-List) for material costs.
3.  Use left click the crafting table while holding the **stick**. By poking it you have created a factory.
4.  Left click on the crafting table with a stick to cycle through the recipes available to the factory.
5.  Left click on the chest while holding a stick to see a summary of the currently selected recipe.
6.  Place the required materials for the recipe into the chest.
7.  Fill up the furnace with the fuel the factory requires.
8.  Left click the furnace while holding a stick to turn on the factory.
9.  Wait for your wonderfully manufactured goods to be produced and placed in the chest. If you want to cancel production left click the furnace while holding a stick, if you want to check on the status of production left click on the chest holding a stick.

## Factories
Factories are constructed by placing a chest, a crafting table and a furnace sequentially, placing the **exact** number of items needed to build the factory into the chest, and then left clicking the crafting table with a stick. A factory will have several base recipes, often this will include upgrade recipes. Upgrade recipes upgrade the factory by enabling additional recipes to be produced.
### Fuel
A factory requires fuel to be placed in its furnace before it can run. Each factory requires a single type of fuel to operate. By defualt most factories will consume one fuel resource every 2 seconds, however this rate can be modified.
###Factory Destruction and Permissions
When any of the three blocks which make up the factory are destroyed the factory becomes nonfunctional, however even after all three of the blocks have been removed the factory remembers its location and can be rebuilt by placing the appropriate blocks in their original positions. Use of a factory is restricted to individuals who have citadel permissions to the blocks they are interacting with. In order to take control of someone else's factory the blocks composing the factory much be broken and replaced with blocks reinforced by you, this in effect transfers ownership of the factory.
###Factory Repair and Removal
Factories can break down over time becoming nonfunctional and eventually disappearing altogether. A factory starts at 100% health and degrades over time (currently over the course of 28 days) to 0% health. Upon reaching 0% health the factory becomes nonfunctional and will be removed in 14 days unless it is repaired. Each factory has a repair recipe which will repair the factory (currently repairing a factory from 0-100% costs 1/10th the original cost of the factory). Destroying any one of the blocks of a factory will immediately reduce its health to 0%, requiring that the block is replaced and the factory repaired within 14 days or it will be removed.

## Recipes
### Inputs
Items consumed upon completion of the recipe, excess can exist in the chest and the recipe will still function. Left clicking on the furnace will tell you what additional items are needed in the chest to use that recipe, if everything is in the chest the recipe will start.
### Repairs
Items consumed to repair the factory one unit, when a recipe with repairs is used as many multiples as possible of the repair materials will be consumed to repair the factory as much as possible without exceeding 100% health.
### Upgrades
Items that will not be consumed by the recipe and will receive any enchantments from the recipe, only one item is upgrade with each use of a recipe.
### Outputs
Items produced by the recipe.
### Enchantments
Enchantments are added to all of the upgrades and outputs where appropriate. Each particular type and level of an enchantment has a particular probability. The probability that any two enchantments are applied is independent.

## Crafting Recipes

Vanilla crafting recipes can be disabled and new crafting recipes can be enabled via the config file. Currently double stone slab blocks and Exp Bottle to emerald recipes are enabled.


##Factory List

-  [Enchanting](https://github.com/gmlaxfanatic/FactoryMod/wiki#enchanting)

-  [Smelting](https://github.com/gmlaxfanatic/FactoryMod/wiki#smelting)

-  [Food](https://github.com/gmlaxfanatic/FactoryMod/wiki#food)

-  [Equipment](https://github.com/gmlaxfanatic/FactoryMod/wiki#equipment)

-  [Wool](https://github.com/gmlaxfanatic/FactoryMod/wiki#wool)



##Factory List

-  [Enchanting](https://github.com/gmlaxfanatic/FactoryMod/wiki#enchanting)

-  [Smelting](https://github.com/gmlaxfanatic/FactoryMod/wiki#smelting)

-  [Food](https://github.com/gmlaxfanatic/FactoryMod/wiki#food)

-  [Equipment](https://github.com/gmlaxfanatic/FactoryMod/wiki#equipment)

-  [Wool](https://github.com/gmlaxfanatic/FactoryMod/wiki#wool)

###Enchanting

**Diamond_Cauldron** - 2 Diamond

	1 Exp Bottle for 1 Glass Bottle, 1 Red Rose, 1 Bread, 3 Cactus, 1 Grilled Pork, 1 Red Mushroom, 1 Rotten Flesh

	64 Exp Bottle for 64 Glass Bottle, 64 Red Rose, 64 Bread, 192 Cactus, 64 Grilled Pork, 64 Red Mushroom, 64 Rotten Flesh

	1 Exp Bottle for 1 Glass Bottle, 1 Yellow Flower, 4 Baked Potato, 3 Sugar Cane, 1 Cooked Chicken, 1 Brown Mushroom, 1 Rotten Flesh

	64 Exp Bottle for 64 Glass Bottle, 64 Yellow Flower, 256 Baked Potato, 192 Sugar Cane, 64 Cooked Chicken, 64 Brown Mushroom, 64 Rotten Flesh

	1 Exp Bottle for 1 Glass Bottle, 1 Red Rose, 4 Carrot, 3 Melon Block, 1 Cooked Beef, 5 Nether Warts, 1 Spider Eye

	64 Exp Bottle for 64 Glass Bottle, 64 Red Rose, 256 Carrot, 192 Melon Block, 64 Cooked Beef, 320 Nether Warts, 64 Spider Eye

	1 Exp Bottle for 1 Glass Bottle, 1 Yellow Flower, 4 Cookie, 3 Pumpkin, 1 Cooked Fish, 1 Brown Mushroom, 1 Spider Eye

	64 Exp Bottle for 64 Glass Bottle, 64 Yellow Flower, 256 Cookie, 192 Pumpkin, 64 Cooked Fish, 64 Brown Mushroom, 64 Spider Eye

**Emerald_Cauldron** - 2 Emerald

	4 Exp Bottle for 4 Glass Bottle, 1 Red Rose, 1 Bread, 3 Cactus, 1 Grilled Pork, 1 Red Mushroom, 4 Carrot, 3 Melon Block, 1 Cooked Beef, 1 Nether Warts, 5 Grass, 1 Rotten Flesh, 1 Spider Eye

	256 Exp Bottle for 256 Glass Bottle, 64 Red Rose, 64 Bread, 192 Cactus, 64 Grilled Pork, 64 Red Mushroom, 256 Carrot, 192 Melon Block, 64 Cooked Beef, 64 Nether Warts, 320 Grass, 64 Rotten Flesh, 64 Spider Eye

	4 Exp Bottle for 4 Glass Bottle, 1 Yellow Flower, 4 Baked Potato, 3 Sugar Cane, 1 Cooked Chicken, 1 Red Mushroom, 4 Cookie, 3 Pumpkin, 1 Cooked Fish, 1 Brown Mushroom, 1 Vine, 1 Rotten Flesh, 1 Spider Eye

	256 Exp Bottle for 256 Glass Bottle, 64 Yellow Flower, 256 Baked Potato, 192 Sugar Cane, 64 Cooked Chicken, 64 Red Mushroom, 256 Cookie, 192 Pumpkin, 64 Cooked Fish, 64 Brown Mushroom, 64 Vine, 64 Rotten Flesh, 64 Spider Eye

**Wood_Cauldron** - 64 Stick

	1 Exp Bottle for 1 Glass Bottle, 40 Wheat

	64 Exp Bottle for 64 Glass Bottle, 2560 Wheat

	1 Exp Bottle for 1 Glass Bottle, 40 Carrot

	64 Exp Bottle for 64 Glass Bottle, 2560 Carrot

	1 Exp Bottle for 1 Glass Bottle, 40 Baked Potato

	64 Exp Bottle for 64 Glass Bottle, 2560 Baked Potato

	1 Exp Bottle for 1 Glass Bottle, 40 Cookie

	64 Exp Bottle for 64 Glass Bottle, 2560 Cookie

###Smelting

**Charcoal_Smelter** - 100 Charcoal

	320 Stone for 280 Oak Wood

	320 Stone for 280 Spruce Wood

	320 Stone for 280 Birch Wood

	320 Stone for 280 Jungle Wood

**Coal_Ore_Smelter** - 30 Coal Ore

	160 Coal for 64 Coal Ore

**Diamond_Ore_Smelter** - 30 Diamond Ore

	160 Diamond for 64 Diamond Ore

**Gold_Ore_Smelter** - 30 Gold Ore

	80 Gold Ingot for 64 Gold Ore

**Iron_Ore_Smelter** - 30 Iron Ore

	80 Iron Ingot for 64 Iron Ore

**Quartz_Ore_Smelter** - 30 Quartz Ore

	160 Quartz for 64 Quartz Ore

**Stone_Smelter** - 200 Stone

	640 Stone for 560 Cobblestone

###Food

**Baked_Potato_Bakery** - 90 Potato

	64 Baked Potato for 45 Potato

**Bread_Bakery** - 270 Wheat

	64 Bread for 135 Wheat

**Cooked_Beef_Bakery** - 90 Raw Beef

	64 Cooked Beef for 45 Raw Beef

**Cooked_Chicken_Bakery** - 90 Raw Chicken

	64 Cooked Chicken for 45 Raw Chicken

**Cooked_Fish_Bakery** - 90 Raw Fish

	64 Cooked Fish for 45 Raw Fish

**Cookie_Bakery** - 180 Wheat - 90 Cocoa

	512 Cookie for 90 Wheat, 45 Cocoa

**Grilled_Pork_Bakery** - 90 Pork

	64 Grilled Pork for 45 Pork

###Equipment

**Diamond_Axe_Smithy** - 16 Diamond

	10 Diamond Axe for 15 Diamond

**Diamond_Boots_Smithy** - 20 Diamond

	10 Diamond Boots for 20 Diamond

**Diamond_Chestplate_Smithy** - 40 Diamond

	10 Diamond Chestplate for 40 Diamond

**Diamond_Helmet_Smithy** - 25 Diamond

	10 Diamond Helmet for 25 Diamond

**Diamond_Hoe_Smithy** - 10 Diamond

	10 Diamond Hoe for 10 Diamond

**Diamond_Leggings_Smithy** - 35 Diamond

	10 Diamond Leggings for 35 Diamond

**Diamond_Pickaxe_Smithy** - 15 Diamond

	10 Diamond Pickaxe for 15 Diamond

**Diamond_Spade_Smithy** - 5 Diamond

	10 Diamond Spade for 5 Diamond

**Diamond_Sword_Smithy** - 11 Diamond

	10 Diamond Sword for 10 Diamond

**Gold_Axe_Smithy** - 16 Gold Ingot

	10 Gold Axe for 15 Gold Ingot

**Gold_Boots_Smithy** - 20 Gold Ingot

	10 Gold Boots for 20 Gold Ingot

**Gold_Chestplate_Smithy** - 40 Gold Ingot

	10 Gold Chestplate for 40 Gold Ingot

**Gold_Helmet_Smithy** - 25 Gold Ingot

	10 Gold Helmet for 25 Gold Ingot

**Gold_Hoe_Smithy** - 11 Gold Ingot

	10 Gold Hoe for 10 Gold Ingot

**Gold_Leggings_Smithy** - 35 Gold Ingot

	10 Gold Leggings for 35 Gold Ingot

**Gold_Pickaxe_Smithy** - 15 Gold Ingot

	10 Gold Pickaxe for 15 Gold Ingot

**Gold_Spade_Smithy** - 5 Gold Ingot

	10 Gold Spade for 5 Gold Ingot

**Gold_Sword_Smithy** - 10 Gold Ingot

	10 Gold Sword for 10 Gold Ingot

**Iron_Axe_Smithy** - 16 Iron Ingot

	10 Iron Axe for 15 Iron Ingot

**Iron_Boots_Smithy** - 20 Iron Ingot

	10 Iron Boots for 20 Iron Ingot

**Iron_Chestplate_Smithy** - 40 Iron Ingot

	10 Iron Chestplate for 40 Iron Ingot

**Iron_Helmet_Smithy** - 25 Iron Ingot

	10 Iron Helmet for 25 Iron Ingot

**Iron_Hoe_Smithy** - 10 Iron Ingot

	10 Iron Hoe for 10 Iron Ingot

**Iron_Leggings_Smithy** - 35 Iron Ingot

	10 Iron Leggings for 35 Iron Ingot

**Iron_Pickaxe_Smithy** - 15 Iron Ingot

	10 Iron Pickaxe for 15 Iron Ingot

**Iron_Spade_Smithy** - 5 Iron Ingot

	10 Iron Spade for 5 Iron Ingot

**Iron_Sword_Smithy** - 11 Iron Ingot

	10 Iron Sword for 10 Iron Ingot

###Wool

**Black_Wool_Processing** - 26 Ink Sack

	64 Black Wool for 64 White Wool, 4 Ink Sack

	64 Black Wool for 64 Light Gray Wool, 4 Ink Sack

	64 Black Wool for 64 Gray Wool, 4 Ink Sack

	64 Black Wool for 64 Brown Wool, 4 Ink Sack

	64 Black Wool for 64 Pink Wool, 4 Ink Sack

**Blue_Wool_Processing** - 26 Lapis Lazuli

	64 Blue Wool for 64 White Wool, 4 Lapis Lazuli

	64 Blue Wool for 64 Light Gray Wool, 4 Lapis Lazuli

	64 Blue Wool for 64 Gray Wool, 4 Lapis Lazuli

	64 Blue Wool for 64 Black Wool, 4 Lapis Lazuli

	64 Blue Wool for 64 Brown Wool, 4 Lapis Lazuli

	64 Blue Wool for 64 Pink Wool, 4 Lapis Lazuli

**Brown_Wool_Processing** - 26 Cocoa

	64 Brown Wool for 64 White Wool, 4 Cocoa

	64 Brown Wool for 64 Light Gray Wool, 4 Cocoa

	64 Brown Wool for 64 Gray Wool, 4 Cocoa

	64 Brown Wool for 64 Black Wool, 4 Cocoa

	64 Brown Wool for 64 Pink Wool, 4 Cocoa

**Cyan_Wool_Processing** - 26 Cyan Dye

	64 Cyan Wool for 64 White Wool, 4 Cyan Dye

	64 Cyan Wool for 64 Light Gray Wool, 4 Cyan Dye

	64 Cyan Wool for 64 Gray Wool, 4 Cyan Dye

	64 Cyan Wool for 64 Black Wool, 4 Cyan Dye

	64 Cyan Wool for 64 Brown Wool, 4 Cyan Dye

	64 Cyan Wool for 64 Pink Wool, 4 Cyan Dye

**Gray_Wool_Processing** - 26 Gray Dye

	64 Gray Wool for 64 White Wool, 4 Gray Dye

	64 Gray Wool for 64 Light Gray Wool, 4 Gray Dye

	64 Gray Wool for 64 Black Wool, 4 Gray Dye

	64 Gray Wool for 64 Brown Wool, 4 Gray Dye

	64 Gray Wool for 64 Pink Wool, 4 Gray Dye

**Green_Wool_Processing** - 26 Cactus Green

	64 Green Wool for 64 White Wool, 4 Cactus Green

	64 Green Wool for 64 Light Gray Wool, 4 Cactus Green

	64 Green Wool for 64 Gray Wool, 4 Cactus Green

	64 Green Wool for 64 Black Wool, 4 Cactus Green

	64 Green Wool for 64 Brown Wool, 4 Cactus Green

	64 Green Wool for 64 Pink Wool, 4 Cactus Green

**Light_Blue_Wool_Processing** - 26 Light Blue Dye

	64 Light Blue Wool for 64 White Wool, 4 Light Blue Dye

	64 Light Blue Wool for 64 Light Gray Wool, 4 Light Blue Dye

	64 Light Blue Wool for 64 Gray Wool, 4 Light Blue Dye

	64 Light Blue Wool for 64 Black Wool, 4 Light Blue Dye

	64 Light Blue Wool for 64 Brown Wool, 4 Light Blue Dye

	64 Light Blue Wool for 64 Pink Wool, 4 Light Blue Dye

**Light_Gray_Wool_Processing** - 26 Light Gray Dye

	64 Light Gray Wool for 64 White Wool, 4 Light Gray Dye

	64 Light Gray Wool for 64 Gray Wool, 4 Light Gray Dye

	64 Light Gray Wool for 64 Black Wool, 4 Light Gray Dye

	64 Light Gray Wool for 64 Brown Wool, 4 Light Gray Dye

	64 Light Gray Wool for 64 Pink Wool, 4 Light Gray Dye

**Lime_Wool_Processing** - 26 Lime Dye

	64 Lime Wool for 64 White Wool, 4 Lime Dye

	64 Lime Wool for 64 Light Gray Wool, 4 Lime Dye

	64 Lime Wool for 64 Gray Wool, 4 Lime Dye

	64 Lime Wool for 64 Black Wool, 4 Lime Dye

	64 Lime Wool for 64 Brown Wool, 4 Lime Dye

	64 Lime Wool for 64 Pink Wool, 4 Lime Dye

**Magenta_Wool_Processing** - 26 Magenta Dye

	64 Magenta Wool for 64 White Wool, 4 Magenta Dye

	64 Magenta Wool for 64 Light Gray Wool, 4 Magenta Dye

	64 Magenta Wool for 64 Gray Wool, 4 Magenta Dye

	64 Magenta Wool for 64 Black Wool, 4 Magenta Dye

	64 Magenta Wool for 64 Brown Wool, 4 Magenta Dye

	64 Magenta Wool for 64 Pink Wool, 4 Magenta Dye

**Orange_Wool_Processing** - 26 Orange Dye

	64 Orange Wool for 64 White Wool, 4 Orange Dye

	64 Orange Wool for 64 Light Gray Wool, 4 Orange Dye

	64 Orange Wool for 64 Gray Wool, 4 Orange Dye

	64 Orange Wool for 64 Black Wool, 4 Orange Dye

	64 Orange Wool for 64 Brown Wool, 4 Orange Dye

	64 Orange Wool for 64 Pink Wool, 4 Orange Dye

**Pink_Wool_Processing** - 26 Pink Dye

	64 Pink Wool for 64 White Wool, 4 Pink Dye

	64 Pink Wool for 64 Light Gray Wool, 4 Pink Dye

	64 Pink Wool for 64 Gray Wool, 4 Pink Dye

	64 Pink Wool for 64 Black Wool, 4 Pink Dye

	64 Pink Wool for 64 Brown Wool, 4 Pink Dye

**Purple_Wool_Processing** - 26 Purple Dye

	64 Purple Wool for 64 White Wool, 4 Purple Dye

	64 Purple Wool for 64 Light Gray Wool, 4 Purple Dye

	64 Purple Wool for 64 Gray Wool, 4 Purple Dye

	64 Purple Wool for 64 Black Wool, 4 Purple Dye

	64 Purple Wool for 64 Brown Wool, 4 Purple Dye

	64 Purple Wool for 64 Pink Wool, 4 Purple Dye

**Red_Wool_Processing** - 26 Rose Red

	64 Red Wool for 64 White Wool, 4 Rose Red

	64 Red Wool for 64 Light Gray Wool, 4 Rose Red

	64 Red Wool for 64 Gray Wool, 4 Rose Red

	64 Red Wool for 64 Black Wool, 4 Rose Red

	64 Red Wool for 64 Brown Wool, 4 Rose Red

	64 Red Wool for 64 Pink Wool, 4 Rose Red

**Yellow_Wool_Processing** - 26 Dandelion Yellow

	64 Yellow Wool for 64 White Wool, 4 Dandelion Yellow

	64 Yellow Wool for 64 Light Gray Wool, 4 Dandelion Yellow

	64 Yellow Wool for 64 Gray Wool, 4 Dandelion Yellow

	64 Yellow Wool for 64 Black Wool, 4 Dandelion Yellow

	64 Yellow Wool for 64 Brown Wool, 4 Dandelion Yellow

	64 Yellow Wool for 64 Pink Wool, 4 Dandelion Yellow