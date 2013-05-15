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

-  [Smelting](https://github.com/gmlaxfanatic/FactoryMod/wiki#smelting)

-  [Food](https://github.com/gmlaxfanatic/FactoryMod/wiki#food)

-  [Equipment](https://github.com/gmlaxfanatic/FactoryMod/wiki#equipment)

-  [Wool](https://github.com/gmlaxfanatic/FactoryMod/wiki#wool)

###Enchanting

**Diamond Cauldron** - 5 Diamond

	64 Exp Bottle for 64 Glass Bottle, 96 Carrot, 32 Melon, 256 Cactus, 8 Red Rose, 64 Rotten Flesh, 32 Red Mushroom, 48 Vine, 128 Bread, 128 Grilled Pork

	64 Exp Bottle for 64 Glass Bottle, 64 Nether Warts, 32 Melon, 128 Sugar Cane, 16 Yellow Flower, 64 Spider Eye, 64 Brown Mushroom, 64 Vine, 128 Baked Potato, 128 Cooked Chicken

	64 Exp Bottle for 64 Glass Bottle, 512 Wheat, 32 Cocoa, 128 Pumpkin, 256 Cactus, 16 Red Rose, 64 Spider Eye, 128 Grass, 16 Cooked Fish

	64 Exp Bottle for 64 Glass Bottle, 128 Nether Warts, 128 Pumpkin, 192 Sugar Cane, 16 Yellow Flower, 64 Spider Eye, 64 Brown Mushroom, 128 Grass, 512 Cookie, 128 Cooked Beef

**Iron Cauldron** - 21 Iron Ingot

	32 Exp Bottle for 32 Glass Bottle, 128 Carrot, 128 Cocoa, 64 Pumpkin, 384 Cactus, 64 Bread, 128 Cooked Beef

	32 Exp Bottle for 32 Glass Bottle, 128 Nether Warts, 32 Melon, 192 Sugar Cane, 256 Cookie, 64 Baked Potato, 128 Grilled Pork

**Wood Cauldron** - 103 Stick

	14 Exp Bottle for 14 Glass Bottle, 1280 Wheat

	7 Exp Bottle for 7 Glass Bottle, 1280 Nether Warts

	24 Exp Bottle for 24 Glass Bottle, 1280 Baked Potato

	6 Exp Bottle for 6 Glass Bottle, 1280 Cookie

###Smelting

**Charcoal Burner** - 100 Charcoal

	320 Charcoal for 280 Oak Wood

	320 Charcoal for 280 Spruce Wood

	320 Charcoal for 280 Birch Wood

	320 Charcoal for 280 Jungle Wood

**Coal Ore Smelter** - 30 Coal Ore

	160 Coal for 64 Coal Ore

**Diamond Ore Smelter** - 30 Diamond Ore

	160 Diamond for 64 Diamond Ore

**Gold Ore Smelter** - 30 Gold Ore

	80 Gold Ingot for 64 Gold Ore

**Iron Ore Smelter** - 30 Iron Ore

	80 Iron Ingot for 64 Iron Ore

**Quartz Ore Smelter** - 30 Quartz Ore

	160 Quartz for 64 Quartz Ore

**Stone Smelter** - 200 Stone

	640 Stone for 560 Cobblestone

###Food

**Baked Potato Bakery** - 90 Potato

	64 Baked Potato for 45 Potato

**Bread Bakery** - 270 Wheat

	64 Bread for 135 Wheat

**Cooked Beef Bakery** - 90 Raw Beef

	64 Cooked Beef for 45 Raw Beef

**Cooked Chicken Bakery** - 90 Raw Chicken

	64 Cooked Chicken for 45 Raw Chicken

**Cooked Fish Bakery** - 90 Raw Fish

	64 Cooked Fish for 45 Raw Fish

**Cookie Bakery** - 180 Wheat - 90 Cocoa

	512 Cookie for 90 Wheat, 45 Cocoa

**Grilled Pork Bakery** - 90 Pork

	64 Grilled Pork for 45 Pork

###Equipment

**Diamond Axe Smithy** - 16 Diamond

	10 Diamond Axe for 15 Diamond

**Diamond Boots Smithy** - 20 Diamond

	10 Diamond Boots for 20 Diamond

**Diamond Chestplate Smithy** - 40 Diamond

	10 Diamond Chestplate for 40 Diamond

**Diamond Helmet Smithy** - 25 Diamond

	10 Diamond Helmet for 25 Diamond

**Diamond Hoe Smithy** - 10 Diamond

	10 Diamond Hoe for 10 Diamond

**Diamond Leggings Smithy** - 35 Diamond

	10 Diamond Leggings for 35 Diamond

**Diamond Pickaxe Smithy** - 15 Diamond

	10 Diamond Pickaxe for 15 Diamond

**Diamond Spade Smithy** - 6 Diamond

	10 Diamond Spade for 5 Diamond

**Diamond Sword Smithy** - 11 Diamond

	10 Diamond Sword for 10 Diamond

**Gold Axe Smithy** - 16 Gold Ingot

	10 Gold Axe for 15 Gold Ingot

**Gold Boots Smithy** - 20 Gold Ingot

	10 Gold Boots for 20 Gold Ingot

**Gold Chestplate Smithy** - 40 Gold Ingot

	10 Gold Chestplate for 40 Gold Ingot

**Gold Helmet Smithy** - 25 Gold Ingot

	10 Gold Helmet for 25 Gold Ingot

**Gold Hoe Smithy** - 11 Gold Ingot

	10 Gold Hoe for 10 Gold Ingot

**Gold Leggings Smithy** - 35 Gold Ingot

	10 Gold Leggings for 35 Gold Ingot

**Gold Pickaxe Smithy** - 15 Gold Ingot

	10 Gold Pickaxe for 15 Gold Ingot

**Gold Spade Smithy** - 5 Gold Ingot

	10 Gold Spade for 5 Gold Ingot

**Gold Sword Smithy** - 10 Gold Ingot

	10 Gold Sword for 10 Gold Ingot

**Iron Axe Smithy** - 16 Iron Ingot

	10 Iron Axe for 15 Iron Ingot

**Iron Boots Smithy** - 20 Iron Ingot

	10 Iron Boots for 20 Iron Ingot

**Iron Chestplate Smithy** - 40 Iron Ingot

	10 Iron Chestplate for 40 Iron Ingot

**Iron Helmet Smithy** - 25 Iron Ingot

	10 Iron Helmet for 25 Iron Ingot

**Iron Hoe Smithy** - 10 Iron Ingot

	10 Iron Hoe for 10 Iron Ingot

**Iron Leggings Smithy** - 35 Iron Ingot

	10 Iron Leggings for 35 Iron Ingot

**Iron Pickaxe Smithy** - 15 Iron Ingot

	10 Iron Pickaxe for 15 Iron Ingot

**Iron Spade Smithy** - 5 Iron Ingot

	10 Iron Spade for 5 Iron Ingot

**Iron Sword Smithy** - 11 Iron Ingot

	10 Iron Sword for 10 Iron Ingot

###Wool

**Black Wool Processing** - 2 Lapis Lazuli - 2 Gray Dye - 2 Cocoa - 2 Purple Dye - 2 Dandelion Yellow - 2 Ink Sack - 2 Magenta Dye - 2 Pink Dye - 2 Cyan Dye - 2 Orange Dye - 2 Cactus Green - 2 Bone Meal - 2 Light Gray Dye - 2 Light Blue Dye - 2 Rose Red - 2 Lime Dye - 20 Black Wool

	64 Blue Wool for 64 Black Wool, 4 Lapis Lazuli

	64 Gray Wool for 64 Black Wool, 4 Gray Dye

	64 Brown Wool for 64 Black Wool, 4 Cocoa

	64 Purple Wool for 64 Black Wool, 4 Purple Dye

	64 Yellow Wool for 64 Black Wool, 4 Dandelion Yellow

	64 Magenta Wool for 64 Black Wool, 4 Magenta Dye

	64 Pink Wool for 64 Black Wool, 4 Pink Dye

	64 Cyan Wool for 64 Black Wool, 4 Cyan Dye

	64 Orange Wool for 64 Black Wool, 4 Orange Dye

	64 Green Wool for 64 Black Wool, 4 Cactus Green

	64 White Wool for 64 Black Wool, 4 Bone Meal

	64 Light Gray Wool for 64 Black Wool, 4 Light Gray Dye

	64 Light Blue Wool for 64 Black Wool, 4 Light Blue Dye

	64 Red Wool for 64 Black Wool, 4 Rose Red

	64 Lime Wool for 64 Black Wool, 4 Lime Dye

**Brown Wool Processing** - 2 Lapis Lazuli - 2 Gray Dye - 2 Cocoa - 2 Purple Dye - 2 Dandelion Yellow - 2 Ink Sack - 2 Magenta Dye - 2 Pink Dye - 2 Cyan Dye - 2 Orange Dye - 2 Cactus Green - 2 Bone Meal - 2 Light Gray Dye - 2 Light Blue Dye - 2 Rose Red - 2 Lime Dye - 20 Brown Wool

	64 Blue Wool for 64 Brown Wool, 4 Lapis Lazuli

	64 Gray Wool for 64 Brown Wool, 4 Gray Dye

	64 Purple Wool for 64 Brown Wool, 4 Purple Dye

	64 Yellow Wool for 64 Brown Wool, 4 Dandelion Yellow

	64 Black Wool for 64 Brown Wool, 4 Ink Sack

	64 Magenta Wool for 64 Brown Wool, 4 Magenta Dye

	64 Pink Wool for 64 Brown Wool, 4 Pink Dye

	64 Cyan Wool for 64 Brown Wool, 4 Cyan Dye

	64 Orange Wool for 64 Brown Wool, 4 Orange Dye

	64 Green Wool for 64 Brown Wool, 4 Cactus Green

	64 White Wool for 64 Brown Wool, 4 Bone Meal

	64 Light Gray Wool for 64 Brown Wool, 4 Light Gray Dye

	64 Light Blue Wool for 64 Brown Wool, 4 Light Blue Dye

	64 Red Wool for 64 Brown Wool, 4 Rose Red

	64 Lime Wool for 64 Brown Wool, 4 Lime Dye

**Gray Wool Processing** - 2 Lapis Lazuli - 2 Gray Dye - 2 Cocoa - 2 Purple Dye - 2 Dandelion Yellow - 2 Ink Sack - 2 Magenta Dye - 2 Pink Dye - 2 Cyan Dye - 2 Orange Dye - 2 Cactus Green - 2 Bone Meal - 2 Light Gray Dye - 2 Light Blue Dye - 2 Rose Red - 2 Lime Dye - 20 Gray Wool

	64 Blue Wool for 64 Gray Wool, 4 Lapis Lazuli

	64 Brown Wool for 64 Gray Wool, 4 Cocoa

	64 Purple Wool for 64 Gray Wool, 4 Purple Dye

	64 Yellow Wool for 64 Gray Wool, 4 Dandelion Yellow

	64 Black Wool for 64 Gray Wool, 4 Ink Sack

	64 Magenta Wool for 64 Gray Wool, 4 Magenta Dye

	64 Pink Wool for 64 Gray Wool, 4 Pink Dye

	64 Cyan Wool for 64 Gray Wool, 4 Cyan Dye

	64 Orange Wool for 64 Gray Wool, 4 Orange Dye

	64 Green Wool for 64 Gray Wool, 4 Cactus Green

	64 White Wool for 64 Gray Wool, 4 Bone Meal

	64 Light Gray Wool for 64 Gray Wool, 4 Light Gray Dye

	64 Light Blue Wool for 64 Gray Wool, 4 Light Blue Dye

	64 Red Wool for 64 Gray Wool, 4 Rose Red

	64 Lime Wool for 64 Gray Wool, 4 Lime Dye

**Light Gray Wool Processing** - 2 Lapis Lazuli - 2 Gray Dye - 2 Cocoa - 2 Purple Dye - 2 Dandelion Yellow - 2 Ink Sack - 2 Magenta Dye - 2 Pink Dye - 2 Cyan Dye - 2 Orange Dye - 2 Cactus Green - 2 Bone Meal - 2 Light Gray Dye - 2 Light Blue Dye - 2 Rose Red - 2 Lime Dye - 20 Light Gray Wool

	64 Blue Wool for 64 Light Gray Wool, 4 Lapis Lazuli

	64 Gray Wool for 64 Light Gray Wool, 4 Gray Dye

	64 Brown Wool for 64 Light Gray Wool, 4 Cocoa

	64 Purple Wool for 64 Light Gray Wool, 4 Purple Dye

	64 Yellow Wool for 64 Light Gray Wool, 4 Dandelion Yellow

	64 Black Wool for 64 Light Gray Wool, 4 Ink Sack

	64 Magenta Wool for 64 Light Gray Wool, 4 Magenta Dye

	64 Pink Wool for 64 Light Gray Wool, 4 Pink Dye

	64 Cyan Wool for 64 Light Gray Wool, 4 Cyan Dye

	64 Orange Wool for 64 Light Gray Wool, 4 Orange Dye

	64 Green Wool for 64 Light Gray Wool, 4 Cactus Green

	64 White Wool for 64 Light Gray Wool, 4 Bone Meal

	64 Light Blue Wool for 64 Light Gray Wool, 4 Light Blue Dye

	64 Red Wool for 64 Light Gray Wool, 4 Rose Red

	64 Lime Wool for 64 Light Gray Wool, 4 Lime Dye

**Pink Wool Processing** - 2 Lapis Lazuli - 2 Gray Dye - 2 Cocoa - 2 Purple Dye - 2 Dandelion Yellow - 2 Ink Sack - 2 Magenta Dye - 2 Pink Dye - 2 Cyan Dye - 2 Orange Dye - 2 Cactus Green - 2 Bone Meal - 2 Light Gray Dye - 2 Light Blue Dye - 2 Rose Red - 2 Lime Dye - 20 Pink Wool

	64 Blue Wool for 64 Pink Wool, 4 Lapis Lazuli

	64 Gray Wool for 64 Pink Wool, 4 Gray Dye

	64 Brown Wool for 64 Pink Wool, 4 Cocoa

	64 Purple Wool for 64 Pink Wool, 4 Purple Dye

	64 Yellow Wool for 64 Pink Wool, 4 Dandelion Yellow

	64 Black Wool for 64 Pink Wool, 4 Ink Sack

	64 Magenta Wool for 64 Pink Wool, 4 Magenta Dye

	64 Cyan Wool for 64 Pink Wool, 4 Cyan Dye

	64 Orange Wool for 64 Pink Wool, 4 Orange Dye

	64 Green Wool for 64 Pink Wool, 4 Cactus Green

	64 White Wool for 64 Pink Wool, 4 Bone Meal

	64 Light Gray Wool for 64 Pink Wool, 4 Light Gray Dye

	64 Light Blue Wool for 64 Pink Wool, 4 Light Blue Dye

	64 Red Wool for 64 Pink Wool, 4 Rose Red

	64 Lime Wool for 64 Pink Wool, 4 Lime Dye

**White Wool Processing** - 2 Lapis Lazuli - 2 Gray Dye - 2 Cocoa - 2 Purple Dye - 2 Dandelion Yellow - 2 Ink Sack - 2 Magenta Dye - 2 Pink Dye - 2 Cyan Dye - 2 Orange Dye - 2 Cactus Green - 2 Bone Meal - 2 Light Gray Dye - 2 Light Blue Dye - 2 Rose Red - 2 Lime Dye - 20 White Wool

	64 Blue Wool for 64 White Wool, 4 Lapis Lazuli

	64 Gray Wool for 64 White Wool, 4 Gray Dye

	64 Brown Wool for 64 White Wool, 4 Cocoa

	64 Purple Wool for 64 White Wool, 4 Purple Dye

	64 Yellow Wool for 64 White Wool, 4 Dandelion Yellow

	64 Black Wool for 64 White Wool, 4 Ink Sack

	64 Magenta Wool for 64 White Wool, 4 Magenta Dye

	64 Pink Wool for 64 White Wool, 4 Pink Dye

	64 Cyan Wool for 64 White Wool, 4 Cyan Dye

	64 Orange Wool for 64 White Wool, 4 Orange Dye

	64 Green Wool for 64 White Wool, 4 Cactus Green

	64 Light Gray Wool for 64 White Wool, 4 Light Gray Dye

	64 Light Blue Wool for 64 White Wool, 4 Light Blue Dye

	64 Red Wool for 64 White Wool, 4 Rose Red

	64 Lime Wool for 64 White Wool, 4 Lime Dye