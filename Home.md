1.  [What is FactoryMod?](https://github.com/gmlaxfanatic/FactoryMod/wiki#what-is-factoymod)
1.  [Summary of Current Iteration](https://github.com/gmlaxfanatic/FactoryMod/wiki#summary-of-factorymod-131-live-511)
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

##Summary of FactoryMod 1.3.1 (Live 5/11)

A factory and recipe list can be found [here](https://github.com/gmlaxfanatic/FactoryMod/wiki#factory-list). It contains the following features.

1.  No vanilla recipes were removed
2.  There are efficient factories for all iron, **gold** and diamond tools and armor.Gold factories produce items with unbreaking III and a varity of other enchantments of a more utilitarian variety, search [the config](https://github.com/gmlaxfanatic/FactoryMod/blob/master/config.yml) for detailed information.
3.  There are efficient factories for many crafted food items. 
4.  There are factories which produce XP from crops, **baked goods**, and **mob drops**. Experience gain has been disabled from all regular sources. XP orbs appear to behave normally but you will not gain experience from them, you will only gain experience when XP bottles are thrown, and but you get 10 XP now!
5.  To complement the removal of dying sheep there are factories for each kind of dye which **dye at a 1 dye:16 wool ratio**. Now wool traders can monopolize the market even more!
6.  Added in smelting factories for **Charcoal, Quartz,** Stone, Coal, Iron, Gold and Diamond. Factories produce goods at 25% more than can be achieved otherwise, taking into account if the ore can be mined with fortune III or not.
7.  All factories lose 1/2 their health each day and then are culled after 1 day in disrepair, these values are greatly increased for testing purposes. Read [the factory section](https://github.com/gmlaxfanatic/FactoryMod/wiki#factories) for more details.

The building costs of all factories are decreased 10-fold from what would be implemented for 2.0 in order to speed up testing.

The purpose of these changes is to minimize the effect factories have on vanilla playstyle while still achieving the goals set out for factories (outlined on [here](https://github.com/gmlaxfanatic/FactoryMod/wiki#what-is-factoymod)). This is because removing vanilla recipes was glitchy and unfriendly to new users (see ttk's morning updates on this).

The current implementation does not require the use of upgrade recipes, so you simply build [the factory](https://github.com/gmlaxfanatic/FactoryMod/wiki#factory-list) for the thing you want to produce.

-  [Old FactoryMod 1.2.2](https://github.com/gmlaxfanatic/FactoryMod/wiki/Home/679aff5bf95b2ce2739686e0a8d6fde66024c80e#summary-of-current-iteration-factorymod-122)
-  [Old FactoryMod 1.2](https://github.com/gmlaxfanatic/FactoryMod/wiki/Home/237809d8f7f834c9ac2dcc29932fdfa4c391a6a6#summary-of-current-iteration-factorymod-12)
-  Old FactoryMod 1.1 [tech trees](https://github.com/gmlaxfanatic/FactoryMod/wiki/Old-Tech-Tree)

##Tutorial

###[Here is a video tutorial of the mod.](https://www.youtube.com/watch?v=hA-7g1q7gsk&feature=youtu.be) The in game mechanics remain the same, but the factories and recipes may have changed, so look [here](https://github.com/gmlaxfanatic/FactoryMod/wiki#factory-list) for that information.

![](http://i.imgur.com/3ZKjQMH.png?1)

1.  Place a furnace, crafting table and chest in a line like above.
2.  Insert the **exact** amount of materials required for the factory into the chest, shown in [the factory list](https://github.com/gmlaxfanatic/FactoryMod/wiki#factory-list).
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


##Factory List

-  [Enchanting](https://github.com/gmlaxfanatic/FactoryMod/wiki#enchanting)

-  [Smelting](https://github.com/gmlaxfanatic/FactoryMod/wiki#smelting)

-  [Food](https://github.com/gmlaxfanatic/FactoryMod/wiki#food)

-  [Equipment](https://github.com/gmlaxfanatic/FactoryMod/wiki#equipment)

-  [Wool](https://github.com/gmlaxfanatic/FactoryMod/wiki#wool)

###Enchanting

**Diamond Cauldron** - 50 Diamond

	64 Exp Bottle for 64 Glass Bottle, 96 Carrot, 32 Melon, 256 Cactus, 8 Red Rose, 64 Rotten Flesh, 32 Red Mushroom, 48 Vine, 128 Bread, 128 Grilled Pork using 1 Charcoal

	64 Exp Bottle for 64 Glass Bottle, 64 Nether Warts, 32 Melon, 128 Sugar Cane, 16 Yellow Flower, 64 Spider Eye, 64 Brown Mushroom, 64 Vine, 128 Baked Potato, 128 Cooked Chicken using 1 Charcoal

	64 Exp Bottle for 64 Glass Bottle, 512 Wheat, 32 Cocoa, 128 Pumpkin, 256 Cactus, 16 Red Rose, 64 Spider Eye, 128 Grass, 16 Cooked Fish using 1 Charcoal

	64 Exp Bottle for 64 Glass Bottle, 128 Nether Warts, 128 Pumpkin, 192 Sugar Cane, 16 Yellow Flower, 64 Spider Eye, 64 Brown Mushroom, 128 Grass, 512 Cookie, 128 Cooked Beef using 1 Charcoal

**Iron Cauldron** - 200 Iron Ingot

	32 Exp Bottle for 32 Glass Bottle, 128 Carrot, 128 Cocoa, 64 Pumpkin, 384 Cactus, 64 Bread, 128 Cooked Beef using 1 Charcoal

	32 Exp Bottle for 32 Glass Bottle, 128 Nether Warts, 32 Melon, 192 Sugar Cane, 256 Cookie, 64 Baked Potato, 128 Grilled Pork using 1 Charcoal

**Wood Cauldron** - 1024 Stick

	14 Exp Bottle for 14 Glass Bottle, 1280 Wheat using 1 Charcoal

	7 Exp Bottle for 7 Glass Bottle, 1280 Nether Warts using 1 Charcoal

	24 Exp Bottle for 24 Glass Bottle, 1280 Baked Potato using 1 Charcoal

	6 Exp Bottle for 6 Glass Bottle, 1280 Cookie using 1 Charcoal

###Smelting

**Charcoal Burner** - 300 Charcoal

	342 Charcoal for 256 Oak Wood using 24 Charcoal

	342 Charcoal for 256 Spruce Wood using 24 Charcoal

	342 Charcoal for 256 Birch Wood using 24 Charcoal

	342 Charcoal for 256 Jungle Wood using 24 Charcoal

**Ore Smelter** - 512 Coal, 384 Iron Ingot, 192 Gold Ingot, 96 Diamond

	384 Coal for 128 Coal Ore using 12 Charcoal

	224 Iron Ingot for 128 Iron Ore using 12 Charcoal

	112 Gold Ingot for 64 Gold Ore using 6 Charcoal

	48 Diamond for 16 Diamond Ore using 1 Charcoal

**Stone Smelter** - 2048 Stone

	854 Stone for 640 Cobblestone using 120 Charcoal

###Food

**Bakery** - 512 Baked Potato, 1024 Cookie, 256 Bread

	384 Baked Potato for 192 Potato using 24 Charcoal

	2048 Cookie for 256 Wheat, 128 Cocoa using 24 Charcoal

	256 Bread for 384 Wheat using 24 Charcoal

**Bakery** - 192 Cooked Chicken, 16 Cooked Fish, 160 Grilled Pork, 64 Cooked Beef

	128 Cooked Chicken for 64 Raw Chicken using 6 Charcoal

	128 Cooked Fish for 64 Raw Fish using 6 Charcoal

	128 Grilled Pork for 64 Pork using 6 Charcoal

	128 Cooked Beef for 64 Raw Beef using 6 Charcoal

###Equipment

**Diamond Axe Smithy** - 64 Diamond

	30 Diamond Axe for 15 Diamond using 1 Charcoal

**Diamond Boots Smithy** - 160 Diamond

	15 Diamond Boots for 20 Diamond using 1 Charcoal

**Diamond Chestplate Smithy** - 320 Diamond

	15 Diamond Chestplate for 40 Diamond using 1 Charcoal

**Diamond Helmet Smithy** - 192 Diamond

	15 Diamond Helmet for 25 Diamond using 1 Charcoal

**Diamond Hoe Smithy** - 32 Diamond

	30 Diamond Hoe for 10 Diamond using 1 Charcoal

**Diamond Leggings Smithy** - 256 Diamond

	15 Diamond Leggings for 35 Diamond using 1 Charcoal

**Diamond Pickaxe Smithy** - 96 Diamond

	15 Diamond Pickaxe for 15 Diamond using 1 Charcoal

**Diamond Spade Smithy** - 48 Diamond

	15 Diamond Spade for 5 Diamond using 1 Charcoal

**Diamond Sword Smithy** - 80 Diamond

	15 Diamond Sword for 10 Diamond using 1 Charcoal

**Gold Axe Smithy** - 64 Gold Ingot

	30 Gold Axe for 15 Gold Ingot using 1 Charcoal

**Gold Boots Smithy** - 160 Gold Ingot

	15 Gold Boots for 20 Gold Ingot using 1 Charcoal

**Gold Chestplate Smithy** - 320 Gold Ingot

	15 Gold Chestplate for 40 Gold Ingot using 1 Charcoal

**Gold Helmet Smithy** - 192 Gold Ingot

	15 Gold Helmet for 25 Gold Ingot using 1 Charcoal

**Gold Hoe Smithy** - 32 Gold Ingot

	30 Gold Hoe for 10 Gold Ingot using 1 Charcoal

**Gold Leggings Smithy** - 256 Gold Ingot

	15 Gold Leggings for 35 Gold Ingot using 1 Charcoal

**Gold Pickaxe Smithy** - 96 Gold Ingot

	15 Gold Pickaxe for 15 Gold Ingot using 1 Charcoal

**Gold Spade Smithy** - 48 Gold Ingot

	15 Gold Spade for 5 Gold Ingot using 1 Charcoal

**Gold Sword Smithy** - 80 Gold Ingot

	15 Gold Sword for 10 Gold Ingot using 1 Charcoal

**Iron Axe Smithy** - 64 Iron Ingot

	30 Iron Axe for 15 Iron Ingot using 1 Charcoal

**Iron Boots Smithy** - 160 Iron Ingot

	15 Iron Boots for 20 Iron Ingot using 1 Charcoal

**Iron Chestplate Smithy** - 320 Iron Ingot

	15 Iron Chestplate for 40 Iron Ingot using 1 Charcoal

**Iron Helmet Smithy** - 192 Iron Ingot

	15 Iron Helmet for 25 Iron Ingot using 1 Charcoal

**Iron Hoe Smithy** - 32 Iron Ingot

	30 Iron Hoe for 10 Iron Ingot using 1 Charcoal

**Iron Leggings Smithy** - 256 Iron Ingot

	15 Iron Leggings for 35 Iron Ingot using 1 Charcoal

**Iron Pickaxe Smithy** - 96 Iron Ingot

	15 Iron Pickaxe for 15 Iron Ingot using 1 Charcoal

**Iron Spade Smithy** - 48 Iron Ingot

	15 Iron Spade for 5 Iron Ingot using 1 Charcoal

**Iron Sword Smithy** - 80 Iron Ingot

	15 Iron Sword for 10 Iron Ingot using 1 Charcoal

###Wool

**Black Wool Processing** - 20 Lapis Lazuli, 20 Gray Dye, 20 Cocoa, 20 Purple Dye, 20 Dandelion Yellow, 20 Ink Sack, 20 Magenta Dye, 20 Pink Dye, 20 Cyan Dye, 20 Orange Dye, 20 Cactus Green, 20 Bone Meal, 20 Light Gray Dye, 20 Light Blue Dye, 20 Rose Red, 20 Lime Dye, 20 Black Wool

	64 Blue Wool for 64 Black Wool, 4 Lapis Lazuli using 1 Charcoal

	64 Gray Wool for 64 Black Wool, 4 Gray Dye using 1 Charcoal

	64 Brown Wool for 64 Black Wool, 4 Cocoa using 1 Charcoal

	64 Purple Wool for 64 Black Wool, 4 Purple Dye using 1 Charcoal

	64 Yellow Wool for 64 Black Wool, 4 Dandelion Yellow using 1 Charcoal

	64 Magenta Wool for 64 Black Wool, 4 Magenta Dye using 1 Charcoal

	64 Pink Wool for 64 Black Wool, 4 Pink Dye using 1 Charcoal

	64 Cyan Wool for 64 Black Wool, 4 Cyan Dye using 1 Charcoal

	64 Orange Wool for 64 Black Wool, 4 Orange Dye using 1 Charcoal

	64 Green Wool for 64 Black Wool, 4 Cactus Green using 1 Charcoal

	64 White Wool for 64 Black Wool, 4 Bone Meal using 1 Charcoal

	64 Light Gray Wool for 64 Black Wool, 4 Light Gray Dye using 1 Charcoal

	64 Light Blue Wool for 64 Black Wool, 4 Light Blue Dye using 1 Charcoal

	64 Red Wool for 64 Black Wool, 4 Rose Red using 1 Charcoal

	64 Lime Wool for 64 Black Wool, 4 Lime Dye using 1 Charcoal

**Brown Wool Processing** - 20 Lapis Lazuli, 20 Gray Dye, 20 Cocoa, 20 Purple Dye, 20 Dandelion Yellow, 20 Ink Sack, 20 Magenta Dye, 20 Pink Dye, 20 Cyan Dye, 20 Orange Dye, 20 Cactus Green, 20 Bone Meal, 20 Light Gray Dye, 20 Light Blue Dye, 20 Rose Red, 20 Lime Dye, 20 Brown Wool

	64 Blue Wool for 64 Brown Wool, 4 Lapis Lazuli using 1 Charcoal

	64 Gray Wool for 64 Brown Wool, 4 Gray Dye using 1 Charcoal

	64 Purple Wool for 64 Brown Wool, 4 Purple Dye using 1 Charcoal

	64 Yellow Wool for 64 Brown Wool, 4 Dandelion Yellow using 1 Charcoal

	64 Black Wool for 64 Brown Wool, 4 Ink Sack using 1 Charcoal

	64 Magenta Wool for 64 Brown Wool, 4 Magenta Dye using 1 Charcoal

	64 Pink Wool for 64 Brown Wool, 4 Pink Dye using 1 Charcoal

	64 Cyan Wool for 64 Brown Wool, 4 Cyan Dye using 1 Charcoal

	64 Orange Wool for 64 Brown Wool, 4 Orange Dye using 1 Charcoal

	64 Green Wool for 64 Brown Wool, 4 Cactus Green using 1 Charcoal

	64 White Wool for 64 Brown Wool, 4 Bone Meal using 1 Charcoal

	64 Light Gray Wool for 64 Brown Wool, 4 Light Gray Dye using 1 Charcoal

	64 Light Blue Wool for 64 Brown Wool, 4 Light Blue Dye using 1 Charcoal

	64 Red Wool for 64 Brown Wool, 4 Rose Red using 1 Charcoal

	64 Lime Wool for 64 Brown Wool, 4 Lime Dye using 1 Charcoal

**Gray Wool Processing** - 20 Lapis Lazuli, 20 Gray Dye, 20 Cocoa, 20 Purple Dye, 20 Dandelion Yellow, 20 Ink Sack, 20 Magenta Dye, 20 Pink Dye, 20 Cyan Dye, 20 Orange Dye, 20 Cactus Green, 20 Bone Meal, 20 Light Gray Dye, 20 Light Blue Dye, 20 Rose Red, 20 Lime Dye, 20 Gray Wool

	64 Blue Wool for 64 Gray Wool, 4 Lapis Lazuli using 1 Charcoal

	64 Brown Wool for 64 Gray Wool, 4 Cocoa using 1 Charcoal

	64 Purple Wool for 64 Gray Wool, 4 Purple Dye using 1 Charcoal

	64 Yellow Wool for 64 Gray Wool, 4 Dandelion Yellow using 1 Charcoal

	64 Black Wool for 64 Gray Wool, 4 Ink Sack using 1 Charcoal

	64 Magenta Wool for 64 Gray Wool, 4 Magenta Dye using 1 Charcoal

	64 Pink Wool for 64 Gray Wool, 4 Pink Dye using 1 Charcoal

	64 Cyan Wool for 64 Gray Wool, 4 Cyan Dye using 1 Charcoal

	64 Orange Wool for 64 Gray Wool, 4 Orange Dye using 1 Charcoal

	64 Green Wool for 64 Gray Wool, 4 Cactus Green using 1 Charcoal

	64 White Wool for 64 Gray Wool, 4 Bone Meal using 1 Charcoal

	64 Light Gray Wool for 64 Gray Wool, 4 Light Gray Dye using 1 Charcoal

	64 Light Blue Wool for 64 Gray Wool, 4 Light Blue Dye using 1 Charcoal

	64 Red Wool for 64 Gray Wool, 4 Rose Red using 1 Charcoal

	64 Lime Wool for 64 Gray Wool, 4 Lime Dye using 1 Charcoal

**Light Gray Wool Processing** - 20 Lapis Lazuli, 20 Gray Dye, 20 Cocoa, 20 Purple Dye, 20 Dandelion Yellow, 20 Ink Sack, 20 Magenta Dye, 20 Pink Dye, 20 Cyan Dye, 20 Orange Dye, 20 Cactus Green, 20 Bone Meal, 20 Light Gray Dye, 20 Light Blue Dye, 20 Rose Red, 20 Lime Dye, 20 Light Gray Wool

	64 Blue Wool for 64 Light Gray Wool, 4 Lapis Lazuli using 1 Charcoal

	64 Gray Wool for 64 Light Gray Wool, 4 Gray Dye using 1 Charcoal

	64 Brown Wool for 64 Light Gray Wool, 4 Cocoa using 1 Charcoal

	64 Purple Wool for 64 Light Gray Wool, 4 Purple Dye using 1 Charcoal

	64 Yellow Wool for 64 Light Gray Wool, 4 Dandelion Yellow using 1 Charcoal

	64 Black Wool for 64 Light Gray Wool, 4 Ink Sack using 1 Charcoal

	64 Magenta Wool for 64 Light Gray Wool, 4 Magenta Dye using 1 Charcoal

	64 Pink Wool for 64 Light Gray Wool, 4 Pink Dye using 1 Charcoal

	64 Cyan Wool for 64 Light Gray Wool, 4 Cyan Dye using 1 Charcoal

	64 Orange Wool for 64 Light Gray Wool, 4 Orange Dye using 1 Charcoal

	64 Green Wool for 64 Light Gray Wool, 4 Cactus Green using 1 Charcoal

	64 White Wool for 64 Light Gray Wool, 4 Bone Meal using 1 Charcoal

	64 Light Blue Wool for 64 Light Gray Wool, 4 Light Blue Dye using 1 Charcoal

	64 Red Wool for 64 Light Gray Wool, 4 Rose Red using 1 Charcoal

	64 Lime Wool for 64 Light Gray Wool, 4 Lime Dye using 1 Charcoal

**Pink Wool Processing** - 20 Lapis Lazuli, 20 Gray Dye, 20 Cocoa, 20 Purple Dye, 20 Dandelion Yellow, 20 Ink Sack, 20 Magenta Dye, 20 Pink Dye, 20 Cyan Dye, 20 Orange Dye, 20 Cactus Green, 20 Bone Meal, 20 Light Gray Dye, 20 Light Blue Dye, 20 Rose Red, 20 Lime Dye, 20 Pink Wool

	64 Blue Wool for 64 Pink Wool, 4 Lapis Lazuli using 1 Charcoal

	64 Gray Wool for 64 Pink Wool, 4 Gray Dye using 1 Charcoal

	64 Brown Wool for 64 Pink Wool, 4 Cocoa using 1 Charcoal

	64 Purple Wool for 64 Pink Wool, 4 Purple Dye using 1 Charcoal

	64 Yellow Wool for 64 Pink Wool, 4 Dandelion Yellow using 1 Charcoal

	64 Black Wool for 64 Pink Wool, 4 Ink Sack using 1 Charcoal

	64 Magenta Wool for 64 Pink Wool, 4 Magenta Dye using 1 Charcoal

	64 Cyan Wool for 64 Pink Wool, 4 Cyan Dye using 1 Charcoal

	64 Orange Wool for 64 Pink Wool, 4 Orange Dye using 1 Charcoal

	64 Green Wool for 64 Pink Wool, 4 Cactus Green using 1 Charcoal

	64 White Wool for 64 Pink Wool, 4 Bone Meal using 1 Charcoal

	64 Light Gray Wool for 64 Pink Wool, 4 Light Gray Dye using 1 Charcoal

	64 Light Blue Wool for 64 Pink Wool, 4 Light Blue Dye using 1 Charcoal

	64 Red Wool for 64 Pink Wool, 4 Rose Red using 1 Charcoal

	64 Lime Wool for 64 Pink Wool, 4 Lime Dye using 1 Charcoal

**White Wool Processing** - 20 Lapis Lazuli, 20 Gray Dye, 20 Cocoa, 20 Purple Dye, 20 Dandelion Yellow, 20 Ink Sack, 20 Magenta Dye, 20 Pink Dye, 20 Cyan Dye, 20 Orange Dye, 20 Cactus Green, 20 Bone Meal, 20 Light Gray Dye, 20 Light Blue Dye, 20 Rose Red, 20 Lime Dye, 20 White Wool

	64 Blue Wool for 64 White Wool, 4 Lapis Lazuli using 1 Charcoal

	64 Gray Wool for 64 White Wool, 4 Gray Dye using 1 Charcoal

	64 Brown Wool for 64 White Wool, 4 Cocoa using 1 Charcoal

	64 Purple Wool for 64 White Wool, 4 Purple Dye using 1 Charcoal

	64 Yellow Wool for 64 White Wool, 4 Dandelion Yellow using 1 Charcoal

	64 Black Wool for 64 White Wool, 4 Ink Sack using 1 Charcoal

	64 Magenta Wool for 64 White Wool, 4 Magenta Dye using 1 Charcoal

	64 Pink Wool for 64 White Wool, 4 Pink Dye using 1 Charcoal

	64 Cyan Wool for 64 White Wool, 4 Cyan Dye using 1 Charcoal

	64 Orange Wool for 64 White Wool, 4 Orange Dye using 1 Charcoal

	64 Green Wool for 64 White Wool, 4 Cactus Green using 1 Charcoal

	64 Light Gray Wool for 64 White Wool, 4 Light Gray Dye using 1 Charcoal

	64 Light Blue Wool for 64 White Wool, 4 Light Blue Dye using 1 Charcoal

	64 Red Wool for 64 White Wool, 4 Rose Red using 1 Charcoal

	64 Lime Wool for 64 White Wool, 4 Lime Dye using 1 Charcoal